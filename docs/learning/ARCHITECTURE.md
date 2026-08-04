# Architecture for a learner

## The shortest useful mental model

Barrikade Lens turns observations from a computer, source repository, or Kubernetes cluster into one privacy-checked evidence graph. The graph can be printed locally or uploaded to Lens Hub, where PostgreSQL maintains current organizational inventory and history.

The common data contract is more important than any individual scanner:

```text
collector input
    ↓
evidence
    ↓
entities + relationships
    ↓
Discovery Snapshot 1.1
    ↓
validation
    ↓
local export or Hub ingestion
```

## The three Go programs

| Program | Entry point | What it owns | Needs external infrastructure? |
|---|---|---|---|
| `barrikade-lens` | `cmd/barrikade-lens/main.go` | Local CLI/TUI, endpoint scans, repository scans, enrollment, and the managed endpoint service | No for standalone scans; yes for enrollment/upload |
| `lens-hub` | `cmd/lens-hub/main.go` | HTTP API, authentication, PostgreSQL ingestion workers, catalog enrichment, GitHub App work, exports, and UI hosting | PostgreSQL; some optional features need network access |
| `lens-k8s` | `cmd/lens-k8s/main.go` | Read-only Kubernetes watching, inventory reduction, snapshot creation, and Hub upload | Kubernetes API and an enrolled Hub |

`main` is intentionally thin in each program. It assembles dependencies, handles process lifetime, and hands work to packages under `internal/`.

## Repository map

### Contract and graph rules

- `pkg/discovery/types.go` defines the language-neutral graph envelope.
- `pkg/discovery/identity.go` creates deterministic entity, evidence, and relationship IDs.
- `pkg/discovery/privacy.go` sanitizes URLs and locators and identifies forbidden keys.
- `pkg/discovery/validation.go` enforces graph integrity and the privacy boundary.
- `pkg/discovery/merge.go` combines independent discovery snapshots.
- `pkg/discovery/digest.go` hashes inventory content without delivery metadata.

This is the only package under `pkg/`, which signals that it is the stable package intended for reuse outside its immediate parent packages.

### Collection and detection

- `internal/detector/` loads and validates declarative signatures from `builtin.yaml`.
- `internal/scanner/builder/` de-duplicates evidence and graph objects and calculates confidence.
- `internal/scanner/endpoint/` inspects local user profiles, known paths, configuration metadata, processes, listeners, skills, agents, and model caches.
- `internal/scanner/repository/` inspects repository manifests, source imports, descriptors, API/workflow documents, CI, and deployment files.
- `internal/scanner/kubernetes/` converts a reduced Kubernetes inventory into the common graph.
- `internal/scanner/mcpconfig/` and `internal/scanner/skillconfig/` parse privacy-safe subsets of specific formats.
- `internal/probe/` performs explicitly allowlisted, metadata-only HTTP handshakes.

### Local application

- `internal/cli/root.go` defines commands and connects scanners to exporters or the TUI.
- `internal/exporter/` writes human, JSON, NDJSON, and CycloneDX output.
- `internal/tui/` renders an interactive terminal view.
- `internal/config/` privately loads and atomically saves enrollment state.
- `internal/managed/` schedules repeated scans and uploads only changed inventory.
- `internal/hubclient/` enrolls collectors, rotates tokens, and uploads snapshots.
- `internal/service/` installs or removes the platform-specific background service.
- `internal/identity/` owns the persistent installation identity used during enrollment.

### Organization-wide application

- `internal/hub/server.go` defines HTTP routes and request/response boundaries.
- `internal/hub/auth.go` and `internal/hub/oidc.go` authenticate collectors and users.
- `internal/hub/worker.go` normalizes queued snapshots transactionally.
- `internal/hub/queries.go`, `executive.go`, and `posture.go` serve inventory and projections.
- `internal/hub/webhooks.go` delivers signed change notifications.
- `internal/hub/github.go` schedules and performs GitHub repository scans.
- `internal/hub/database.go` embeds and applies immutable SQL migrations.
- `internal/catalog/` provides replaceable catalog enrichment.
- `internal/githubapp/` wraps GitHub App authentication and content access.
- `internal/kubecontroller/` watches Kubernetes objects and invokes the Kubernetes scanner.

### Non-Go surfaces

- `hub-ui/` is the React Hub interface.
- `npm/` is the no-download launcher and platform package metadata.
- `api/` contains the JSON Schema and OpenAPI contracts.
- `deploy/` and `packaging/` contain deployment and service definitions.

## Component flow

```mermaid
flowchart LR
    subgraph Sources
        E["Endpoint scanner"]
        R["Repository scanner"]
        K["Kubernetes scanner"]
    end

    D["Declarative detector pack"]
    B["Graph builder"]
    S["Discovery Snapshot 1.1"]
    V["Normalize + validate"]
    X["Local exporters / TUI"]
    C["Managed or Kubernetes client"]
    A["Hub HTTP API"]
    Q["PostgreSQL ingestion queue"]
    W["Normalization worker"]
    P["Current inventory + observations + history"]
    U["Queries, UI, exports, webhooks"]

    D --> E
    D --> R
    D --> K
    E --> B
    R --> B
    K --> B
    B --> S
    S --> V
    V --> X
    V --> C
    C --> A
    A --> Q
    Q --> W
    W --> P
    P --> U
```

The builder is used inside each scanner; the diagram separates it to make its responsibility visible.

## The central data model

`discovery.Snapshot` is one observation envelope:

- identity: schema, snapshot, organization, source, and target IDs;
- origin: source type, collector, scope, and observation time;
- semantics: entities, relationships, and evidence;
- quality: coverage and scan errors;
- reconciliation: full/incremental flag and sequence number.

An `Entity` is a node such as an agent, framework, repository, runtime, model, or API service.

A `Relationship` is a typed edge such as `uses`, `defined_in`, `runs_on`, or `provides`. Its `From` and `To` values must reference entities in the same snapshot.

`Evidence` explains why a node or edge exists without storing private source content. It includes a detector, method, evidence family, specificity, privacy-safe locator, content hash, and timestamp.

The graph is not accepted merely because it serializes as JSON. `Snapshot.Validate` checks required fields, source types, timestamps, unique entity IDs, relationship endpoints, evidence references, confidence values, attribute types, and forbidden sensitive keys.

## Source, target, and organization

These IDs answer different questions:

- `OrganizationID`: whose namespace is this? Stable IDs are salted with it.
- `TargetID`: what real thing is being observed, such as an endpoint or repository?
- `SourceID`: which enrolled collector or integration supplied this observation?
- `SnapshotID`: which individual scan produced this envelope?

A target can be observed over time by a source. The Hub retains the source-specific observation separately from the organization-level aggregate.

## Confidence

`internal/scanner/builder/builder.go` calculates confidence from evidence:

| Evidence | Confidence |
|---|---|
| Explicitly validated authoritative descriptor | `confirmed` |
| Two independent high-specificity evidence families | `confirmed` |
| One high-specificity family | `likely` |
| Anything weaker | `possible` |

Two high-specificity observations from the same family count once. This prevents repeated versions of the same clue from pretending to be independent corroboration.

The `Authoritative` flag is kept in the builder’s private bookkeeping rather than serialized in `Evidence`. A scanner may set it only after validating a product- or protocol-defined shape.

## Privacy boundary

The design avoids collecting content and then trying to clean it later:

- scanners extract narrow metadata rather than returning entire documents;
- absolute paths are made relative to the scan root or organization-salted hashes;
- URLs lose user information, query strings, and fragments;
- MCP parsing retains environment variable names and credential presence, not values;
- skill and custom-agent parsing retains validated names, not instruction bodies;
- `Snapshot.Validate` recursively rejects sensitive attribute keys;
- tests serialize snapshots and search for fixture secrets.

The main files are `pkg/discovery/privacy.go`, `pkg/discovery/validation.go`, `internal/scanner/mcpconfig/parser.go`, `internal/scanner/skillconfig/parser.go`, and the scanner tests.

## Four execution paths

### 1. Standalone scan

`barrikade-lens scan` loads a detector pack, runs one scanner, validates the snapshot, and writes it directly. PostgreSQL and the Hub are absent.

### 2. Managed endpoint scan

`internal/managed.Runner` loads enrollment configuration, scans eligible profiles, merges their snapshots, computes a delivery-independent digest, and uploads only changed incremental inventory. Filesystem events are debounced; process/listener and full scans run periodically.

### 3. Kubernetes scan

`internal/kubecontroller.Controller` watches permitted Kubernetes objects, reduces them to a privacy-safe `scanner.Inventory`, asks `internal/scanner/kubernetes` to build a snapshot, and uploads it. It does not read Secret values or execute inside pods.

### 4. Hub ingestion

The Hub authenticates a submitted snapshot, validates source/target ownership, and places the raw JSON in `ingestion_jobs`. A worker claims one pending job with `FOR UPDATE SKIP LOCKED`, normalizes the graph in a transaction, records evidence and changes, reconciles omissions, clears successful raw payloads, and commits.

On a full snapshot, a source observation becomes stale after two consecutive misses and leaves current inventory after three. Organization-level entities may remain current if another source still observes them.

## Important invariants

When reading or changing the code, protect these:

1. Evidence exists before an entity or relationship refers to it.
2. IDs are deterministic for the same organization and canonical key.
3. Display names are not identity keys.
4. Relationship endpoints exist in the snapshot.
5. Private content, credentials, full commands, and absolute paths do not escape.
6. A framework import does not manufacture an agent.
7. Supporting runtimes do not become root autonomous systems.
8. Incremental snapshots do not remove omitted observations.
9. Full snapshots reconcile omissions only after repeated misses.
10. A failure in optional catalog enrichment does not block discovery.

## Check your understanding

Without looking back, answer:

1. Why is `pkg/discovery` separate from the scanners?
2. Why does the builder track evidence families?
3. What is the difference between a target and a source?
4. Why does the API queue snapshots instead of normalizing in the HTTP handler?
5. Where is private data rejected?
6. Why can an entity remain current after one source stops observing it?
