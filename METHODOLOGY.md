# Benchmark Methodology & Reproduction Guide

This document defines the exact test harnesses, hardware prerequisites, measurement boundaries, and pass/fail gates used for the hardware numbers published in the [2027 AI Agent Sandbox Matrix](README.md).

## Core Principles

1. **Strict Separation of Simulated vs. Hardware Evidence:** Synthetic/stub runs (`--mode simulated`) validate JSON schemas and percentile math only and must **never** be cited as performance benchmarks. Published numbers require `measurement_mode: "hardware"` and `is_hardware_measurement: true`.
2. **VM Readiness Timing & Boundary Disclosure:** Startup latency is measured through guest readiness (running VM with confirmed boot ID / readiness check), **not** just hypervisor process spawn time. In the 2026-12-27 hardware archive ([`docs/benchmarks/v0.2-hardware/`](https://github.com/SingularityX-Evolution/hybridbox/tree/main/docs/benchmarks/v0.2-hardware)), the harness timed local Go runtime adapter calls (`Create` / `ClaimWarmVM`) sequentially with `N = 3` samples per path on shared hosts (excluding control-plane API and client round-trip); this boundary is stated alongside every published number.
3. **Unrounded Threshold Evaluation:** All pass/fail gates (p50 reduction, p95 claim latency, FastCDC upload ratio) are evaluated on unrounded floating-point statistics.
4. **Transparent Failure Modes & Runtime Boundaries:** If a capability has a runtime boundary or stretch-target miss (for example, Linux Firecracker host NAT routing remaining disabled even with `v0.3.0` tunnel-only creator public web egress, or Linux warm claims missing the `500 ms` stretch target), the benchmark explicitly scopes the test and reports every caveat rather than extrapolating.

---

## Hardware & Software Prerequisites

### 1. Linux KVM Compute Host (`linux-firecracker`)
- **Architecture:** `amd64` (x86-64) or `arm64`
- **Virtualization:** Hardware `/dev/kvm` access (bare metal or nested virtualization explicitly enabled; do not assume `/dev/kvm` exists in a generic cloud VM)
- **Runtime:** Firecracker `v1.17.0` + Jailer + seccomp mode 2 + cgroup v2 (`cpu.max`, `memory.max`, `pids.max`, `io.max`) + per-VM `netns` / `nftables`
- **Storage:** Local NVMe SSD (ext4 for default `overlay-ro` CoW mode; optional XFS `reflink=1` for `FICLONE` testing). Note: the 2026-12-27 Linux hardware run used an `ext4` loop device backed by memory (`tmpfs`) with `fs-verity` enabled and initial SHA-256 verification bound before sampling (disclosed below).
- **Reference Test Host:** `Debian 13, amd64, 30 logical CPUs, 237,087,236 KiB (~226 GiB) RAM, nested KVM, Firecracker v1.17.0, Jailer, all-thread seccomp, cgroup v2, ext4 loop device backed by memory (tmpfs)`

### 2. Apple Silicon Compute Host (`mac-vz`)
- **Architecture:** Apple Silicon (`arm64`)
- **Runtime:** Lima `2.2.1` with Apple Virtualization (`vz`) backend + APFS filesystem (`clonefile(2)` support) + Seatbelt offline profile
- **Reference Test Host:** `Apple M3 Ultra, arm64, 32 logical CPUs, 512 GiB RAM, macOS 15.6.1, APFS, Lima 2.2.1 (Apple Virtualization)`

### 3. Software Toolchain
- Hybridbox release / measured commit: [`v0.3.0`](https://github.com/SingularityX-Evolution/hybridbox/releases/tag/v0.3.0) (M2 hardware suite measured `2026-12-27` on runtime source `60026068`, merged on `origin/main` at `9757f6b0`, PR #48)
- Go `1.27.2`, Python `3.12+`
- Pinned Ubuntu 24.04 LTS developer base image (`images/manifest.json` / `images/dev-toolchain.json`) with pre-installed verified `sbx-guest-helper`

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
# Verified on hbx v0.3.0 (M2 hardware archive: 9757f6b0 / runtime source 60026068)
# 1. Inspect local simulated harness schema (never publish simulated numbers)
python3 scripts/benchmarks/m2_benchmark.py --mode simulated --format markdown

# 2. Replay the archived dual-platform hardware evidence (both hosts exit 0):
root=docs/benchmarks/v0.2-hardware
out=$(mktemp -d)
for host in . mac-vz; do
  python3 scripts/benchmarks/m2_benchmark.py --mode hardware \
    --input-json "$root/$host/sanitized-evidence.json" --format both --output-dir "$out/$host"
done
```

### Pass Gates & Measured Summary (`2026-12-27`, `N = 3` sequential samples/path)
> **Overall Validator Status:** Replaying `scripts/benchmarks/m2_benchmark.py --mode hardware` on both `docs/benchmarks/v0.2-hardware/sanitized-evidence.json` (Linux KVM `amd64`) and `docs/benchmarks/v0.2-hardware/mac-vz/sanitized-evidence.json` (Apple Silicon `arm64`) exits **`0`** (`overall_passed: true`). Every required M2 gate passed on both platforms. Linux has **not** yet reached the `800 ms` tuning goal or the validator's `500 ms` stretch target (`runtime_target_passed: false`).

- **Gate A (CoW speedup):** CoW p50 latency must be `>= 50%` faster than Cold Full-Copy p50.
  - Linux (`linux-firecracker`, `amd64`): Cold Full-Copy p50 `9496.42 ms` (p95 `16820.02 ms`) -> CoW (`overlay-ro`) p50 `4572.95 ms` (p95 `6350.68 ms`), **`51.85%` reduction — PASS**. Both 4 GiB root images resided on an `ext4` loop device backed by memory (`tmpfs`) with `fs-verity` enabled and the initial SHA-256 check bound prior to sampling (first sealed root checks observed separately took `12068.749 ms` for copy and `12451.788 ms` for CoW; ordinary mutable images still require a full read, and storage throughput/caching can materially change the small margin above 50%).
  - macOS (`mac-vz`, `arm64`): Cold Full-Copy p50 `56298.95 ms` (p95 `59665.94 ms`) -> CoW (APFS `clonefile(2)` reflink) p50 `24148.39 ms` (p95 `27560.95 ms`), **`57.11%` reduction — PASS**. Used a previously sealed APFS template via native adapter registration (initial template build plus first CoW create observed separately took `84832.256 ms`).
- **Gate B (Warm Pool claim):** Warm Pool claim p95 must be `< 1500 ms` (stretch target `< 500 ms` on Linux Firecracker).
  - Linux (`linux-firecracker`, `amd64`): Warm Pool p50 `1167.35 ms`, p95 `1234.41 ms` — **PASS** (`< 1500 ms` required gate; **missed** the `800 ms` tuning goal and `500 ms` stretch target, `runtime_target_passed: false`, with the two pinned SSH handoff/verification calls alone taking `1092.515 ms` in the median claim). Excludes background prefill (`5169.675, 5136.412, 4890.633 ms` in run order).
  - macOS (`mac-vz`, `arm64`): Warm Pool p50 `456.89 ms`, p95 `582.84 ms` — **PASS** (`< 1500 ms` required gate; native Lima blank finalization with no registration workaround). Excludes background prefill (`22772.277, 24508.460, 25777.136 ms` in run order).
- **Sample Size & Boundary Caveat:** With `N = 3` sequential runs per path via local runtime adapters on shared hosts (no cache flush; excluding control-plane API, scheduler, enrollment, relay, and client round-trip), p95 is descriptive only and cannot estimate production tail latency.

---

## Track 2: Type A Snapshot Incremental Deduplication (FastCDC 5% Mutation)

### What Is Measured
1. Populate `/workspace` with a deterministic multi-file codebase/dataset.
2. Create a baseline Type A encrypted snapshot (`filetree-cdc-v1`: canonical POSIX file tree -> FastCDC rolling-hash chunks -> `zstd` -> `AES-256-GCM` with random per-snapshot DEK wrapped by KEK).
3. Mutate strictly within the **4.5%–5.5%** mutation band (`mutation_numerator / mutation_denominator` verified by `m2_benchmark.py`).
4. Create an incremental snapshot and measure newly uploaded ciphertext bytes versus logical workspace bytes.

### Reproduction Commands

```sh
# Verified on hbx v0.3.0 (M2 hardware archive: 9757f6b0 / runtime source 60026068)
hbx snapshot create "$SANDBOX_ID" --name bench-base --wait --json
# ... apply deterministic 5% mutation inside /workspace ...
hbx snapshot create "$SANDBOX_ID" --name bench-incr-5pct --wait --json
```

### Pass Gate & Measured Result
- **Gate:** New uploaded byte ratio `< 15%` of logical workspace size under a verified 5% mutation (`4.5%–5.5%` band).
- **Measured (`PASS`, 6/6 runs):** New uploaded byte ratio = `5.00%` (`1,048,715 B` new encrypted chunk bytes / `20,971,520 B` logical workspace in Run 1 on both Linux and Mac, `1,048,769 B` in Mac -> Linux Run 2; validator byte savings = `95.00%`; Run 1 chunk reuse = `22/23` [`95.65%`] on Linux and `23/24` [`95.83%`] on Mac, ranging `91.30%`–`96.00%` across all 6 runs; 20 x 1 MiB random files with 1 file flipped — file-aligned workload favors reuse).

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
# Verified on hbx v0.3.0 (M2 hardware archive: 9757f6b0 / runtime source 60026068)
python3 scripts/acceptance/m2_cross_platform_snapshot.py --help
# Run end-to-end cross-platform restore:
hbx create mac-restored --egress offline --node "$MAC_NODE_ID" \
  --runtime mac-vz --environment /path/to/env-mac.json \
  --from-snapshot "$LINUX_SNAPSHOT_ID" --wait
```

- **Measured Status:** `6/6 PASS` (3x `amd64 -> arm64`: `9ae161b4994d9057...`, `7128a32c1211f906...`, `e9bf2f37f292c1b8...`; 3x `arm64 -> amd64`: `88e4bb06ed928f0b...`, `5ab9a027930e6ed4...`, `36900e773906b0a9...`; `secrets_excluded=true` on all 6 runs)

---

## Track 4: Creator-Side Egress `<1s` Fail-Closed Verification (Linux Firecracker & Mac Nodes)

### Scope Boundary
In Hybridbox [`v0.3.0`](https://github.com/SingularityX-Evolution/hybridbox/releases/tag/v0.3.0), sandbox creation and restore require an explicit egress mode (`--egress creator | clash | relay | offline`), and creator-side public web egress (`egress_mode: "creator"`, `proxy_public_web: true`) is supported on **both Linux Firecracker (`linux-firecracker`) and Apple Silicon Mac (`mac-vz`) nodes** via `hbx daemon`. Firecracker supports tunnel-only public TCP 80/443 access; Linux host NAT routing remains disabled and unsafe host-NAT combinations are rejected with `400 unsafe_egress`. Transparent interception and UDP are out of scope.

### What Is Measured
1. Start `hbx daemon --node creator-laptop --derp-map <url> --upstream-file ~/.hybridbox/upstream.txt` (mode `0600`) on a creator workstation.
2. Create a Linux Firecracker or Mac-node sandbox with explicit creator egress (`hbx create web --node "$COMPUTE" --egress creator --egress-node creator-laptop`, or `--egress clash` / `--egress relay` for a managed relay) and establish an active outbound HTTPS stream through `127.0.0.1:3128` (HTTP CONNECT or SOCKS5).
3. Terminate `hbx daemon` abruptly (`SIGKILL`) or drop its control-plane network link.
4. Measure wall-clock time until the active stream inside the guest fails closed and subsequent requests fail without falling back to the compute node's internet connection.

### Expected Bound & Verification Status
- **Control-Plane Constants (`internal/egress/daemon.go:68-71`):** `HeartbeatInterval = 200ms`, `NodeTimeout = 650ms`, grant check timeout `400ms`, monotonic `TargetLeaseEpoch`.
- **Verification Status:** Enforced by lease constants and verified by automated unit/integration tests (`go test ./internal/egress ./internal/control`) with zero fallback to compute node egress; live multi-host wall-clock cut-off was not separately timed in the 2026-12-27 M2 hardware archive and remains pending a dedicated multi-host capture.

---

## Submitting Third-Party Sandbox Benchmarks

To add benchmark results for E2B, Daytona, Modal, Fly Sprites, Microsandbox, or Docker Sandboxes:
1. Measure **end-to-end readiness** (API call to first `exec` exit `0` inside the sandbox), not hypervisor boot alone.
2. Report sample count (`N >= 10`), `min`, `mean`, `p50`, `p95`, and `max` in milliseconds.
3. Include exact CLI/SDK version, region or bare-metal hardware spec, and full reproduction script under `benchmarks/<project>/`.

For the narrative architectural comparison between E2B and Hybridbox, see [hybridbox.singularity-x.ai/en/docs/compare/e2b/](https://hybridbox.singularity-x.ai/en/docs/compare/e2b/).
