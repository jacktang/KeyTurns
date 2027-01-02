# KeyTurns Architecture Design

**Status:** Proposed architecture  
**Language:** Rust  
**Primary operating model:** System-level credential rotation  
**Document purpose:** Define the domain model, architecture boundaries, rotation protocol, failure semantics, and MVP implementation direction.

---

## 1. Executive summary

KeyTurns is a system-level credential rotation orchestrator for agentic development environments and other multi-component systems.

Its central abstraction is a **System**: a logical boundary containing components, credentials, and consumers. A user requests rotation of the system as a whole. KeyTurns discovers the registered inventory, prepares replacement credentials, propagates them to consumers, verifies the new generation, commits the cutover, and revokes the previous generation.

```bash
keyturns rotate sys01-dev
```

The user should not need to invoke separate provider-level rotations. Provider-specific behavior is encapsulated behind adapters.

KeyTurns is not merely a secret store or a key generator. Its primary responsibility is coordinating a durable, observable, recoverable lifecycle across heterogeneous systems.

### 1.1 Goals

- Provide system-level rotation as the normal user-facing operation.
- Coordinate multiple components, credentials, and consumers.
- Support safe overlap and verify-before-revoke where possible.
- Persist progress and evidence so interrupted operations can resume.
- Make adapter capabilities and limitations explicit.
- Detect incomplete inventory and partial cutover.
- Support emergency revocation as a distinct operation.
- Provide a Rust CLI first, with optional daemon, API, and MCP interfaces later.

### 1.2 Non-goals for the MVP

- Guarantee atomic rotation across unrelated external providers.
- Automatically discover every credential in every third-party system without registration or provider-specific discovery permissions.
- Replace a general-purpose secrets manager.
- Guarantee instant revocation where a provider has delayed or weak revocation semantics.
- Support every cloud, SaaS, database, and agent runtime in the first release.
- Treat rollback as universally possible after external side effects.

### 1.3 Why not only a secrets manager?

Secrets managers store credentials, and some can rotate them. The working hypothesis for KeyTurns is that its distinct value is **evidence that every declared consumer has switched** before the old credential is revoked, across several providers, as one recoverable operation. This should be checked against existing tools before the MVP scope is fixed.

---

## 2. Architectural principles

### 2.1 System-first abstraction

The System is the top-level unit of ownership and rotation. Components and credentials are internal members of that system.

A user requests:

```bash
keyturns rotate sys01-dev
```

The engine expands this into a plan over all required components and consumers.

### 2.2 Provider-neutral orchestration

The engine works with domain-level operations such as `prepare`, `stage`, `activate`, `verify`, and `revoke`. It does not contain GitHub, PostgreSQL, AWS, or Docker-specific command logic.

Provider-specific differences are implemented by adapters and expressed as capabilities.

### 2.3 Evidence-gated revocation

For normal rotation, the old generation must not be revoked until required consumers have switched and the configured verification conditions pass.

This is a policy, not an unconditional guarantee. Emergency mode may explicitly bypass normal cutover gates.

### 2.4 Durable and recoverable execution

A rotation can outlive a process. Every important transition and external operation must be recorded so the engine can resume or reconcile after a crash.

### 2.5 Explicit capability and completeness reporting

An adapter must declare what it can and cannot do. KeyTurns must not report a complete successful rotation if a required credential or consumer was omitted, unsupported, or unverified.

### 2.6 Security boundaries

KeyTurns is itself privileged infrastructure. Its control credentials, vault, journal, adapter execution environment, and audit trail require protection.

---

## 3. Domain model

The core model is:

```text
System
 ├── Component
 │    ├── Credential
 │    │    └── Credential generations
 │    └── Consumer
 ├── Dependency graph
 ├── Rotation policy
 └── Rotation operations and evidence
```

### 3.1 System

A System is the top-level rotation boundary.

Examples:

- `sys01-dev`
- `agent-sandbox`
- `staging-platform`

A system owns component membership, dependency relationships, rotation policy, and generation history.

### 3.2 Component

A Component is a logical subsystem within a System.

Examples:

- Source control
- Database
- Sandbox runtime
- Agent runtime
- MCP gateway
- CI/CD

A component can own multiple credentials and serve multiple consumers. Components may depend on other components.

### 3.3 Credential

A Credential is authentication material managed as part of a component.

Examples:

- API token
- Database password
- SSH key or certificate
- Service account credential
- Signing key
- Cloud access credential

Credential metadata should be separated from secret material. The engine should pass opaque references rather than copying plaintext secrets through logs or general event payloads.

### 3.4 Consumer

A Consumer is an entity that uses a credential:

- Agent process
- Container
- Background service
- CI runner
- MCP server
- Local developer process
- Deployment environment

A credential's rotation is incomplete until all required consumers have migrated or the policy explicitly permits an exception.

### 3.5 Generation

A Generation is a logical version of the credential set for a System.

Example:

```text
System: sys01-dev

Generation 12:
  github-token       -> credential version A
  postgres-user      -> credential version A
  docker-secret      -> credential version A

Generation 13:
  github-token       -> credential version B
  postgres-user      -> credential version B
  docker-secret      -> credential version B
```

Generation numbers provide a common lifecycle and audit reference. They do not imply that external providers perform an atomic update.

### 3.6 Rotation operation

A Rotation is a durable operation with:

- Unique operation ID
- System ID
- Source and target generations
- Requested mode and policy snapshot
- Planned actions
- Per-action state
- Consumer and component verification evidence
- Errors and recovery decisions
- Final outcome

A policy snapshot should be retained with the operation so later policy changes do not silently alter the meaning of an in-progress rotation.

---

## 4. High-level architecture

```mermaid
flowchart TD
    U["User / Automation / Agent"] --> CLI["CLI"]
    U --> API["Optional API / MCP"]
    CLI --> APP["Application layer"]
    API --> APP

    APP --> ENGINE["System Rotation Engine"]
    APP --> POLICY["Policy and authorization"]

    ENGINE --> PLANNER["Inventory and dependency planner"]
    ENGINE --> JOURNAL["Durable operation journal"]
    ENGINE --> AUDIT["Audit and evidence"]

    ENGINE --> ADAPTERS["Adapter registry"]
    ADAPTERS --> LIFE["Credential lifecycle adapters"]
    ADAPTERS --> DELIVERY["Credential delivery adapters"]
    ADAPTERS --> VERIFY["Consumer and health verification"]

    LIFE --> EXT["External providers and services"]
    DELIVERY --> CON["Consumers: agents, containers, services, CI"]
    VERIFY --> CON

    VAULT["Encrypted credential vault"] <--> ENGINE
    VAULT <--> ADAPTERS
```

### 4.1 Control plane

Responsible for:

- System registration and manifest validation
- System inventory
- Rotation requests
- Policy evaluation
- Operation status and audit queries
- User approvals for dangerous actions

### 4.2 Rotation engine

Responsible for:

- Building the system rotation plan
- Scheduling dependency-aware work
- Managing generation transitions
- Persisting state before and after side effects
- Coordinating prepare, propagation, verification, commit, and revocation
- Recovery and reconciliation

### 4.3 Adapter layer

Responsible for translating domain operations into provider- or consumer-specific actions.

Adapters must expose capabilities and must not decide the system-level success criteria on their own.

### 4.4 Vault

Responsible for encrypted storage and retrieval of credential material.

The vault is not the operation journal. The journal stores references, state, and evidence, not plaintext secrets.

### 4.5 Audit and evidence

Responsible for recording:

- Who or what requested the operation
- Which system and policy were used
- Which credential versions were prepared
- Which consumers were updated
- Which checks passed or failed
- Which old credentials were revoked
- Whether revocation was independently verified

Audit events should avoid secret values and sensitive provider responses.

---

## 5. System manifest

A system is declared through a versioned manifest. The manifest declares both
credential ownership and the outputs into which credentials are rendered.

Illustrative example for `sys01-dev`:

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
        - name: app_login          # exposes .username and .password
          provider: postgres
          class: mintable
          roles: [app_a, app_b]    # alternated on each rotation
          vault_ref: vault://sys01-dev/postgres/app_login

    - name: redis
      type: cache
      credentials:
        - name: app_user
          provider: redis
          class: mintable
          username: app
          vault_ref: vault://sys01-dev/redis/app_user

    - name: source-control
      type: development-service
      credentials:
        - name: access_token
          provider: github
          class: operator_replaced
          vault_ref: vault://sys01-dev/github/access_token

    - name: backend
      type: application
      depends_on: [postgres, redis, source-control]

    - name: agent-runtime
      type: agent-environment
      depends_on: [postgres]

  outputs:
    - name: backend-env
      type: dotenv
      template: ./templates/backend.env.tpl
      destination: /path/to/proj/.env
      mode: "0600"
      bindings:
        DATABASE_USER: postgres.app_login.username
        DATABASE_PASSWORD: postgres.app_login.password
        REDIS_PASSWORD: redis.app_user.password
        GITHUB_TOKEN: source-control.access_token

    - name: agent-env
      type: dotenv
      template: ./templates/agent.env.tpl
      destination: /path/to/agent/.env
      mode: "0600"
      bindings:
        DATABASE_USER: postgres.app_login.username
        DATABASE_PASSWORD: postgres.app_login.password

  consumers:
    - name: backend-service
      component: backend
      outputs: [backend-env]
      reload:
        type: compose-recreate
        service: backend
      cutover_checks: [recreated-after-write, postgres-session-user, health]

    - name: coding-agent
      component: agent-runtime
      outputs: [agent-env]
      reload:
        type: relaunch
      cutover_checks: [consumer-ack, postgres-session-user]

  rotation:
    strategy: coordinated
    failure_policy: halt-and-reconcile

    propagation:
      parallel: true
      verify_consumers: true

    verification:
      require_all_components: true
      require_all_consumers: true
      stabilization_period: 60s

    revocation:
      previous_generation: after_commit
      verify_revoked: true

  recovery:
    max_retries: 3
```

A credential reference is `component.credential` with an optional field, such as `.username`. A `vault_ref` names a logical secret, not a version. Each rotation writes a new immutable version under it, and the generation record and delivery receipts store the version used.

Every consumer names the outputs it reads, how it reloads and what proves it has switched. A bound output with no consumer is a validation error.

The `outputs` section describes materialized configuration destinations. Each
output has a template, a destination, and an explicit `bindings` map. A binding
maps a placeholder name (without braces) to a credential reference. The same
credential may be bound into multiple outputs, and one placeholder may appear
multiple times within a template.

Secrets should not be embedded directly in the manifest. The manifest should
refer to a vault entry or external secret reference. A template may be a
separate file or another supported template source; the destination is the
location KeyTurns writes after rendering.

### 5.1 Inline credential placeholders and output bindings

KeyTurns uses `{VARIABLE}` as its standard inline placeholder syntax. A
placeholder can occupy an entire value or appear inside a larger string. This
allows a template to assemble connection strings and other configuration
values without requiring a separate credential for every composed value.

Example `templates/backend.env.tpl`:

```dotenv
DATABASE_URL=postgres://{DATABASE_USER|urlencode}:{DATABASE_PASSWORD|urlencode}@localhost:5432/mydb
REDIS_URL=redis://app:{REDIS_PASSWORD|urlencode}@localhost:6379
GITHUB_TOKEN={GITHUB_TOKEN}
```

With the bindings of `backend-env` in the manifest above, KeyTurns renders every occurrence of each placeholder. The resulting output is conceptually:

```dotenv
DATABASE_URL=postgres://app_b:generated-db-password@localhost:5432/mydb
REDIS_URL=redis://app:generated-redis-password@localhost:6379
GITHUB_TOKEN=operator-supplied-github-token
```

The example values above are illustrative only; actual secret values are
resolved from the vault at runtime and must never be written into the manifest.

The user name is bound as well as the password. A template that hardcodes the user cannot alternate roles, so changing the password would break consumers before cutover.

The binding map is intentionally separate from the destination:

- **Placeholder:** `{DATABASE_PASSWORD}` in the template.
- **Binding:** `DATABASE_PASSWORD: postgres.database_password`.
- **Credential reference:** the logical credential and its generation-specific
  vault version.
- **Output destination:** `/path/to/proj/.env`.

The same placeholder name can be used in different output templates and bound
to the same credential, while each output can have its own destination and
format-specific renderer. Output bindings are explicit; KeyTurns must not
implicitly expose every credential to every output.

### 5.2 Rendering and validation rules

The delivery pipeline is:

```text
Load template
    -> discover placeholders
    -> validate placeholder/binding relationships
    -> resolve generation-specific credential references from the vault
    -> render using the output-format renderer
    -> validate rendered output and unresolved placeholders
    -> stage destination
    -> activate output / restart consumer when required
    -> verify consumer cutover
```

The renderer must enforce these rules:

1. Replace every occurrence of a declared placeholder, including occurrences
   embedded in larger strings.
2. Fail closed when a template contains an unresolved placeholder. Never
   silently leave `{VARIABLE}` in a production output.
3. Reject missing bindings. Unused bindings should be reported and should be
   an error in strict mode.
4. Perform one-pass substitution. Text inside a resolved secret is data and
   must not be recursively interpreted as another placeholder.
5. Keep plaintext values in memory only for the minimum required lifetime;
   never include them in logs, errors, traces, audit events, or operation
   journal records.
6. Validate output-format escaping and serialization. For example, dotenv
   values containing whitespace, quotes, `#`, or newlines must be encoded
   according to the selected dotenv format rather than inserted unsafely.
7. Support explicit, allow-listed transforms where context requires them,
   such as URL-component encoding for a password embedded in a connection URL.
   Transforms must be declared in the template or binding and must not be
   inferred from the secret value.
8. Preserve unrelated template content. Do not silently merge arbitrary
   untrusted content into a secret-bearing output.

A placeholder is `{NAME}` or `{NAME|transform}`, where `NAME` matches `[A-Z][A-Z0-9_]*`. Other braces, as in JSON or YAML, are literal text. `{{NAME}}` renders a literal `{NAME}`. The MVP includes one transform, `urlencode`, because connection URLs need it.

A destination is an output, not the authoritative secret store. The vault
remains the source of secret material; the output is a generation-specific
materialization that can be inspected for drift without exposing its contents.

### 5.3 Output types and delivery behavior

The placeholder and binding model is format-neutral. Initial output types may
include:

| Output type | Typical destination | Delivery behavior |
|---|---|---|
| `dotenv` | `.env` file | Render dotenv syntax, write securely, restart or reload consumers |
| `template` | YAML, JSON, TOML, agent config | Render with a format-aware serializer and validate the result |
| `file` | Secret/config file | Write with restrictive permissions and generation metadata |
| `docker-compose` | Compose environment or secret mount | Update configuration and recreate affected services |
| `kubernetes` | Secret or external-secret resource | Apply desired secret reference/value and verify workload rollout |
| `process-env` | Child process environment | Inject at process creation; an existing process environment is not mutated |
| `agent-runtime` | Agent configuration/runtime launch | Inject credentials at launch or through a trusted runtime integration |

For `.env` files, the preferred safe-write sequence is to render to a
restricted temporary file in the destination directory, validate permissions
and content, atomically replace the destination where supported, then restart
or reload the consumer and verify its connection. Atomic file replacement does
not make the entire multi-provider rotation atomic.

If KeyTurns supports updating an existing `.env` file rather than rendering a
complete template, it must preserve explicitly unmanaged entries and clearly
identify which keys it owns. The initial implementation should prefer
fully-managed templates because they are deterministic and easier to audit.

### 5.4 Protecting templates and destinations

Whoever can edit the manifest or a template can redirect a secret to a file they can read. In an agentic environment that may be the agent itself.

- Record the approved hash of the manifest and of each template. A change requires human approval before the next rotation.
- Write only to destinations under an approved list of directories.
- Refuse to follow symbolic links at a destination or its temporary file.
- Show new or changed bindings and destinations in `--dry-run`.

### 5.5 Credential classes

Not every provider lets a program create a replacement. Each credential declares a class, and the adapter must confirm it can support it.

| Class | Replacement | Example | Rotation behavior |
|---|---|---|---|
| `mintable` | Created through an API | PostgreSQL role password, Redis ACL password | Fully automated |
| `operator_replaced` | A person creates it in the provider's console | GitHub personal access token, some vendor API keys | Pauses in `AWAITING_OPERATOR` |
| `short_lived` | Derived on demand and expires | GitHub App installation token | Reissue; rotate the parent credential on its own plan |
| `revoke_only` | No replacement is issued by this system | A leaked or retired key | Revoke and verify |

`--dry-run` lists every manual step before anything changes. The operator supplies a new value through a hidden prompt, never a command-line argument. For GitHub, prefer a GitHub App where possible; its private key then needs its own rotation plan. Exposed personal access tokens can be revoked through GitHub's credential revocation endpoint.

---

## 6. Rotation protocol

Normal rotation is a durable workflow with the following phases.

```mermaid
flowchart TD
    A["Request rotation"] --> B["Discover inventory"]
    B --> C["Validate capabilities and policy"]
    C --> D["Build dependency plan"]
    D --> E["Prepare new credentials"]
    E --> F["Stage credential distribution"]
    F --> G["Activate consumers"]
    G --> H["Verify consumers and components"]
    H --> I{"Required evidence complete?"}
    I -->|No| J["Halt / retry / reconcile"]
    I -->|Yes| K["Commit target generation"]
    K --> L["Revoke previous generation"]
    L --> M["Verify revocation"]
    M --> N["Complete"]
    J --> O["Persist unresolved state"]
```

### Phase 1: Discover

- Load the registered system inventory.
- Discover credentials and registered consumers through adapters.
- Check provider permissions and connectivity.
- Identify unsupported or unmanaged resources.
- Resolve component dependencies.
- Check whether a previous rotation is still active.
- Produce a rotation plan.

The planner must distinguish registered inventory from provider-discovered inventory. A successful discovery call does not prove that all real-world consumers have been found.

### Phase 2: Validate and prepare

- Evaluate the rotation policy.
- Confirm adapter capabilities.
- Determine whether credentials can overlap.
- Create replacement credentials where supported.
- Store new secret material in the vault.
- Record opaque references and provider-side identifiers.
- Persist preparation receipts.

If a provider only supports destructive replacement, the plan must flag the availability and recovery implications before execution.

### Phase 3: Propagate

- Stage replacement credentials in target secret stores.
- Update environment configurations and runtime references.
- Restart or reload consumers where required.
- Record delivery receipts.
- Avoid exposing plaintext secrets in logs, command output, or audit events.

Propagation can be parallelized across independent components. Dependency-sensitive operations must respect the system DAG.

### Phase 4: Verify

Verification should occur at multiple levels:

1. Credential verification: can the replacement credential authenticate?
2. Consumer verification: has each required consumer switched?
3. Component health: is the component functioning?
4. System verification: do cross-component integration checks pass?
5. Stabilization: does the new generation remain healthy for the configured interval?

A successful credential authentication test alone is insufficient to prove that all consumers have migrated.

A stabilization period does not prove it either: an idle consumer, such as a nightly job, may not have used any credential during that time. Each consumer declares the checks that count as evidence:

| Check | What it shows | Limit |
|---|---|---|
| `recreated-after-write` | The process started after the output was written | Not that it read that file |
| `consumer-ack` | The consumer reports the generation it loaded | Trusts the consumer |
| `postgres-session-user` | The new role has sessions and the old role has none (`pg_stat_activity`) | Shared roles hide which consumer connected |
| `health` | The consumer works | Not which credential it uses |

Redis does not report which password a connection used, so Redis cutover relies on process and consumer evidence. A required consumer without sufficient evidence blocks the commit.

### Phase 5: Commit and revoke

- Persist the commit decision and target generation.
- Mark the target generation authoritative.
- Request revocation of old credentials.
- Verify old credentials are invalid where the provider supports independent verification.
- Record exceptions and unresolved revocation states.
- Mark the operation complete only when its required postconditions are satisfied.

The engine must distinguish a provider accepting a revocation request from proof that the old credential is no longer accepted.

Revoking a credential does not necessarily end sessions it already opened:

- **PostgreSQL:** sessions survive a password change. Both roles are members of one group role that holds the privileges. To revoke the old role, set `NOLOGIN`, clear its password, then terminate its backends with `pg_terminate_backend`.
- **Redis:** an ACL user can hold several passwords. Add the new one before cutover and remove the old one after. Authenticated connections stay open, so close them if the policy requires it.

---

## 7. Rotation modes

### 7.1 Coordinated mode

Default mode for ordinary system rotation.

1. Prepare all replacement credentials.
2. Stage and propagate to consumers.
3. Verify required consumers and components.
4. Commit the new generation.
5. Revoke the previous generation.
6. Verify revocation.

This mode assumes providers can support a safe overlap or an explicitly managed cutover.

### 7.2 Rolling mode

For availability-sensitive systems.

- Divide components into dependency-aware groups.
- Rotate one group at a time.
- Verify each group before proceeding.
- Preserve system-level operation state throughout.

Rolling mode must define what constitutes a safe intermediate system state.

### 7.3 Emergency mode

For suspected compromise.

- Prioritize invalidating compromised credentials.
- Skip normal overlap requirements when necessary.
- Accept possible service interruption.
- Record which revocations succeeded, failed, or remain unconfirmed.
- Re-establish access through a recovery workflow.

Emergency mode must be separately authorized. It must not be treated as an ordinary retry of coordinated rotation.

Protocol for `keyturns kill`:

1. Run from the cached inventory. Discovery failures do not block it.
2. Stop any rotation in progress, then revoke **both** the previous and the newly prepared credentials.
3. Continue past individual failures and retry them separately.
4. End existing sessions, not only future logins.
5. Revoke KeyTurns' own access last.
6. Report failed and unconfirmed revocations, and warn that an attacker may have created credentials that were never registered.

---

## 8. State machine and durability

A proposed system-level state machine:

```text
IDLE
  -> DISCOVERING
  -> VALIDATING
  -> PREPARING
  -> PROPAGATING
  -> VERIFYING
  -> COMMITTING
  -> REVOKING
  -> COMPLETED
```

Failure can occur from any non-terminal state.

Additional states:

- `FAILED`: operation cannot currently proceed.
- `NEEDS_ATTENTION`: automatic recovery is unsafe or insufficient.
- `CANCELLED`: cancellation was accepted before an irreversible boundary.
- `PARTIALLY_REVOKED`: some old credentials were revoked while others remain unresolved.
- `AWAITING_OPERATOR`: a person must create or confirm something before the operation can continue.
- `COMPLETED_UNVERIFIED`: revocation was accepted, but the provider offers no way to verify it. This is not reported as full success.

The exact state model should distinguish operation state from individual action state. A system rotation can be in `PROPAGATING` while several actions are `SUCCEEDED`, `RETRYING`, or `FAILED`.

### 8.1 Durable journal

Persist before and after every external side effect.

A journal action should include:

- Action ID and idempotency key
- Rotation operation ID
- Component, credential, and consumer IDs
- Action type
- Attempt count
- State and timestamps
- Adapter name and version
- Opaque external operation/reference IDs
- Redacted result and evidence
- Retry and compensation metadata

### 8.2 Idempotency

Every adapter operation should define its idempotency behavior.

Examples:

- Repeating `prepare` should return or discover the already-prepared replacement rather than create unlimited credentials.
- Repeating `stage` should safely confirm the desired consumer configuration.
- Repeating `revoke` should treat an already-revoked credential as a successful desired state, when verified.
- Repeating `verify` should be safe and side-effect-free.

If an external API times out after performing a side effect, the adapter must reconcile the provider's state before blindly retrying.

### 8.3 Recovery

`resume` continues known work using persisted operation state.

`reconcile` compares the journal with observed provider and consumer state, then identifies safe next actions.

Rollback is not guaranteed. After an irreversible revocation, recovery may require a new forward rotation.

---

## 9. Dependency planning

The system manifest defines a directed graph of components and their dependencies.

Example:

```mermaid
flowchart TD
    G["Credential generation"] --> S["Secret distribution"]
    S --> A["Agent runtime"]
    S --> M["MCP gateway"]
    S --> D["Database consumers"]
    D --> H["HEMS application"]
    A --> H
    M --> H
```

The planner should:

- Validate that the dependency graph is acyclic where DAG execution is required.
- Identify independent work that can run concurrently.
- Respect ordering constraints.
- Group components for rolling rotation.
- Detect missing dependencies and unknown consumers.
- Produce a human-readable plan before execution.

A component may have more than one credential and more than one consumer. The graph should not assume a one-to-one relationship.

---

## 10. Adapter architecture

Avoid a single oversized provider trait. Separate credential lifecycle, delivery, consumer verification, and component health.

Credential lifecycle adapters create, discover, validate, and revoke credentials at providers. Delivery adapters resolve declared bindings, render output templates, and stage/activate generation-specific configuration at destinations. The vault supplies secret material but does not write `.env` files or manage consumer restarts.

Illustrative Rust interfaces:

```rust
#[async_trait::async_trait]
pub trait CredentialLifecycle: Send + Sync {
    fn capabilities(&self) -> AdapterCapabilities;

    async fn discover(
        &self,
        scope: &ComponentScope,
    ) -> Result<Vec<CredentialDescriptor>>;

    /// Reports what the provider holds for an action whose result is unknown.
    async fn reconcile(
        &self,
        action: &ActionRecord,
        context: &OperationContext,
    ) -> Result<ProviderState>;

    async fn prepare(
        &self,
        old: &CredentialRef,
        context: &OperationContext,
    ) -> Result<PreparedCredential>;

    async fn verify(
        &self,
        credential: &CredentialRef,
        context: &OperationContext,
    ) -> Result<VerificationResult>;

    async fn revoke(
        &self,
        credential: &CredentialRef,
        context: &OperationContext,
    ) -> Result<RevocationResult>;
}

#[async_trait::async_trait]
pub trait CredentialDelivery: Send + Sync {
    async fn stage(
        &self,
        output: &OutputDefinition,
        versions: &BindingVersions, // credential version for each binding
        context: &OperationContext,
    ) -> Result<DeliveryReceipt>;

    async fn activate(
        &self,
        receipt: &DeliveryReceipt,
        context: &OperationContext,
    ) -> Result<ActivationResult>;

    async fn rollback(
        &self,
        receipt: &DeliveryReceipt,
        context: &OperationContext,
    ) -> Result<RollbackResult>;
}

#[async_trait::async_trait]
pub trait ConsumerVerification: Send + Sync {
    async fn verify_cutover(
        &self,
        consumer: &ConsumerId,
        target: &GenerationId,
        context: &OperationContext,
    ) -> Result<CutoverEvidence>;
}

#[async_trait::async_trait]
pub trait ComponentHealth: Send + Sync {
    async fn check(
        &self,
        component: &ComponentId,
        context: &OperationContext,
    ) -> Result<HealthReport>;
}
```

`rollback` re-renders the previous credential versions from the vault. It never relies on a plaintext backup of the destination.

These are conceptual interfaces. The final API should define error categories, timeouts, cancellation semantics, idempotency contracts, capability declarations, and secret-handling rules.

### 10.1 Adapter capabilities

Adapters should declare capabilities such as:

- Supports overlapping credentials
- Supports non-destructive preparation
- Supports provider-side revocation
- Supports independent revocation verification
- Supports consumer discovery
- Supports delivery staging
- Supports template rendering and declared placeholder bindings
- Supports secure destination writes and generation-aware drift detection
- Supports consumer reload/restart or rollout activation
- Supports activation and rollback
- Supports idempotent operations
- Supports credential expiry or leases

The planner uses capabilities to determine whether a requested system policy is executable.

### 10.2 Adapter isolation

Initial adapters can be Rust modules compiled into the application.

If a language-neutral plugin boundary becomes necessary, use a versioned JSON-RPC protocol over stdio. Treat adapter processes as untrusted execution boundaries: restrict filesystem access, redact inputs, and avoid sending unrelated secret material.

Do not introduce dynamic Rust library loading in the MVP.

---

## 11. Rust workspace

Proposed workspace:

```text
keyturns/
├── Cargo.toml
├── crates/
│   ├── keyturns-core/
│   ├── keyturns-engine/
│   ├── keyturns-policy/
│   ├── keyturns-state/
│   ├── keyturns-vault/
│   ├── keyturns-audit/
│   ├── keyturns-adapter/    # Provider, delivery, and verification contracts
│   ├── keyturns-delivery/   # Placeholder resolution, rendering, output staging
│   ├── keyturns-runtime/
│   ├── keyturns-cli/
│   └── keyturns-mcp/
├── adapters/
│   ├── providers/
│   │   ├── github/
│   │   ├── postgres/
│   │   ├── redis/
│   │   ├── aws/
│   │   ├── cloudflare/
│   │   └── ssh/
│   └── delivery/
│       ├── dotenv/
│       ├── template/
│       ├── file/
│       ├── docker-compose/
│       ├── process-env/
│       ├── agent-runtime/
│       └── kubernetes/
├── examples/
├── tests/
│   ├── integration/
│   ├── recovery/
│   ├── failure-injection/
│   └── system-rotation/
└── docs/
```

### 11.1 Crate responsibilities

| Crate | Responsibility |
|---|---|
| `keyturns-core` | Domain types, IDs, state enums, errors, core contracts |
| `keyturns-engine` | Planning, orchestration, state transitions, Saga execution |
| `keyturns-policy` | Rotation policy and authorization evaluation |
| `keyturns-state` | Durable journal, operation state, persistence |
| `keyturns-vault` | Encrypted secret material and opaque references |
| `keyturns-audit` | Append-only audit events and evidence |
| `keyturns-adapter` | Provider lifecycle, delivery, verification traits, capability model, registry |
| `keyturns-delivery` | Placeholder binding/resolution, format-aware rendering, secure output staging and activation |
| `keyturns-runtime` | Tokio runtime, task execution, scheduling |
| `keyturns-cli` | User-facing commands and output |
| `keyturns-mcp` | Optional MCP interface over the same application services |

### 11.2 Initial technology choices

| Concern | Initial choice |
|---|---|
| Language | Rust |
| Async | Tokio |
| CLI | Clap |
| HTTP/API (later) | Axum |
| Serialization | Serde |
| Manifest format | YAML |
| Durable journal | SQLite via SQLx |
| Logging and tracing | Tracing |
| Errors | thiserror and anyhow |
| Local encryption | OS keychain and/or an established encrypted vault format |
| Adapter process protocol (later) | JSON-RPC over stdio |

Use established cryptographic libraries and formats. Do not design custom encryption, key derivation, or secret serialization.

---

## 12. Storage model

The initial SQLite schema should cover at least:

- `systems`
- `components`
- `component_dependencies`
- `credentials`
- `credential_generations`
- `consumers`
- `rotations`
- `rotation_actions`
- `delivery_outputs` (declared output identity, type, destination metadata)
- `delivery_bindings` (placeholder-to-credential-reference mapping)
- `delivery_receipts` (generation, staged/activated state, safe metadata)
- `verification_evidence`
- `audit_events`

Secret values should not be stored in ordinary metadata tables. Store encrypted material in a dedicated vault abstraction and reference it by opaque ID.

The journal should support transactional state transitions and recovery queries. Audit events should be append-only from the application's perspective.

---

## 13. Security design

### 13.1 Threats

KeyTurns should account for:

- Compromised agent or sandbox
- Stolen control-plane credentials
- Malicious or compromised adapter
- Secret leakage through logs or process arguments
- Incomplete consumer inventory
- Stale credential copies
- Replay or duplicate operations
- Concurrent rotations
- Compromised local state or vault
- Provider-side eventual consistency

### 13.2 Security controls

- Least-privilege provider credentials
- Encrypted credential storage
- Redaction of secret-bearing values
- No plaintext secrets in audit events
- Explicit authorization for emergency operations
- Per-system access boundaries
- Operation idempotency and replay protection
- Adapter timeouts and process isolation
- Secure file permissions for local state
- Restrictive permissions for rendered secret-bearing outputs (normally `0600`)
- No plaintext secret backups, temporary files left behind, or secret-bearing diffs
- Strict placeholder resolution and format-aware escaping/serialization
- Auditable operator identity and approvals
- Clear reporting of uncertain revocation status

### 13.3 Revocation semantics

KeyTurns must distinguish:

1. Revocation requested.
2. Provider accepted the request.
3. Provider reports the credential revoked.
4. Independent authentication test confirms the credential is invalid.

Not every provider supports all four levels. The final state must reflect the strongest evidence actually available.

### 13.4 Agent integration

Agents should not receive KeyTurns' privileged provider credentials.

An agent-facing interface should authorize system-level operations according to policy. For example, an agent may be allowed to request a normal rotation but not execute `kill --all`.

The MCP interface should reuse the same authorization and application services as the CLI. It must not create a second, weaker security path.

### 13.5 KeyTurns' own credentials and trust boundary

Provider admin credentials and the vault key sit outside the systems they manage. Before real adapters are used, the design must state:

- Who rotates each of them, how often and with what procedure.
- What to do if one leaks, including when KeyTurns itself can no longer be trusted.
- Which OS user runs KeyTurns. An agent running as the same user may be able to read the vault key or drive the local daemon, so the two should be separated.

---

## 14. Failure semantics and recovery matrix

This matrix applies to normal rotation. Emergency mode follows §7.3.

| Failure | Expected behavior |
|---|---|
| Provider unavailable during discovery | Do not start a complete rotation; report incomplete inventory |
| Replacement credential creation fails | Halt or retry according to policy; retain old generation |
| Secret delivery fails | Do not revoke old credential |
| Consumer activation fails | Retry or halt; record affected consumer |
| Consumer verification fails | Do not commit normal rotation |
| Component health check fails | Halt and preserve evidence |
| Process crashes mid-operation | Resume from durable journal |
| Revocation request fails | Report partial revocation; retry or require intervention |
| Revocation result is uncertain | Mark unconfirmed, not revoked |
| Old credential already revoked | Reconcile and treat as desired state only after verification |
| Rollback is impossible | Enter recovery workflow; do not claim rollback succeeded |

A normal rotation should be considered complete only when all policy-required postconditions are satisfied.

---

## 15. CLI and application API

The CLI should expose system-level actions:

```bash
keyturns init sys01-dev
keyturns system list
keyturns system inspect sys01-dev

keyturns rotate sys01-dev --dry-run
keyturns rotate sys01-dev
keyturns rotate sys01-dev --mode rolling
keyturns rotate --all

keyturns status sys01-dev
keyturns resume sys01-dev
keyturns reconcile sys01-dev

keyturns kill sys01-dev
keyturns kill --all

keyturns audit sys01-dev

# Inspect and reconcile rendered destinations
keyturns delivery list sys01-dev
keyturns delivery inspect sys01-dev
keyturns delivery verify sys01-dev
keyturns delivery reconcile sys01-dev
```

`--mode` overrides the manifest strategy for one run. `rotate --all` rotates systems one at a time in name order and stops at the first system that does not complete. `resume` prompts for any value an operator must supply.

The application layer should expose equivalent operations so that CLI, HTTP, automation, and MCP use the same domain and authorization paths.

Provider-level operations may exist for adapter development and diagnostics, but they should not define the normal product experience.

---

## 16. Testing strategy

Testing the happy path is insufficient. Rotation is a distributed workflow with irreversible external side effects.

### 16.1 Unit tests

- Domain state transitions
- Policy evaluation
- Generation lifecycle
- Dependency planning
- Adapter capability evaluation
- Idempotency behavior

### 16.2 Integration tests

- Simulated multi-component system
- Multiple credentials per component
- Multiple consumers per credential
- Parallel and dependency-ordered actions
- Successful coordinated rotation
- Rolling rotation
- Emergency revocation

### 16.3 Failure-injection tests

Inject failure or process termination:

- Before and after every external side effect
- Between provider creation and vault persistence
- Between secret staging and consumer activation
- During verification
- During commit
- During revocation
- After provider success but before journal acknowledgement

Verify that recovery does not create uncontrolled duplicate credentials or revoke the wrong generation.

### 16.4 Invariant tests

At minimum:

- A normal rotation does not revoke the old generation before required cutover evidence exists.
- A completed rotation has all required evidence.
- A system cannot have two authoritative active generations.
- Repeated actions are idempotent or reconcile provider state.
- Emergency revocation follows its separate authorization and policy path.
- Unsupported required resources prevent a false success result.

Property-based and model-based tests should explore concurrent operations and unexpected failure sequences.

---

## 17. MVP implementation plan

### Phase 0 — Domain and protocol

- Define domain IDs and entities.
- Define manifest schema.
- Define adapter capability model.
- Define state machine and action journal.
- Define operation and evidence semantics.

**Exit criterion:** a written protocol and validated example manifests.

### Phase 1 — Simulated engine

- Build the Rust workspace, starting with three or four crates and splitting them as boundaries settle.
- Implement SQLite journal.
- Implement planner and durable orchestration.
- Implement simulated lifecycle, delivery, and verification adapters.
- Add failure injection and process-restart recovery.

**Exit criterion:** a multi-component system can rotate, fail, resume, reconcile, and complete deterministically.

### Phase 2 — Initial real adapters

1. PostgreSQL alternating roles, with `dotenv` delivery and Docker Compose service recreation.
2. Redis ACL password overlap.
3. GitHub as an `operator_replaced` credential, to test the manual path.

**Exit criterion:** a real system can complete an evidence-gated rotation with an auditable result.

### Phase 3 — Security and operations

- Encrypted local vault.
- Least-privilege control identities.
- Audit and redaction.
- Emergency revocation.
- Better recovery and operator workflows.

### Phase 4 — Agent-native interfaces

- MCP server.
- Agent authorization policy.
- Session-aware rotation requests.
- Optional daemon and scheduled system rotation.

---

## 18. Open design decisions

These should be resolved through implementation spikes rather than assumed:

1. **Inventory authority:** Is the manifest the source of truth, or should KeyTurns merge declared and discovered inventory?
2. **Credential ownership:** Does KeyTurns create and own credentials, or can it coordinate credentials owned by external secret managers?
3. **Consumer registration:** How are dynamic consumers such as short-lived agent sandboxes enrolled and confirmed as retired?
4. **Generation semantics:** Is a generation global to the system or independently versioned per component with a system-level release marker?
5. **Concurrency:** Should a system permit only one active rotation, and how should emergency revocation interact with an in-progress rotation?
6. **Control-plane deployment:** Is the first release local-only, or should a daemon coordinate remote systems?
7. **Provider capability gaps:** What is the policy when a provider cannot create an overlapping credential or independently verify revocation?

### Recommended initial decisions

- Manifest is the declared source of truth; adapters can add observed inventory and report drift.
- KeyTurns stores credential material only when needed and supports external vault references.
- Dynamic consumers must register and deregister through explicit lifecycle hooks or adapters.
- Use component-level credential generations with a system-level generation/commit record if components cannot rotate atomically. Delivery receipts record the credential version for each binding, since one file can mix components.
- Permit one normal rotation per system; emergency revocation can preempt it under explicit policy.
- Start with a local daemon/CLI architecture and SQLite.
- Unsupported safe-rotation capabilities must be surfaced in dry-run and require an explicit policy decision.

---

## 19. Success criteria

The MVP is successful when:

1. A user can define a multi-component system once.
2. A single system-level command plans and coordinates all registered credential rotations.
3. New credentials are propagated to all required consumers.
4. The engine verifies cutover before normal old-credential revocation.
5. The operation survives process termination and can resume or reconcile.
6. Partial failures are explicit and never reported as full success.
7. Old credential revocation is verified to the level supported by the provider.
8. Every operation produces an auditable evidence record.

**KeyTurns is successful when developers think in systems, not individual keys.**
