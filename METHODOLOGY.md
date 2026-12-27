# Benchmark Methodology & Reproduction Guide

This document defines the exact test harnesses, hardware prerequisites, measurement boundaries, and pass/fail gates used for the hardware numbers published in the [2027 AI Agent Sandbox Matrix](README.md).

## Core Principles

1. **Strict Separation of Simulated vs. Hardware Evidence:** Synthetic/stub runs (`--mode simulated`) validate JSON schemas and percentile math only and must **never** be cited as performance benchmarks. Published numbers require `measurement_mode: "hardware"` and `is_hardware_measurement: true`.
2. **VM Readiness Timing & Boundary Disclosure:** Startup latency is measured through guest readiness (running VM with confirmed boot ID / readiness check), **not** just hypervisor process spawn time. In the 2026-12-27 hardware archive ([`docs/benchmarks/v0.2-hardware/`](https://github.com/SingularityX-Evolution/hybridbox/tree/main/docs/benchmarks/v0.2-hardware)), the harness timed local Go runtime adapter calls (`Create` / `ClaimWarmVM`) sequentially with `N = 3` samples per path on shared hosts (excluding control-plane API and client round-trip); this boundary is stated alongside every published number.
3. **Unrounded Threshold Evaluation:** All pass/fail gates (p50 reduction, p95 claim latency, FastCDC upload ratio) are evaluated on unrounded floating-point statistics.
4. **Transparent Failure Modes:** If a capability has a runtime boundary (for example, `v0.2.0` creator-side public web egress applying only to Apple Silicon Mac `mac-vz` nodes), the benchmark explicitly scopes the test to supported runtimes rather than extrapolating.

---

## Hardware & Software Prerequisites

### 1. Linux KVM Compute Host (`linux-firecracker`)
- **Architecture:** `amd64` (x86-64) or `arm64`
- **Virtualization:** Hardware `/dev/kvm` access (bare metal or nested virtualization explicitly enabled; do not assume `/dev/kvm` exists in a generic cloud VM)
- **Runtime:** Firecracker `v1.17.0` + Jailer + seccomp mode 2 + cgroup v2 (`cpu.max`, `memory.max`, `pids.max`, `io.max`) + per-VM `netns` / `nftables`
- **Storage:** Local NVMe SSD (ext4 for default `overlay-ro` CoW mode; optional XFS `reflink=1` for `FICLONE` testing)
- **Reference Test Host:** `Debian 13, amd64, 30 logical CPUs, ~226 GiB RAM, nested KVM, Firecracker v1.17.0, ext4`

### 2. Apple Silicon Compute Host (`mac-vz`)
- **Architecture:** Apple Silicon (`arm64`)
- **Runtime:** Lima `2.2.1` with Apple Virtualization (`vz`) backend + APFS filesystem (`clonefile(2)` support) + Seatbelt offline profile
- **Reference Test Host:** `Apple M3 Ultra, arm64, 32 logical CPUs, 512 GiB RAM, macOS 15.6.1, APFS, Lima 2.2.1 (Apple Virtualization)`

### 3. Software Toolchain
- Hybridbox commit/tag: `479ac079` (measured `2026-12-27`)
- Go `1.27.2`, Python `3.12+`
- Pinned Ubuntu 24.04 LTS developer base image (`images/dev-toolchain.json`) with pre-installed verified `sbx-guest-helper`

---

## Track 1: Startup Latency — Cold Full-Copy vs. CoW vs. Warm Pool Claim

### What Is Measured
Three creation paths are benchmarked on identical offline guest specifications (`vcpu=2`, `memory_mib=2048`, `workspace_gib=1`; Linux copy rootfs `4 GiB`):

1. **Cold Full-Copy (`--cow-mode copy`):** Full byte-for-byte copy of the golden rootfs + fresh workspace initialization + VM boot + guest readiness.
2. **CoW Cold Start (`--cow-mode overlay-ro` on Linux / APFS `clonefile(2)` on macOS):**
   - Linux: shared read-only rootfs + pre-allocated bounded `fallocate` overlay + 1 MiB read-only `seed.img` (zero `debugfs -w` invocations) + VM boot + guest readiness.
   - macOS: APFS `clonefile(2)` clone of stopped golden system/workspace disk template + VM boot + guest readiness.
3. **One-Way Warm Pool Claim (`--warm-pool-config FILE`):**
   - A zero-tenant, completely offline blank VM is pre-booted in a matching `(environment, vcpu, memory_mib, disk_gib)` bucket.
   - On claim, the node refreshes SSH host keys and entropy, binds the new `sandbox-id` and tenant key, applies network policy, and hands off readiness.
   - **No-Recycle Rule:** Every claimed VM is destroyed after the run; the pool replenishes from a clean boot before the next sample.

### Reproduction Commands

```sh
# Tested against Hybridbox v0.2.0 / 479ac079
# 1. Inspect local simulated harness schema (never publish simulated numbers)
python3 scripts/benchmarks/m2_benchmark.py --mode simulated --format markdown

# 2. Collect real hardware timing samples via cmd/sbx-runtime-smoke and node agent runs,
#    writing a hardware evidence JSON with measurement_mode="hardware" and
#    is_hardware_measurement=true, then validate & render:
python3 scripts/benchmarks/m2_benchmark.py \
  --mode hardware \
  --input-json /path/to/hardware-evidence.json \
  --format both \
  --output-dir ./benchmark-results
```

### Pass Gates & Measured Summary (`2026-12-27`, `N = 3` sequential samples/path)
> **Overall Validator Status:** Replaying `scripts/benchmarks/m2_benchmark.py --mode hardware --input-json docs/benchmarks/v0.2-hardware/sanitized-evidence.json` exits **1** (`overall_passed: false`) because Linux missed both startup gates. Partial Apple Silicon data live in `docs/benchmarks/v0.2-hardware/mac-vz/partial-evidence.json` (no Mac validator report can be issued without a nonempty claim array).

- **Gate A (CoW speedup):** CoW p50 latency must be `>= 50%` faster than Cold Full-Copy p50.
  - Linux (`linux-firecracker`): Cold p50 `20038.86` ms (20.04s) -> CoW p50 `12413.41` ms (12.41s), **`38.05%` reduction — FAIL** (below `>= 50%` gate; required a rebuilt guest kernel with `CONFIG_OVERLAY_FS=y` and seed-enabled root image).
  - macOS (`mac-vz`): Cold p50 `56119.76` ms (56.12s) -> CoW p50 `21784.29` ms (21.78s), **`61.18%` reduction** (using a prepared template and a test-harness registration workaround moving aside Lima's newly generated initial disk before cloning; stock registration failed on this setup).
- **Gate B (Warm Pool claim):** Warm Pool claim p95 must be `< 1500 ms` (stretch target `< 500 ms` on Linux Firecracker).
  - Linux (`linux-firecracker`): Warm Pool p50 `2041.85` ms (2.04s), p95 `2068.00` ms (2.07s) — **FAIL** (above `< 1500 ms` gate; p95 is descriptive only at `N = 3`).
  - macOS (`mac-vz`): **N/A (incomplete)** — both APFS clone and fresh-disk prefill attempts timed out at the 180s observation window during an overlapping maintenance window, so no claim was issued; pending retest in a dedicated window.

---

## Track 2: Type A Snapshot Incremental Deduplication (FastCDC 5% Mutation)

### What Is Measured
1. Populate `/workspace` with a deterministic multi-file codebase/dataset.
2. Create a baseline Type A encrypted snapshot (`filetree-cdc-v1`: canonical POSIX file tree -> FastCDC rolling-hash chunks -> `zstd` -> `AES-256-GCM` with random per-snapshot DEK wrapped by KEK).
3. Mutate strictly within the **4.5%–5.5%** mutation band (`mutation_numerator / mutation_denominator` verified by `m2_benchmark.py`).
4. Create an incremental snapshot and measure newly uploaded ciphertext bytes versus logical workspace bytes.

### Reproduction Commands

```sh
# Tested against Hybridbox v0.2.0 / 479ac079
hbx snapshot create "$SANDBOX_ID" --name bench-base --wait --json
# ... apply deterministic 5% mutation inside /workspace ...
hbx snapshot create "$SANDBOX_ID" --name bench-incr-5pct --wait --json
```

### Pass Gate & Measured Result
- **Gate:** New uploaded byte ratio `< 15%` of logical workspace size under a verified 5% mutation (`4.5%–5.5%` band).
- **Measured (`PASS`):** New uploaded byte ratio = `5.00%` (`1,048,715 B` new encrypted chunk bytes / `20,971,520 B` logical workspace on both Linux and Mac; validator byte savings = `95.00%`; chunk reuse = `21/22` [`95.45%`] on Linux and `20/21` [`95.24%`] on Mac; 20 x 1 MiB random files with 1 file flipped).

---

## Track 3: Bidirectional Cross-Architecture Snapshot Restore & Secret Exclusion

### What Is Measured
1. Inject a canary secret into `/run/sbx-secrets` (RAM-only `tmpfs`, `TMPFS_MAGIC`) alongside real workspace files, symlinks, and subdirectories in `/workspace`.
2. Snapshot on `linux-firecracker (amd64)` -> restore onto `mac-vz (arm64)`.
3. Snapshot on `mac-vz (arm64)` -> restore onto `linux-firecracker (amd64)`.
4. Verify:
   - Exact byte-for-byte match of `CanonicalTreeSHA256` across source and restored `/workspace` trees.
   - Zero leakage of `/run/sbx-secrets` or `/run/sbx-mounts` into the snapshot manifest or restored guest.
   - Fail-Closed rejection if any ciphertext chunk or manifest byte is tampered with.

### Reproduction Commands

```sh
# Tested against Hybridbox v0.2.0 / 479ac079
python3 scripts/acceptance/m2_cross_platform_snapshot.py --help
# Run end-to-end cross-platform restore:
hbx create mac-restored --egress offline --node "$MAC_NODE_ID" \
  --runtime mac-vz --environment /path/to/env-mac.json \
  --from-snapshot "$LINUX_SNAPSHOT_ID" --wait
```

- **Measured Status:** `PASS (amd64 -> arm64: 41e96ad7a50ce9cb...; arm64 -> amd64: 1d9b865806913086...; secrets_excluded=true)`

---

## Track 4: Creator-Side Egress `<1s` Fail-Closed Verification (Mac Nodes Only)

### Scope Boundary
In Hybridbox `v0.2.0`, creator-side public web egress is supported on **Apple Silicon Mac (`mac-vz`) nodes only**. Linux Firecracker nodes do not support creator-side public web egress in `v0.2.0` and explicitly reject host-NAT bypass combinations (`400 unsafe_egress`).

### What Is Measured
1. Start `hbx daemon --node creator-laptop --derp-map <url> --upstream-file ~/.hybridbox/upstream.txt` (mode `0600`) on a creator workstation.
2. Bind a Mac-node sandbox to `egress_mode: "creator"` and establish an active outbound HTTPS stream through `127.0.0.1:3128`.
3. Terminate `hbx daemon` abruptly (`SIGKILL`) or drop its control-plane network link.
4. Measure wall-clock time until the active stream inside the guest fails closed and subsequent requests fail without falling back to the compute node's internet connection.

### Expected Bound & Verification Status
- **Control-Plane Constants (`internal/egress/daemon.go:58-59`):** `HeartbeatInterval = 200ms`, `NodeTimeout = 650ms`, grant check timeout `240ms`, monotonic `TargetLeaseEpoch`.
- **Verification Status:** Enforced by lease constants and verified by automated unit/integration tests (`go test ./internal/egress ./internal/control`) with zero fallback to compute node egress; live multi-host wall-clock cut-off was not separately timed in the 2026-12-27 M2 hardware archive and remains pending a dedicated multi-host capture.

---

## Submitting Third-Party Sandbox Benchmarks

To add benchmark results for E2B, Daytona, Modal, Fly Sprites, Microsandbox, or Docker Sandboxes:
1. Measure **end-to-end readiness** (API call to first `exec` exit `0` inside the sandbox), not hypervisor boot alone.
2. Report sample count (`N >= 10`), `min`, `mean`, `p50`, `p95`, and `max` in milliseconds.
3. Include exact CLI/SDK version, region or bare-metal hardware spec, and full reproduction script under `benchmarks/<project>/`.

For the narrative architectural comparison between E2B and Hybridbox, see [hybridbox.singularity-x.ai/en/docs/compare/e2b/](https://hybridbox.singularity-x.ai/en/docs/compare/e2b/).
