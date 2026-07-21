# Till Quandel

Working student in Data Excellence at GASAG, finishing a B.A. in Information
Science at Humboldt-Universität zu Berlin. Most of what's here are tools I
built because I use them myself — for taking verifiable notes and keeping my
own data in open formats.

## Projects

- **[atomic-notes](https://github.com/TillQuandel/atomic-notes)** — turns PDFs
  into atomic Markdown notes for Obsidian. Two pipelines by design: LLM synthesis
  and a local extractive baseline; every claim is footnoted to a source page and
  checked against the original text before anything is written. Python, 6,000+
  tests, CI on Linux/macOS/Windows.
- **[HealthSync](https://github.com/TillQuandel/HealthSync)** — Android app that
  pulls health data from Health Connect and the Withings API into one CSV per
  year, stored locally or on OneDrive. No vendor lock-in. Kotlin, Jetpack Compose.
- **[obsidian-qollab](https://github.com/TillQuandel/obsidian-qollab)** —
  experimental Obsidian plugin that merges concurrent edits via Yjs CRDTs
  instead of leaving sync-conflict copies. TypeScript.
- **[qonspekt](https://github.com/TillQuandel/qonspekt)** — archived experiment:
  paste an article, get atomic notes back, entirely in the browser with your own
  API key. The [demo](https://tillquandel.github.io/qonspekt/) still runs; the
  ideas moved into atomic-notes.
