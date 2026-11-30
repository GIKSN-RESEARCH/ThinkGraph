# ThinkGraph

A durable agent framework in Rust, with Go to follow. Built in public as part of [Open Build AI](https://www.giksn.com) by GIKSN Research.

> **Status: research phase.** There is no working framework yet. This repository holds the research, the designs and the plan. Code lands as each design is accepted through an RFP.

ThinkGraph is for agents that run for minutes or hours, call tools, wait for a person to approve something and survive a crash without losing their place. The agent's work runs as a graph: every step is a node, every node is checkpointed, and a run can stop and pick up again exactly where it left off, even on another machine.

## What it will be

- **Core types:** messages, models, tools and structured output, with tool schemas generated from Rust types.
- **A durable graph runtime:** supersteps, typed state with per-field reducers, a checkpoint after every step, and interrupts that pause a run until a person answers.
- **A ready-made agent** with middleware hooks around every model call and every tool call.
- **Streaming:** state values, updates, model messages, custom events, checkpoints, tasks and debug.
- **An agent server:** assistants, threads, runs and streams over HTTP, published as an OpenAPI spec.
- **Tracing:** OpenTelemetry spans for every model call, tool call and graph step.
- **A Go implementation** built from the same spec and checked by the same conformance suite.

## A sketch of the planned API

This is a design sketch from [RFP 0001](rfps/0001-framework-architecture.md), not working code. It will change as the RFPs are reviewed.

```rust
/// Search the web and return the top results.
#[tool]
async fn search(query: String, limit: Option<u8>) -> Result<Vec<Hit>> {
    // ...
}

#[derive(State, Clone, Serialize, Deserialize)]
struct Research {
    #[reducer(append)]
    messages: Vec<Message>,
    draft: Option<String>,
}
```

The `#[tool]` macro will generate the tool's name, description and JSON schema from the function itself, and parse the model's arguments into real Rust types. `#[derive(State)]` will define how concurrent updates merge and which data is saved at every checkpoint.

## Layout

| Path | Contents |
| --- | --- |
| `research/` | Research notes and experiments |
| `rfps/` | Design proposals and decisions |
| `crates/` | The framework, one crate per concern. Empty until designs are accepted |
| `spec/` | The planned language-neutral spec and conformance fixtures |
| `go/` | The planned Go implementation |
| `docs/ROADMAP.md` | The planned order of work |

## Contributing

None of the work in this repository needs a GPU. Most of it right now is research and design, which is the best time to shape how ThinkGraph works.

1. Read the pinned **Start here** issue and [`CONTRIBUTING.md`](CONTRIBUTING.md).
2. Pick an issue labelled `good first issue` or `help wanted` and claim it before you start.
3. Open a pull request that links the issue, and sign off your commits.

Questions and design discussion go in [Discussions](https://github.com/GIKSN-RESEARCH/thinkgraph/discussions).

## Licence

Dual licensed under MIT or Apache-2.0, at your option.
