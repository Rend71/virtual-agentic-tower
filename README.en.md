<p align="center"><img src="assets/logo.png" alt="Logo Virtual Agentic Tower" width="180"></p>

# Virtual Agentic Tower — Menara Research Archive

**[Bahasa Indonesia](README.md)** · **English**

This is not a virtual office and not an agent visualizer. Virtual Agentic Tower is a verified R&D archive: every week, the agents in this tower research the most popular, top-ranked, most used, newest, and most trending Skills, MCP servers, free APIs, and other AI topics — then test the claims, issue dated verdicts, and archive the results so nothing has to be re-checked from zero.

The problem it solves is simple: AI tool claims change every week, and there is no quick way to tell marketing from what actually holds up. Here, every finding is recorded with its source claim, the verified facts, and an adoption decision.

## Three differences

- **Dated verdicts, not link lists.** Every finding is examined from its original source (metadata, README, releases, file structure, small safe tests where possible), and numbers are always dated and sourced. Marketing pages are not evidence.
- **Four adoption paths.** Each finding is assessed: use without integration, integrate as-is, integrate with modification, or rewrite — with cost, risk, and the trigger that would make a not-yet-useful finding relevant.
- **Continuable by any AI.** Plain Markdown and JSON, with [AGENTS.md](AGENTS.md) as the agent entry point. An AI agent from any vendor, an open-weight model, or a human can read and continue this research without single-vendor tooling.

## Featured findings

| Finding | Short verdict | Status |
|---|---|---|
| [OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) — multi-agent interactive classroom | Borrow the idea; mass adoption waits for Indonesian locale and measured cost | arsip-potensial |
| [Soundbox/Mirli](https://github.com/HamSanders/soundbox) — local audio studio | As-is, conditional on GPU/batch use; limited trial after audit | arsip-potensial |

Both are examined in the [inaugural session](sesi/2026-12-10-benih-perdana/laporan.md) (Indonesian), which also explains how the tower works. Full list in [INDEKS.md](INDEKS.md).

## Cadence

R&D sessions run periodically. One session covers one theme or one cross-category sweep; its report and structured data land in `sesi/`, and the index is updated in the same piece of work.

## Where to start

- **Humans reading:** [INDEKS.md](INDEKS.md) — every finding, its status, and its relevance trigger.
- **AI agents continuing:** [AGENTS.md](AGENTS.md) — entry instructions, the `temuan.json` schema, and the rules binding whoever continues.
- **Understanding the method:** [metodologi.md](metodologi.md) — the five tasks per session and the safety standard (Indonesian).
- **Decision patterns:** [pola/poin-kontribusi.md](pola/poin-kontribusi.md) — adoption verdicts, contrast testing, artifact-first, and their limits, with supporting/compare/read footnotes (Indonesian).
- **Terms used:** [GLOSSARY.md](GLOSSARY.md) — the standard term list, which terms stay in their original form and which are translated (Indonesian).

This archive is safe to publish: no keys, tokens, personal data, or internal data, and the owner's identity is not written anywhere in it.

## Assessment statistics

<p align="center"><img src="assets/radar-temuan.png" alt="Grafik radar penilaian temuan" width="640"></p>

Radar chart of the Menara panel assessment of the inaugural findings (1–5 scale): usefulness, maturity, ease of adoption, uniqueness, safety, and potential. These are dated panel judgements, not absolute measures — the reasoning is in the session report.

## License

Archive content is licensed under [CC BY 4.0](LICENSE.md) — quote and reuse it with attribution. Schemas, templates, and code are MIT licensed. Details in [LICENSE.md](LICENSE.md).

Primary language: Indonesian. This page is the English doorway; session reports are written in Indonesian, with structured data in `temuan.json` that any model can parse.
