# Checkpoint replication and epoch fencing

Two in-memory replicas model primary and standby roles for one counter. The standby installs advancing checkpoints, promotes only when it reaches a required position and accepts writes in its new epoch.

The scenario checks standby write rejection, an attempted early promotion, out-of-order checkpoint rejection and continuation from the recovered state under a new epoch.

## Run the proof of concept

From the repository root, use the Java backend launcher to check and run the
entry point declared in [.atto.pkg.toml](.atto.pkg.toml). The demo runs the
assertions in [src/main.atto](src/main.atto) and exits with an error on failure.

```sh
atto-java --check
atto-java
```

Expected stdout from the second command:

```text
PASS state-replication
```

Here, `atto-java` is a launcher for [atto-source.java at the verified revision](https://github.com/atto-lang/atto-source.java/tree/473606254a04518d94efcd1714814ce359619743).
If you do not have a launcher, build that checkout with Maven and JDK 25, then
define this shell function with `compiler_dir` set to the checkout's absolute
path:

```sh
(cd "$compiler_dir" && mvn -q -DskipTests compile dependency:build-classpath \
  -Dmdep.outputFile=target/atto-classpath)

atto-java() {
  java --enable-native-access=ALL-UNNAMED --sun-misc-unsafe-memory-access=allow \
    -cp "$compiler_dir/target/classes:$(cat "$compiler_dir/target/atto-classpath")" \
    dev.oreslang.launcher.OresMain "$@"
}
```

Verified with the Java backend on macOS using interpreter fallback.

## Future work

The scenario assumes an external coordinator chooses a single promoted replica and stops routing to its predecessor. Elections, replicated log storage, transport and split-brain recovery are future work.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

This is proposed work, not new verification evidence. Preserve existing holds and acceptance gates.

**First executable demonstration:** Replay duplicate and reordered updates and restore stale replica.

### Architecture
- primary/replica actors
- versioned log
- snapshot adapter
- reconciliation

Keep state in explicit owners; use typed operations and bounded queues, with deterministic fixtures before real I/O.

### Milestones
1. Define state, operations, errors and a reference oracle; create an Atto package and runnable entry point if absent.
2. Implement the listed components and compare the demo with the oracle.
3. Add applicable actor isolation, cancellation, resource limits, and negative cases for invalid input, overload and duplicates.
4. Add applicable persistence and transport; test interruption, recovery, and deterministic replay.
5. Check the invariant below via property tests and bounded model checking/SMT where practical; document assumptions and counterexamples.
6. Qualify real guest execution and benchmark fixed workloads (throughput, p50/p95/p99 latency, peak memory, allocations).

### Acceptance criteria
- Monotonic applied versions; consistent snapshot boundaries.
- Distinguish planned, implemented, and executed behavior; do not claim production readiness.
- Qualify applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS separately; AOT and zero-guest-GC where supported. Record source/compiler SHA, command, runner and outcome; zero-step CI is NOT_EXECUTED and host-only tests do not certify guests.
- Keep negative tests, formal assumptions and reproducible fixtures. Report compiler/runtime/library gaps upstream.

Suggested layout: `src/` domain and adapters; `tests/` fixtures; `formal/` models; `bench/` workloads; `docs/` evidence. See [Atto specification](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

### Components and ownership
Sequence log, primary actor, replica applier, snapshot transport. Define typed operations and explicit error outcomes; state mutation belongs to a single identified owner.

### Algorithm and milestones
Begin with single-writer monotonic sequence and deterministic state reducer; require contiguous application, verify snapshot digest, replay suffix and reject epoch changes until fenced.

### Executable acceptance workload
Replicate 1000 mutations, drop/reorder/duplicate deliveries, restart follower and compare canonical state digest.

### Formal obligations
Prefix agreement, idempotent apply and snapshot-plus-suffix equivalence under stated assumptions. Document model bounds, assumptions and counterexamples; distinguish model evidence from implementation evidence.

### Benchmark
Replication lag, snapshot size, catch-up speed. Record workload, source/compiler SHAs, runner, raw measurements and allocation/peak-memory data.

### Delivery gates
- Deterministic Atto fixture, independent oracle and negative tests.
- Real guest integration, bounded resource tests and failure injection.
- Formal checks and separate applicable backend qualification; AOT and zero-guest-GC require measured evidence. Host-only and zero-step CI do not certify guest execution.
<!-- /atto-poc-implementation-v2 -->
