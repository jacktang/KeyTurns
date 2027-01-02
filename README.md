# KeyTurns

**Rotate Everything. Trust Again.**

KeyTurns is a Rust-based, system-level credential rotation orchestrator for agentic development environments.

Instead of asking developers to rotate credentials provider by provider, KeyTurns treats a complete development environment as the rotation boundary. A single system-level operation coordinates credential replacement, propagation to dependent consumers, verification, and revocation of the previous generation.

```bash
keyturns rotate sys01-dev
```

The goal is simple:

> One system. One rotation command. Every registered component. A new generation of trust.

Some providers only let a person create a replacement credential. For those, the rotation pauses, asks the operator, then continues.

> **Project status:** Early design / pre-MVP. The architecture and interfaces described here are proposals, not a claim that all integrations or guarantees are implemented.

## Why KeyTurns?

An agentic development environment commonly depends on many credentials:

- Source control: GitHub, GitLab
- Databases and caches: PostgreSQL, Redis
- Cloud services: AWS, Azure, GCP, Cloudflare
- Execution environments: Docker, E2B, Daytona, VMs
- Agent tooling: MCP servers, APIs, CI/CD
- Local and remote consumers: `.env` files, containers, services, runners and agent sessions

Managing these credentials individually is error-prone. A developer may rotate one token but overlook a container, background worker, CI job, or MCP server that still uses the old value.

KeyTurns aims to provide one system-level lifecycle for these credentials and their consumers.

## Core concepts

| Concept | Meaning |
|---|---|
| **System** | The top-level rotation boundary, such as `sys01-dev` or `agent-sandbox`. |
| **Component** | A logical part of a system, such as source control, database, sandbox, or agent runtime. |
| **Credential** | An authentication secret or identity material owned by a component. |
| **Consumer** | A process, service, agent, container, or integration that uses a credential. |
| **Generation** | A logical version of the system's credential set. |
| **Rotation** | A durable operation that prepares and distributes a new generation, verifies cutover, and retires the previous generation. |
| **Adapter** | An integration that performs provider-specific lifecycle, delivery, or verification operations. |

Providers are implementation details. Users operate on systems.

## How system rotation works

The normal rotation strategy is evidence-gated: KeyTurns should not revoke the previous generation until the required consumers have switched and verification has succeeded.

```mermaid
flowchart TD
    A["keyturns rotate sys01-dev"] --> B["Discover system inventory"]
    B --> C["Validate capabilities and dependencies"]
    C --> D["Prepare new credential generation"]
    D --> E["Stage and propagate credentials"]
    E --> F["Verify consumers and component health"]
    F --> G{"All required checks pass?"}
    G -->|Yes| H["Commit new generation"]
    H --> I["Revoke previous generation"]
    I --> J["Verify revocation"]
    J --> K["Rotation completed"]
    G -->|No| L["Halt and record failure"]
    L --> M["Resume, reconcile, or operator recovery"]
```

A rotation is a durable workflow, not a single transaction. External providers do not share one atomic transaction manager, and some credentials cannot overlap. KeyTurns therefore uses explicit states, idempotent operations, persisted evidence, and recovery procedures.

### Rotation modes

| Mode | Purpose | Behavior |
|---|---|---|
| `coordinated` | Normal rotation | Prepare, propagate, verify, commit, then revoke old credentials. |
| `rolling` | Availability-sensitive systems | Rotate dependency groups in a controlled order. |
| `emergency` | Suspected compromise | Prioritize immediate revocation; availability may be affected. |

Emergency revocation is deliberately different from normal rotation. It must not wait for a successful consumer migration when the user's priority is to invalidate compromised access.

## Example system manifest

The manifest describes the system and its desired rotation policy. Provider-specific operations live in adapters.

```yaml
apiVersion: keyturns.dev/v1
kind: System

metadata:
  name: sys01-dev

spec:
  components:
    - name: postgres
      type: database
      credentials:
        - name: app_login
          provider: postgres
          class: mintable
          roles: [app_a, app_b]
          vault_ref: vault://sys01-dev/postgres/app_login

  outputs:
    - name: backend-env
      type: dotenv
      template: ./templates/backend.env.tpl
      destination: /path/to/proj/.env
      mode: "0600"
      bindings:
        DATABASE_USER: postgres.app_login.username
        DATABASE_PASSWORD: postgres.app_login.password

  consumers:
    - name: backend-service
      component: postgres
      outputs: [backend-env]
      reload:
        type: compose-recreate
        service: backend
      cutover_checks: [recreated-after-write, postgres-session-user]

  rotation:
    strategy: coordinated
    failure_policy: halt-and-reconcile
```

This is an illustrative, shortened schema. See [the manifest design](docs/ARCH_DESIGN.md#5-system-manifest) for the full example. The final schema will be versioned and validated by the CLI.

## CLI vision

The intended user experience is system-oriented:

```bash
# Initialize a system
keyturns init sys01-dev

# Inspect registered systems and their components
keyturns system list
keyturns system inspect sys01-dev

# Preview the operation without changing credentials
keyturns rotate sys01-dev --dry-run

# Rotate the entire system
keyturns rotate sys01-dev

# Rotate one dependency group at a time
keyturns rotate sys01-dev --mode rolling

# Rotate all registered systems
keyturns rotate --all

# Inspect current generation and operation status
keyturns status sys01-dev

# Resume an interrupted rotation
keyturns resume sys01-dev

# Reconcile observed state with the rotation journal
keyturns reconcile sys01-dev

# Emergency revocation
keyturns kill sys01-dev
keyturns kill --all

# Inspect evidence and history
keyturns audit sys01-dev
```

The command surface is a design proposal and may evolve during implementation.

## Design principles

1. **System-first:** the normal user-facing rotation target is a system, not an individual provider.
2. **Safe by default:** prepare and verify replacements before revoking old credentials whenever the provider supports it.
3. **Explicit capabilities:** adapters declare whether they support overlapping credentials, safe rollback, verification, and revocation.
4. **Durable execution:** crashes and restarts must not erase operation state or evidence.
5. **Idempotency:** retrying an operation must not accidentally create uncontrolled credentials or revoke the wrong generation.
6. **Fail visibly:** unsupported or unmanaged credentials must be reported; KeyTurns must not silently claim complete rotation.
7. **Least privilege:** the KeyTurns control identity should have only the permissions required to manage the registered system.
8. **Auditable operations:** record who requested a rotation, what changed, which checks passed, and what remains unresolved.
9. **Provider-neutral core:** provider-specific behavior belongs in adapters, not the orchestration engine.
10. **Human-controlled emergency actions:** global or destructive revocation must be explicit and policy-controlled.

## Architecture overview

KeyTurns is planned as a modular Rust workspace:

```text
keyturns/
├── crates/
│   ├── keyturns-core/       # Domain types and contracts
│   ├── keyturns-engine/     # System-level rotation orchestration
│   ├── keyturns-policy/     # Rotation and authorization policies
│   ├── keyturns-state/      # Durable operation state and journal
│   ├── keyturns-vault/      # Encrypted credential material
│   ├── keyturns-audit/      # Append-only audit events and evidence
│   ├── keyturns-adapter/    # Adapter interfaces and registry
│   ├── keyturns-delivery/   # Rendering and output staging
│   ├── keyturns-runtime/    # Runtime, scheduling and execution
│   ├── keyturns-cli/        # CLI
│   └── keyturns-mcp/        # Optional MCP interface
├── adapters/
│   ├── providers/           # github, postgres, redis, aws, cloudflare, ssh
│   └── delivery/            # dotenv, template, file, docker-compose, ...
├── examples/
├── tests/
│   ├── integration/
│   ├── recovery/
│   ├── failure-injection/
│   └── system-rotation/
└── docs/
    ├── ARCH_DESIGN.md
    └── rotation-protocol.md  # planned
```

See [`ARCH_DESIGN.md`](docs/ARCH_DESIGN.md) for the proposed architecture and execution model.

## MVP scope

The MVP should prove system-level orchestration before expanding the adapter ecosystem.

### Initial milestones

- [ ] Define system, component, credential, consumer, generation, and rotation domain models.
- [ ] Define and validate a versioned system manifest.
- [ ] Implement a durable rotation state machine and operation journal.
- [ ] Implement a dependency-aware orchestration engine.
- [ ] Build simulated adapters for deterministic integration and failure-injection tests.
- [ ] Implement dry-run planning and human-readable operation reports.
- [ ] Add initial real integrations: PostgreSQL, Docker Compose with `.env` delivery, Redis, and GitHub.
- [ ] Implement consumer propagation and verification.
- [ ] Implement resume and reconcile workflows.
- [ ] Add audit events and encrypted local credential storage.
- [ ] Evaluate MCP integration after the CLI and engine are stable.

### Initial integrations

| Integration | What it tests |
|---|---|
| PostgreSQL | Credential creation, overlapping identities, database authentication and revocation |
| Docker Compose and `.env` | Rendering outputs, recreating services, and verifying cutover |
| Redis | Password overlap and cutover with limited provider evidence |
| GitHub | Operator-replaced credentials and provider capability limitations |

The MVP must clearly report unsupported resources. A system rotation should not be marked fully successful if required components or consumers were excluded or could not be verified.

## Security model and limitations

KeyTurns coordinates credential lifecycle operations; it cannot guarantee that every external credential can be rotated atomically or revoked instantly.

Important constraints:

- Provider APIs differ. Some allow overlapping credentials; others require disruptive replacement.
- A credential copied outside registered consumers may remain in use or exposed.
- Updating a secret store does not prove that every running process has reloaded it.
- Changing or revoking a credential may not end sessions it already opened.
- Anyone who can edit a manifest or template could redirect secrets, so changes need approval.
- Revocation propagation and provider-side invalidation may be eventually consistent.
- Rollback is not always possible after an old credential has been revoked. Recovery may require a forward rotation.
- KeyTurns itself becomes security-sensitive infrastructure and must protect its control credentials, state database, vault, and audit trail.

The system should distinguish **prepared**, **staged**, **active**, **verified**, **revocation-requested**, **revoked**, and **revocation-verified** states rather than treating rotation as a single boolean.

## Development

The project is Rust-first. The exact toolchain and build commands will be documented once the workspace is bootstrapped.

Planned technology choices:

- Rust and Tokio for the core runtime.
- Clap for the CLI.
- Serde for manifest serialization.
- SQLx with SQLite for the initial durable journal.
- Tracing for structured diagnostics.
- JSON-RPC over stdio as an initial language-neutral adapter boundary, if external adapters are needed.

## Contributing

The initial priority is to stabilize the domain model, rotation protocol, adapter contracts, and failure semantics. Contributions should include tests for retries, partial failure, process interruption, idempotency, and revocation behavior.

## License

License: MIT.
