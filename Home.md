RelicDig runs your Playwright suite one test at a time and records, for every test, the frontend and backend code it ran.

These pages are RelicDig's documentation, published from [`docs/`](https://github.com/testrelic-ai/relicdig/tree/main/docs) in the repository on every merge to `main`. Start with the [README](https://github.com/testrelic-ai/relicdig#readme) or the [website](https://testrelic-ai.github.io/relicdig/) for an overview.

## Guides

- [Install](Install): The one-line installers, release archives, uninstalling, building from source and what your project needs.
- [Configuration](Configuration): relicdig.yaml in its short and full form, every field, AI-suggested tests and validation.
- [Commands](Commands): Every command and its options, the exit codes, the run folder and the HTML report.
- [Architecture](Architecture): How a run works: crates, diagrams, data contracts and the security model.
- [Build status](Build-status): What works today, milestone by milestone.

## Design decisions

Choices the build spec left open, with their context and consequences.

- [0001 — YAML parsing with serde-saphyr](Decision-0001-yaml-crate)
- [0002 — rustls with the ring crypto provider](Decision-0002-tls-crypto-provider)
- [0003 — Line ownership, module-level code and branch blocks](Decision-0003-line-and-block-rules)
- [0004 — One self-contained executable](Decision-0004-distribution)
- [0005 — The shop-node example and its golden file were rebuilt](Decision-0005-shop-node-example)
- [0006 — Detecting a backend that dies while the inspector is attached](Decision-0006-crash-detection)
- [0007 — AI-suggested tests: the CLI asks, the report shows](Decision-0007-ai-suggested-tests)
- [0008 — TypeScript backends through inline source maps](Decision-0008-typescript-backends)
- [0009 — Renamed from RelicStratum to RelicDig](Decision-0009-rename-to-relicdig)
- [0010 — C# and .NET: probes compiled into the app, and `dotnet test`](Decision-0010-csharp-dotnet)
