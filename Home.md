# OmniHarness

An agent harness for [OmniRoute](https://github.com/diegosouzapw/OmniRoute). It analyzes a task, picks a strategy, runs agents against whatever model the gateway routes to, verifies the result, and repairs what didn't work. There's a scriptable Go CLI and a TypeScript terminal UI, published together on one version line.

This wiki is a reference. For the day-to-day stuff — how to build it, what the gate is, how to open a PR — see [CONTRIBUTING.md](https://github.com/shipking-ai/omniharness/blob/main/CONTRIBUTING.md) in the repo; it doesn't need duplicating here.

## Pages

- **[Architecture](Architecture)** — the two trees, the packages, why `internal/gateway` is the only place that talks to OmniRoute.
- **[Security Model](Security-Model)** — what's guaranteed, what's deliberately left open, and why.
- **[Plugin Format](Plugin-Format)** — how a Claude Code plugin directory loads here unchanged, and how it differs from an `OMNIHARNESS.md` skill.
- **[FAQ](FAQ)** — the questions that came up enough to write down.

## Elsewhere

- [README](https://github.com/shipking-ai/omniharness#readme) — install, quickstart
- [CONTRIBUTING](https://github.com/shipking-ai/omniharness/blob/main/CONTRIBUTING.md) — the build, the gate, how to open a PR
- [SECURITY](https://github.com/shipking-ai/omniharness/blob/main/SECURITY.md) — the same content as the Security Model page, kept in the repo because that's where GitHub's own reporting flow expects to find it
- [Discussions](https://github.com/shipking-ai/omniharness/discussions) — questions, ideas, what would help
- [Issues](https://github.com/shipking-ai/omniharness/issues) — bugs
