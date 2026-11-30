# Contributing to ThinkGraph

The [shared contribution policy](https://github.com/GIKSN-RESEARCH/.github/blob/main/CONTRIBUTING.md) applies. The [shared maintainer guide](https://github.com/GIKSN-RESEARCH/.github/blob/main/MAINTAINERS.md) defines review duties and escalation.

ThinkGraph is in the research phase. The crates are scaffolds. A working graph runtime, checkpoint store and agent server remain planned.

| Path | Purpose |
| --- | --- |
| `research/` | Notes, reproducible experiments and hardware guidance |
| `rfps/` | Designs and recorded decisions |
| `crates/` | Rust workspace scaffolds |
| `docs/ROADMAP.md` | Planned work |

Use stable Rust for development. The minimum supported version is Rust 1.85.0.

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps
cargo +1.85.0 test --workspace --locked
cargo deny check
```

Unsafe code is forbidden in every crate. New dependencies need a reason in the pull request. Research notes and experiments use the committed templates. A maintainer handles assignments and RFP decisions until command automation ships.

Governance callers pin a central commit. A bot updates PR guidance and syncs label definitions. Manual label runs preview by default. During solo maintenance, PRs enter the squash queue after the required checks pass and review threads are resolved.
