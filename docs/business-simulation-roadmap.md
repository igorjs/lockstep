<!-- SPDX-License-Identifier: Apache-2.0 -->

# Lockstep 1.0: business simulation implementation roadmap

Status: proposed. Baseline: main at `6bf77175c6db8757340dbb67b001dc883d7a6ad0`, reviewed 17 December 2026. Tracking epic: [#78](https://github.com/igorjs/lockstep/issues/78).

## 1. Objective and scope

Deliver a CPU-only, embeddable Rust engine for reproducible business process simulation and scenario experiments. Preserve the existing deterministic fixed-step framework and its consumers. Add a discrete-event runtime rather than redesigning the fixed-step runner. Provide a stable Rust API and versioned JSON interface for independent hosting platforms.

The original [framework roadmap](roadmap.md) and [release requirements](release.md) remain authoritative for the original milestones. This document adds a separate business simulation release track. The release numbers below are proposals, not published releases. The public stability commitment applies to explicitly listed core and business interfaces, not automatically to every game-specific crate.

Non-goals: GPU inference, LLMs, mandatory databases, HTTP server, SaaS tenancy, workflow scheduling, arbitrary customer scripts, graphical modelling tools, learned predictions, general-purpose optimisation, rewriting existing game modules or pursuing spatial benchmarks unrelated to business simulation.

## 2. Current implementation and gaps

| Area | Existing foundation | Work required |
|---|---|---|
| Execution | Fixed-step Simulation, Runner and Clock | Independent discrete-event execution, limits and cancellation |
| Time | Integer clock position, fixed-point elapsed time | Explicit integer event time units, checked arithmetic |
| State | Generational entities, snapshots and restoration | Event queue, pending work, sequence counter and model state in DES checkpoint |
| Randomness | Named PCG streams | Versioned unbiased sampling, independent replication seeds, bounded stream cardinality |
| Recording | Intent replay, state hashes, migrations | RecordingSet versioning, CLI migration, event-run replay and reproducibility manifest |
| Arithmetic | Fixed32, Money, Currency | Checked business arithmetic and explicit overflow errors; preserve legacy wrapping semantics |
| Business primitives | Inventory, crafting, checkout, ledger, attributes | Data-only queues, resources and process definitions |
| Statistics | Seeded game outcomes | Replicate runner, uncertainty summaries, analytical validation |
| Interface | Rust crates, headless fixture runner | Versioned model and request schema, generic CLI |
| Release | Documented CI, fuzzing and package scripts | Verified MSRV, release artifacts, compatibility matrix, measured budgets and pilot |

Specific findings from the reviewed source:

- `crates/lockstep-core/src/simulation.rs` defines a fixed-step trait and context. DES must not be implemented by faking frame time.
- `runner.rs` documents excess real-time dropping in frame-driven advance. Use explicit event horizons for business time and retain step_once for legacy consumers.
- `save.rs` excludes queued intents and unspent frame time. A DES checkpoint must include pending events and any accepted work required for exact continuation.
- `streams.rs` uses modulo reduction in range and 24-bit precision in unit. Preserve historical fixtures; introduce a separately versioned sampler.
- `math/fixed.rs` intentionally wraps arithmetic. Do not reuse wrapping operations for critical business accounting or time.
- Existing hashes are reproducibility checks, not cryptographic authentication of untrusted artifacts.
- The original roadmap documents G6 (release), G7 (CLI conversion), G8 (recording sets), G5 (fuzzing) and G3 (bisect precision). G2 is an accepted spatial performance departure and not a business MVP blocker.
- No release or open issues were returned by the repository queries at the start of this planning pass. No tests, builds or benchmarks were independently executed during the review.

## 3. Target architecture

```mermaid
flowchart TD
    A[JSON model or Rust caller] --> C[lockstep-contract]
    C --> P[lockstep-process validator and compiler]
    P --> D[lockstep-des]
    C --> X[lockstep-experiments]
    X --> P
    D --> K[lockstep-core reusable primitives]
    F[Existing fixed-step runtime] --> K
    D --> M[Metrics and checkpoints]
    M --> X
    X --> R[Experiment summaries]
    C --> H[Headless CLI]
    H --> P
    H --> X
```

Proposed crate boundaries, subject to small design ADRs before implementation:

| Crate | Responsibility |
|---|---|
| lockstep-core | Existing fixed-step API, reusable deterministic state and math primitives |
| lockstep-des | Event queue, simulated time, transitions, limits, snapshots |
| lockstep-process | Declarative model validation, resource and queue semantics, model compiler |
| lockstep-experiments | Sampling interface, replicate execution, statistics and comparison |
| lockstep-contract | Stable serialisable request, result, schema and diagnostic types; no runtime dependency cycle |
| lockstep-headless | Existing fixture commands plus business model commands; file I/O at the boundary |

Keep crate count flexible: start as modules if that reduces complexity. Do not make the existing core depend on the new business modules. No engine-to-engine or Temporal dependency inside the kernel.

## 4. Implementation order and gates

P0 means required for the supported 1.0 scope. P1 is a validation deliverable that remains required by the release gate unless the maintainer explicitly changes the scope. Each work item should have one or more reviewable PRs, independent tests and updated docs. Issue links are the execution backlog.

| Release | Work item | Dependency | Gate |
|---|---|---|---|
| 0.1.x | [LS01 / #79](https://github.com/igorjs/lockstep/issues/79) baseline and packaging | None | Reproduce current tests, MSRV and release checks; baseline measurements |
| 0.2.x | [LS02 / #80](https://github.com/igorjs/lockstep/issues/80) validation and limits | LS01 | Checked business arithmetic, hostile input tests, typed budget outcomes |
| 0.2.x | [LS03 / #81](https://github.com/igorjs/lockstep/issues/81) replay and migration | LS01 | Versioned sets, legacy fixture migration, supported checkpoint equivalence |
| 0.3.x | [LS04 / #82](https://github.com/igorjs/lockstep/issues/82) DES runtime | LS02, LS03 | Event ordering, time jumps, bounded execution, complete snapshots |
| 0.4.x | [LS05 / #83](https://github.com/igorjs/lockstep/issues/83) process models | LS04 | Data-only queue and resource models, conservation tests |
| 0.5.x | [LS06 / #84](https://github.com/igorjs/lockstep/issues/84) random sampling | LS02, LS04 | Versioned unbiased sampling and seeded golden vectors |
| 0.5.x | [LS07 / #85](https://github.com/igorjs/lockstep/issues/85) experiments | LS04, LS05, LS06 | Deterministic replicate ordering, correct statistics and incomplete-run handling |
| 0.6.x | [LS08 / #86](https://github.com/igorjs/lockstep/issues/86) public interface | LS03, LS05, LS07 | JSON and Rust contracts, CLI, schema drift tests |
| 0.7-0.8.x | [LS09 / #87](https://github.com/igorjs/lockstep/issues/87) reference consumers | LS05, LS07, LS08 | Service desk, workforce and warehouse examples with independent expected results |
| 0.9.x | [LS10 / #88](https://github.com/igorjs/lockstep/issues/88) release candidate | LS02-LS09 | Fuzz, recovery, compatibility, resource benchmarks and licence review |
| 1.0.0 | [LS11 / #89](https://github.com/igorjs/lockstep/issues/89) pilot and stable release | LS08-LS10 | External/pilot integration, documented supported contract and maintainer approval |

```mermaid
flowchart LR
    A[LS01 baseline] --> B[LS02 hardening]
    A --> C[LS03 compatibility]
    B --> D[LS04 DES]
    C --> D
    D --> E[LS05 process]
    B --> F[LS06 sampling]
    D --> F
    E --> G[LS07 experiments]
    F --> G
    G --> H[LS08 interface]
    C --> H
    H --> I[LS09 examples]
    I --> J[LS10 RC]
    J --> K[LS11 pilot and 1.0]
```

### 4.1 Baseline and hardening

Run the existing just ci and release-check on a clean checkout. Record platform, compiler, lockfile, commit and hardware. Verify the declared Rust 1.97 MSRV or document a revised supported version based on actual toolchain availability and build results. Add package verification in dependency order and check registry name availability before publication. Publishing and tagging require explicit maintainer approval.

Establish limits at the JSON and binary boundary before constructing large collections. Reject malformed models, invalid time units, invalid probabilities, references and unsupported artifact versions. Do not silently change historical random streams or wrapping arithmetic. Add checked operations for business execution. Cover release-mode overflow and panic behaviour. Keep operating-system memory and wall limits in the host.

Version RecordingSet; support explicit migrations and conversion commands. Retain fixtures for legacy and current formats. Document that migration can invalidate old checkpoint hashes and bisect precision is limited by checkpoint spacing.

### 4.2 Discrete-event runtime

Use integer simulation time with a documented resolution and checked conversion. Event ordering is a total order on (timestamp, priority, insertion sequence), with priority direction explicitly specified. Reject scheduling in the past. Provide step, run-until, cancel and snapshot/restore. Define the horizon as half-open for the initial contract: events exactly at the end are retained for continuation rather than processed in that run. Document and test this choice.

Start with a standard priority queue and stable IDs; optimise only from profiling. Include queue contents, current time, next sequence, state, RNG streams, cancellation state where relevant and model/version fingerprint in snapshots. Validate snapshots on restore. Limit pending events and events per timestamp; return a typed failure for zero-time event cycles and sequence or time overflow. Do not depend on wall clocks for model transitions.

Run deterministic, hand-calculated traces and compare uninterrupted execution with checkpoint/resume. Verify event ordering with property tests and test idle jumps across long horizons.

### 4.3 Declarative process runtime

Start with source, FIFO queue, resource, acquire, service delay, release, conditional branch and sink. Add only the inventory and simple resource-availability features required by the reference consumers. A model is validated data, not executable scripts. Define stable IDs, model/schema version, units, capacities and routing references. Reject unsupported branching semantics, invalid or unbounded models and zero-delay cycles. Bound graph size and runtime state even for valid cyclic processes.

Use independent invariants: arrivals equal completed plus waiting plus in-service plus explicitly rejected entities; resource usage never exceeds capacity; stock never becomes negative unless an explicitly supported backorder model permits it. Track warm-up and measurement windows separately. Avoid claims of domain compliance or real-world predictive accuracy.

### 4.4 Sampling and experiments

Implement rejection-based bounded integers and documented named seed derivation. Version random algorithms and distribution parameters. Start with constant, discrete uniform, Bernoulli and categorical sampling. Add continuous distributions only when numerical error and cross-platform guarantees are explicitly defined. Existing game smoothing is not statistical sampling.

Replicates use independent seeds derived from a stable master seed and replication ID. Parallel execution must not change which seed belongs to which replicate or reduction order. Return sample count, mean, variance, quantiles and confidence intervals when mathematically justified. Specify estimator, confidence level, treatment of warm-up and incomplete replicates. Avoid describing confidence intervals as certainty about actual business outcomes. Compare scenarios with independent replicates by default; paired comparisons need explicitly aligned common random streams and paired estimators.

Use hand-calculated D/D/1 traces and finite discrete distributions as minimum analytical tests. Add M/M/1 steady-state benchmarks only if exponential sampling is implemented and warm-up, stability and tolerance assumptions are met. Statistical acceptance tests must use fixed seed sets and prespecified tolerances, with the limitations of those tests documented.

### 4.5 Public interface and consumers

Provide validate, run, experiment, replay and resume operations. Return schema version, engine version, model fingerprint, seeds, outcome, metric definitions, warnings, usage counters and optional artifact references. Keep deterministic result data separate from nondeterministic wall-time and RSS telemetry. Define stable typed error codes and diagnostic paths. Support bounded progress reporting and cooperative cancellation.

The headless executable accepts JSON from a file or standard input. Keep output machine-readable, with diagnostics on standard error. Large traces are opt-in artifacts with size limits, not mandatory response payloads. Generate and test JSON schemas; maintain public contract golden fixtures and document compatibility.

Use the following consumers through public interfaces only:

| Consumer | Minimum model | Independent validation |
|---|---|---|
| Service desk | Arrivals, finite agents, queues, service times | Hand-calculated traces and queueing reference |
| Workforce resilience | Roster availability, absences, work demand and coverage | Synthetic schedules with independently calculated uncovered work |
| Warehouse | Arrival, picking, packing, stock, dispatch | Inventory conservation and manually checked throughput |

Use synthetic or explicitly licensed inputs. Keep adapters to external proprietary engines outside the public repository. Reference examples demonstrate behaviour, not calibrated industry predictions.

## 5. Proposed JSON contract

Illustrative shape only; implementation must finalise names, numeric units and versioning in LS08.

```json
{
  "schema_version": 1,
  "model": {
    "id": "service-desk",
    "time_unit": "second",
    "resources": [{"id": "agent", "capacity": 3}],
    "nodes": [
      {"id": "arrivals", "type": "source", "interval_seconds": 60, "next": "queue"},
      {"id": "queue", "type": "fifo", "capacity": 100, "next": "service"},
      {"id": "service", "type": "service", "resource": "agent", "duration_seconds": 120, "next": "done"},
      {"id": "done", "type": "sink"}
    ]
  },
  "experiment": {"seed": 42, "replications": 10, "horizon_seconds": 28800},
  "limits": {"max_events_per_replication": 100000, "max_pending_events": 10000}
}
```

A service node is a convenience composition of acquire, delay and release, not a separate scheduler. Define queue-full behaviour explicitly during LS05. Constant arrival and service times make the example deterministic even across different seeds; stochastic scenarios should be introduced in the sampling milestone.

Suggested outcome codes: completed, cancelled, limit_exceeded, invalid_model, incompatible_artifact, numeric_overflow and internal_error. Partial statistics must not look like complete estimates. Deterministic results include model and engine fingerprints; execution telemetry is separate.

## 6. Reliability and resource governance

| Requirement | Verification |
|---|---|
| Reproducibility | Cross-platform fixtures for supported numeric paths; version and seed pinned |
| Recovery | Snapshot equivalence, corrupt/truncated artifact rejection and interrupted host integration tests |
| Correctness | Hand-derived traces, independent reference calculations, property tests |
| Bounded execution | Input byte, graph, event, queue, stream, replication and trace limits; host wall/RSS enforcement |
| Security | Untrusted input validation, no arbitrary scripts, dependency/licence review, no network in kernel |
| Numerical validity | Checked time and business arithmetic, versioned sampler, documented statistical tolerances |
| Performance | Measure event throughput, CPU time, peak RSS, latency and artifact size on representative workloads |
| Compatibility | Old fixed-step fixture tests, versioned contract goldens, migration tests |

Benchmark initial small, medium and large synthetic models, for example 10k, 100k and 1m processed events per run, subject to safe limits. Measure serial and bounded parallel experiments separately, recording hardware and compiler. Establish CI thresholds after baseline measurements, not before. Profile allocation hotspots and scheduler throughput before changing data structures.

Extend existing deterministic fuzzing and guided fuzzing to all new externally supplied parsers and snapshot formats. Define release-blocking checks in LS10. No critical unresolved correctness or security defects at release. Document unsupported inputs and platform-dependent numerical tolerances explicitly.

## 7. Hosting and orchestration boundary

The library remains offline and independently usable. An external host owns authentication, tenant authorisation, job persistence, billing and artifact storage. Each run or experiment has request-scoped state. Persistence is optional; checkpoints and recordings belong to the calling tenant.

```mermaid
flowchart LR
    A[External API] --> B[Durable job orchestration]
    B --> C[Resource-limited worker]
    C --> D[Lockstep Rust or JSON interface]
    C --> E[Authorised artifact storage]
    D --> F[Metrics and result]
    F --> C
    C --> B
```

For a durable workflow integration, execute simulation jobs as retryable Activities, not inside replayed workflow code. Use stable job IDs and idempotent artifact writes, persist the last completed replicate or compatible checkpoint, heartbeat progress and propagate cancellation. Large inputs and outputs stay outside workflow history. Pin model, algorithm and engine versions for recovery. The external platform chooses whether to use Temporal or another backend; the engine does not depend on one.

Deploy initially as a native Linux CPU worker or container, with explicit CPU/memory admission and per-job isolation. Native Linux x86_64 and ARM64 are priority production targets, with existing macOS, Windows and WASM regressions retained where applicable. Validate builds before advertising support. Scale independent replications horizontally only after measuring single-worker economics.

## 8. Release acceptance

Before 1.0:

- [ ] All mandatory issues linked in epic #78 are accepted or explicitly re-scoped with a documented rationale.
- [ ] Existing fixed-step behaviour is preserved or changes are explicitly versioned.
- [ ] New runtime ordering, limits, snapshots, migrations and replay guarantees are independently tested.
- [ ] Public declarative models and statistical results are validated against independent references.
- [ ] Supported platforms, toolchain, packaging, API and artifact versioning are documented.
- [ ] Release-candidate CI, fuzzing, security review and measured performance gates pass.
- [ ] Three non-game reference consumers and at least one external/pilot consumer pass acceptance.
- [ ] Maintainer reviews and approves actual publication.

## 9. Decisions and remaining uncertainty

Separate DES from fixed-step execution, preserve existing consumers, use typed data-only models, keep orchestration outside the engine and defer GPU/AI features. These are proposed architectural choices, not implemented behaviour. Confirm event time resolution, priority ordering, numeric determinism scope, public crate boundaries and the release compatibility promise in small ADRs. Benchmark targets, pilot workload, commercial costs and external engine compatibility are not yet verified. Revisit the scope only when a consumer demonstrates a requirement.

Start with LS01. LS02 and LS03 can proceed in parallel after the baseline. Do not begin a new simulation runtime until its validation and snapshot contracts are agreed.
