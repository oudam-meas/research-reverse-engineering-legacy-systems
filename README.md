# Reverse Engineering Legacy Systems

> **AI-assisted research.** These notes were researched and drafted with the help of AI tools. They may contain mistakes, including in the summaries of books and other sources. Please check the original sources before you rely on them.

An evergreen, evidence-led engineering handbook for understanding complex legacy systems, mapping true architectural boundaries, and informing incremental modernisation strategy—without falling into big-bang rewrites or analysis paralysis.

All patterns, topologies, and examples in this repository are strictly anonymised and generalised.

## Reading Order & Roadmap

| File / Chapter | Status | Focus |
| :---- | :---- | :---- |
| [**01-foundations.md**](./01-foundations.md) | Ready | Core mental models, 3-layer graph store, 5 pillars \+ stop conditions, hypothesis loop, key tensions, and credible-source principles. |
| [**02-literature-synthesis.md**](./02-literature-synthesis.md) | Ready | How leading legacy modernisation books define "data," what each misses, and how to combine them into a unified discovery stack. |
| `03-static-and-history-graph.md` | Planned | Practical SQLite schema, capturing DB/batch coupling, Git churn weighting, and provenance tagging. |
| `04-non-invasive-observability.md` | Planned | Capturing baseline production physics (volume, latency, hot paths) safely on legacy estates. |
| `05-hypotheses-and-seam-verdicts.md` | Planned | Reusable hypothesis cards, seam classifications, lightweight ADRs, and 90-day business cases. |
| `06-safe-extraction-and-verification.md` | Planned | Characterization tests, same-in/same-out facades, and shadow-traffic parity validation. |

## Guiding Rule

> Reverse engineering is not code archaeology for its own sake. Every artifact collected must sharpen a boundary decision—what to **eliminate**, **encapsulate**, **decompose**, or **leave alone**.
