# Contributing to the 2027 AI Agent Sandbox Matrix

We welcome pull requests from maintainers and users of **every** AI agent sandbox project — including E2B, Daytona, Modal, Fly Sprites, Microsandbox, Docker Sandboxes, Hybridbox, and new runtimes we haven't covered yet.

Our goal is a **fact-checked, developer-trustworthy reference** that helps engineering teams choose the right isolation layer for their actual constraints.

## Ground Rules

1. **Verifiable facts only.** Every change to a capability row must link to a public documentation page, release tag, changelog entry, or source file.
2. **Shipped vs. Roadmap separation.** Never list an unshipped feature as available. If a feature is in progress or on a roadmap, label it explicitly as `(Roadmap)` or `(Preview / Beta)`.
3. **No hype adjectives.** Avoid promotional language (`fastest`, `revolutionary`, `killer`, `next-gen`). Describe concrete mechanisms instead (e.g., `Firecracker v1.17.0 + Jailer`, `APFS clonefile(2)`, `live memory snapshot via UFFD`).
4. **No simulated benchmarks in hardware tables.** Benchmark submissions must include real hardware/cloud measurements with `N >= 10` samples, exact software versions, host or region specs, and a runnable reproduction script.
5. **Respect trust boundaries.** Every entry must be candid about what the isolation layer protects against and what it does not (for example, host-operator visibility into guest memory).

## How to Propose a Correction

1. Fork this repository and create a branch (`fix/<project>-capabilities` or `bench/<project>-<date>`).
2. Edit [README.md](README.md) (and [METHODOLOGY.md](METHODOLOGY.md) if adding a new test track).
3. In your PR description, include:
   - The exact rows changed.
   - Public links verifying the updated behavior (docs URL, commit SHA, or release tag).
   - If submitting performance numbers: raw sample JSON, host/region spec, and reproduction command.

## Review Commitments

- **Maintainer corrections take priority:** If a project maintainer opens a PR correcting inaccurate or outdated rows about their own project with public links, we aim to review and merge promptly without bikeshedding.
- **No silent removals of competitor strengths:** Edits that delete or water down documented strengths of any competing platform will be rejected unless the upstream project itself deprecated the capability.
- **Disputed claims:** If two sources disagree, we cite the upstream documentation and the exact release version tested rather than editorializing.

Thank you for helping keep the AI agent sandbox ecosystem honest and reproducible.
