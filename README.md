# Crom

Crom is a Rust agent runtime in which the limits on what an agent may do are
enforced by software, not by prompts.

An AI agent usually runs with the full privileges of whoever started it:
their shell, files, network, and credentials. The model's good behaviour is
the only thing between a misleading instruction and a real effect. Crom
separates the model's reasoning from deterministic authorization, isolated
execution, and auditing, so an agent can only do what it has been granted,
and every attempted action leaves a record.

## What you get

- **An agent runtime.** The `crom` CLI and terminal UI for coding tasks
  (sessions, checkpoints and rewind, plan/act, subagents, skills, MCP), and
  `crom-sdk` for embedding the same runtime in a Rust program. Works with
  Anthropic, OpenAI, Gemini, and OpenAI-compatible endpoints such as
  DeepSeek or a local Ollama server.
- **Enforced permissions.** Every tool call passes a default-deny policy
  gate. Settings in a cloned repository are untrusted until you trust the
  workspace. On Linux, agent shell commands can run in a sandbox with no
  network, no access to your API keys, and writes confined to the workspace.
- **An audit trail.** Every gated tool call produces a structured record of
  what was attempted, which layer decided, and the outcome, with secrets
  redacted.
- **Crom Guard.** A service that gives agents task-scoped authority over
  business systems, for any MCP client. Your application issues a grant
  (which actions, which customers, what limits, until when); Guard authorizes
  each call with Cedar policies, holds the downstream credential itself, and
  writes a hash-chained audit log.
- **Measurement.** An evaluation harness for coding tasks, and an
  adversarial security suite that scores attacks on the effects they
  produce, not on whether the model refused.

## Quickstart

Requires Rust 1.89 or newer. Crom is not on crates.io yet, so install from
source:

```sh
git clone https://github.com/mfaulk/crom-rs.git
cd crom-rs
cargo install --path crates/crom-cli    # puts `crom` on your PATH
```

**Try it offline.** The `fake` provider needs no API key. It echoes your
prompt instead of reasoning, but exercises the real CLI, tool, and session
path:

```sh
crom run --provider fake "List the files here" --allowed-tools Read,Glob
```

**Run a real model.** Set a provider key (this spends provider credit) and
run a task in any repository. The agent may use only the tools you allow:

```sh
export ANTHROPIC_API_KEY=sk-ant-...     # or OPENAI_API_KEY / GEMINI_API_KEY / DEEPSEEK_API_KEY
crom run "Find the bug in src/lib.rs and fix it" \
    --allowed-tools Read,Glob,Grep,Edit --max-turns 8
```

Add `--provider openai`, `gemini`, or `deepseek` to use another provider.
`crom chat` starts an interactive session, and `crom --help` lists every
subcommand.

**Next steps**

- Before allowing shell commands, read the [sandbox guide](docs/security/sandbox.md).
- Embed the runtime in Rust: [SDK quickstart](docs/sdk/quickstart.md).
- Give an agent scoped authority over an API: [Crom Guard tutorial](docs/guard/tutorial.md)
  (Linux, offline, no API key).

## Documentation

- [CLI guide](docs/cli.md): install, authentication, MCP servers, workspace
  trust, development
- [SDK overview](docs/sdk/overview.md) and [quickstart](docs/sdk/quickstart.md)
- [Providers and profiles](docs/providers.md)
- Security: [threat model](docs/security/threat-model.md),
  [sandbox](docs/security/sandbox.md), [audit events](docs/security/audit.md),
  [adversarial suite](docs/security/adversarial-suite.md)
- Crom Guard: [tutorial](docs/guard/tutorial.md), [core types](docs/guard/README.md),
  [pipeline](docs/guard/pipeline.md), [server and admin API](docs/guard/server.md),
  [deployment](docs/guard/deployment.md), [M18 report](docs/benchmarks/M18-guard.md)
- [Evaluation harness](docs/eval.md)
- [Examples](examples/README.md)
- [Milestones](docs/milestones/) (roadmap)

## Contributing

Issues and pull requests are welcome. See the
[development notes](docs/cli.md#developing) for lint, format, and sandbox
test commands. Commits follow
[Conventional Commits](https://www.conventionalcommits.org/).

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT), at your option.

Unless you explicitly state otherwise, any contribution intentionally
submitted for inclusion in this project, as defined in the Apache-2.0
license, shall be dual licensed as above, without any additional terms or
conditions.
