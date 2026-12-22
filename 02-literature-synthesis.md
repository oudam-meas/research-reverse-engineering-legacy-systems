# Chapter 2: Data-Driven Legacy Modernisation — Literature Synthesis

> **AI-assisted research.** This chapter was drafted with the help of AI tools and may contain mistakes. See the [note on the home page](./README.md).

Most influential legacy modernisation books argue for evidence-based decisions over aesthetic rewrites, yet they define **"data"** very differently. No single text covers the full discovery stack from static code graphs to runtime telemetry and organisational constraints—each specialises in a distinct layer with specific blind spots.

---

## 1\. Comparative Matrix

| Book & Author | Primary Data Collected | How It Informs Strategy | Blind Spots / What It Leaves Out |
| :---- | :---- | :---- | :---- |
| ***Kill It with Fire*** Marianne Bellotti | Measurable problem baselines (SLOs, latency, cost) \+ organisational diagnostics (past failures, ownership gaps, incentives) | Stops modernisation for aesthetics. Uses time-boxed experiments and smallest testable units to prove value early and sustain executive will. | Light on hands-on reverse-engineering mechanics or telemetry instrumentation. |
| ***Software Design X-Rays*** Adam Tornhill | VCS / Git history (change frequency, temporal coupling, author concentration) overlaid on static code complexity | Proves static analysis alone misleads by weighting code with real churn—surfacing hotspots, hidden cross-module coupling, and knowledge silos (bus factor). | Captures developer and change behaviour rather than runtime production traffic or latency. |
| ***Refactoring at Scale*** Maude Lemaire | Runtime operational telemetry (latency, throughput, error rates) \+ live parity diffs (shadow/dark traffic comparing old vs. new) | Validates whether a decoupled back-end seam produces true same-in/same-out behaviour under real load before cutover. | Assumes the target architectural boundary is already roughly understood. |
| ***Architecture Modernization*** (Nick Tune) & ***Domain-Driven Transformation*** (Carola Lilienthal) | Socio-technical and domain data (Listening Tours, EventStorming, Wardley Maps, Modularity Maturity Index) | Draws target boundaries—identifying cohesive business capabilities ready for 3-to-6-month thin-slice extraction. | Relies heavily on workshops and qualitative mapping; light on low-level code and infrastructure telemetry. |
| ***Modernizing Legacy Systems*** Seacord, Plakosh & Lewis (SEI) | Static \+ dynamic program slicing, artifact extraction, and architecture reconstruction (the Horseshoe Model) | Formalises moving from raw legacy source code up to reconstructed architecture views and down into target designs backed by a risk/cost business case. | Published in 2003; carries a heavier enterprise-waterfall cadence compared to modern iterative and AI-assisted discovery. |
| ***Working Effectively with Legacy Code*** Michael Feathers | Code seams \+ behavioral characterization tests ("embedded sensors") | Pinpoints exact places where behaviour can be intercepted and safely verified before refactoring or extracting. | Focused primarily at the code and module level rather than enterprise topology or product strategy. |

---

## 2\. Key Takeaways from *Kill It with Fire* (Marianne Bellotti)

Bellotti focuses less on *how to parse legacy code* and more on **why technically sound modernisation plans die inside organisations**. Three concepts translate directly into early-phase discovery:

* **"The Bliss of Measurable Problems":** Modernisation stalls when teams pitch vague technical purity ("clean up legacy") instead of concrete operational metrics (SLOs, latency, outage frequency, maintenance cost) that both engineering and leadership care about.  
* **Finding What *Not* to Fix ("Coming in Midstream"):** Use empirical evidence to separate active operational bleeds from ugly-but-stable legacy code—explicitly justifying leaving low-impact subsystems untouched.  
* **Resolving Disagreement with Time-Boxed Experiments:** When architectural opinions collide, explicitly scope the disagreement, surface competing optimisation goals, and run a short, falsifiable experiment rather than debating in slide decks.

---

## 3\. Combining Them Into a Unified Discovery Stack

Rather than choosing one methodology, stack the highest-leverage data layers from each source:

1. **Static & Data-Seam Layer (Seacord / Feathers):** Map inter-tier calls, DB/batch coupling, and candidate seams where behaviour can be intercepted.  
2. **Change & Ownership Layer (Tornhill — *Software Design X-Rays*):** Mine Git history early—even before production observability is instrumented—to weight the static graph with churn hotspots, temporal coupling, and bus-factor silos.  
3. **Runtime Baseline & Parity Layer (Lemaire — *Refactoring at Scale*):** Capture production call volumes, hot paths, latency distributions, and shadow-traffic diffs to ground API boundaries in real load.  
4. **Domain & Organisational Layer (Tune & Lilienthal):** Map coarse business capabilities and team ownership boundaries to select viable thin slices.  
5. **Measurable-Problem & Experiment Framing (Bellotti — *Kill It with Fire*):** Convert graph, churn, and runtime signals into falsifiable hypotheses, stop conditions, and 90-day proof-of-value milestones.

---

[Back to the contents](./README.md)
