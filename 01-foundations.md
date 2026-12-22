# Chapter 1: Foundations of Legacy Reverse Engineering

> **AI-assisted research.** This chapter was drafted with the help of AI tools and may contain mistakes. See the [note on the home page](./README.md).

Reverse engineering a legacy system is not code archaeology for its own sake—it is **evidence-led boundary discovery**. The goal is never to understand 100% of a 20-year-old codebase; it is to gather just enough verified ground truth about structure, runtime behaviour, and organisational constraints to safely decide what to **eliminate, encapsulate, decompose, or leave alone**.

---

## 1\. Strategic Positioning

Multi-year, all-or-nothing parallel rewrites of mission-critical legacy estates routinely stall at funding gates or collapse under hidden coupling. Replacing blind, exhaustive discovery with surgical, hypothesis-driven reverse engineering changes the posture from big-bang planning to incremental value delivery:

* **Prove iterative value early (90-day horizon):** Prioritise back-end decoupling, operational resilience, and security remediations before disrupting front-end user workflows and triggering large-scale retraining.  
* **Align with adjacent programs without merging scopes:** Treat concurrent enterprise initiatives (e.g., core ledger or ERP overhauls) as external interface contracts rather than absorbing their mandate.  
* **Blend frameworks pragmatically:** Use **TOGAF ADM** for whole-system baseline diagnostics, domain capability landscapes (such as **BIAN** in financial services) to shape future APIs, and the **Strangler Fig** pattern for seam-by-seam replacement.  
* **Eliminate single-point-of-failure literacy:** Continuously capture discovered facts, seams, and decisions in a queryable store so architectural understanding outlives individual subject-matter experts.

---

## 2\. Reference Topology (Anonymised Pattern)

To ground these concepts, consider a classic four-tier distributed legacy footprint common across retail, branch, logistics, and field-service estates:

* **Legacy Front End:** Monolithic desktop client built on an extinct UI framework that also controls local peripheral hardware (scanners, receipt printers, card/signature devices).  
* **Local Site Servers:** On-premise servers introduced under early-2000s high-WAN-latency assumptions to cache data and buffer offline transaction queues—now creating maintenance and operational overhead despite modernised networks.  
* **Flaky Middleware Tier:** Brittle integration layer mediating site-to-core traffic, frequently driving recurring incidents, lockouts, and protocol coupling.  
* **Central Core System:** Authoritative system of record undergoing its own independent modernisation program.

---

## 3\. Triangulated Ground Truth (The Three-Layer Model)

No single view of a legacy system tells the truth on its own. Static code shows what *could* execute; runtime telemetry shows what *actually* executes; history and people explain *why* it was built that way.

Structure your reverse-engineering store (e.g., a local SQLite database) into three thin layers rather than an unstructured document dump:

1. **Skeleton (Static Graph):** Nodes (screens, modules, services, stored procedures, database tables, hardware drivers, batch jobs) and directed edges (synchronous calls, async messages, DB reads/writes, protocol hops).  
2. **Weights (Empirical Behaviour):** Numeric attributes attached directly to existing nodes and edges—monthly call volume, p95 latency, error frequency, and Git commit churn/author concentration. Weights immediately expose the active 20% of the system and let you safely ignore dormant code.  
3. **Annotations (Qualitative Context & Provenance):** Short, tagged evidence cards linked to specific nodes (security findings, hardware bindings, SME clarifications, past migration blockers) referencing external notes by ID. Every annotation must carry an explicit **provenance tag**:  
   * `fact` — directly observed from code ASTs, schemas, or production logs.  
   * `claim` — human statement from interviews, wikis, or old architecture docs (assumed stale until verified).  
   * `inference` — AI-generated or analyst-derived hypothesis awaiting validation.

---

## 4\. The Five Information-Gathering Pillars

To prevent your reverse-engineering store from collapsing under bloated data, every artifact collected must map to one of five pillars and obey an explicit **stop condition**.

| Pillar | What You Ingest | Boundary Question Answered | Stop Condition (Anti-Collapse Guardrail) |
| :---- | :---- | :---- | :---- |
| **1\. Static Topology & Data Seams** | Call graphs, IPC/network protocols, DB schemas, stored procedures, triggers, shared tables, and batch file drops | Where do tiers actually couple—both in code and via hidden shared state? Which rules live in which tier? | Map **inter-tier boundaries, protocol hops, and data mutations**; ignore internal helper functions and dead screens. |
| **2\. Runtime Operational Telemetry** | Request volumes, latency distributions (p50/p95/p99), error rates, hot functions, and normal state transitions | Which paths carry real load? Which modules are critical vs. dormant? What are the normal physics of the system? | Baseline the **80/20 usage profile, latency, and error rates** first; skip payload-level APM and rare edge cases until load is understood. |
| **3\. Infra & Physical Hardware** | Site server roles, WAN latency baselines, middleware topology, peripheral device classes and driver bindings | Which physical constraints still force on-site servers or legacy desktop clients, and which assumptions are obsolete? | Inventory **device classes, driver protocols, and network dependencies**; ignore site-by-site quirks unless they dictate architecture. |
| **4\. Business Capabilities & Workflows** | Daily operational processes grouped into coarse domain buckets, regulatory touchpoints, and high-friction handoffs | Which capabilities can move independently to a modern API/UI, and which carry unacceptable human blast radius? | Stick to **15–30 coarse domain buckets**; defer keystroke-level SOP mapping until a specific slice is selected for migration. |
| **5\. Security, Risk & History** | Security assessments, recurring incident post-mortems, SME notes, and past failed-migration blockers | What must be fixed first for risk/compliance, and are historical migration blockers still true today? | Store **tagged decisions, root causes, and risks** linked to graph nodes; never dump raw transcripts or audit PDFs untagged. |

---

## 5\. The Hypothesis-Driven Discovery Loop

Reading legacy code linearly is a trap. Run time-boxed, falsifiable loops where every deep dive exists to validate or kill a specific architectural bet:

```
1. BASELINE & WEIGHT  ──►  Overlay telemetry & Git churn onto the static graph
         │
         ▼
2. HYPOTHESIS CARD    ──►  State Claim, Core Assumptions, and explicit Kill Criteria
         │
         ▼
3. TARGETED DEEP DIVE ──►  Time-box investigation strictly to the hypothesis subgraph
         │
         ▼
4. CLASSIFY THE SEAM  ──►  Eliminate | Encapsulate | Decompose | Contain & Defer
         │
         ▼
5. LOCK & THIN SLICE  ──►  Record lightweight ADR, define next surgical proof-of-value
```

### Seam Classification Verdicts

* **Eliminate:** Built for an obsolete historical constraint (e.g., slow 2000s WAN) with no unique load-bearing business logic.  
* **Encapsulate (Strangler Seam):** High internal coupling underneath, clean transactional contract above—wrap behind a modern same-in/same-out API facade.  
* **Decompose:** Tangled responsibilities spanning multiple business domains—split along domain boundaries before extracting.  
* **Contain & Defer:** High frontline-change or physical-hardware blast radius—stabilise behind an anti-corruption layer until strategy matures.

### Starter Hypothesis Template

```
[CLAIM]
Local site servers hold minimal unique business logic and exist primarily for historical
latency caching and offline queuing; given upgraded WAN reliability, they can be retired.

[WHAT TO TEST]
1. Static + Data Seams: Audit all write/validation paths and local DB tables on the site server.
2. Runtime Reality: Check WAN drop frequency, round-trip latency, and offline-queue triggers
   over the last 12 months.

[KILL CRITERIA]
Discovery of undocumented local-only business rules, regulatory offline-operation mandates,
or peripheral bindings that cannot tolerate WAN round-trip latency.
```

---

## 6\. Core Nuances & Tensions

Real-world reverse engineering requires balancing ten persistent tensions:

1. **Static Structure vs. Runtime Reality:** Static graphs give boundary completeness but treat dead code and hot paths equally. Runtime telemetry exposes real production load and bottlenecks, but misses rare seasonal or end-of-financial-year regulatory paths. You need both.  
2. **Behavioural Understanding vs. Failure Hunting:** Jumping straight into dramatic outage edge cases (split-brain collisions, mid-flight network drops) distorts strategy. **Observability is for understanding normal system physics first, and diagnosing failures second.**  
3. **Evidence Provenance (Fact vs. Claim vs. Inference):** Code and logs are observed facts; SME memories and wikis silently rot; AI outputs can be plausible fiction. Without provenance tagging, low-trust claims poison high-trust structural models.  
4. **Hidden State & Implicit Coupling ("The Database as an Undocumented API"):** Call graphs and request logs routinely miss shared database tables, stored procedures, triggers, file drops, and overnight batch jobs. Treat data-layer coupling as a first-class architectural seam.  
5. **Chesterton's Fence (Load-Bearing Weirdness):** Challenge obsolete historical assumptions, but never tear down an ugly workaround until you understand *why* it was built. Odd retries, caches, or validations often encode forgotten regulatory rules or hardware quirks.  
6. **Organisational Seams Over Technical Seams (Conway's Law):** The hardest boundaries to cut are usually ownership boundaries, not code boundaries. A technically clean seam spanning two teams with conflicting budgets or release cycles stalls faster than a slightly messier seam inside one team's control.  
7. **Completeness vs. Cognitive Collapse:** Without explicit stop conditions, a reverse-engineering database recreates the exact complexity of the legacy system it was built to escape.  
8. **Technical Aesthetics vs. Organisational Survival:** Ugly-but-stable code is rarely the right first target. Modernisation survives when anchored to measurable operational pain (security gaps, incident lockouts, hardware risk) rather than architectural cleanliness.  
9. **Tooling Polish vs. Architectural Decisions:** It is easy to spend more energy perfecting parsers, graphs, and publishing pipelines than producing the next architectural verdict. Tooling exists solely to kill bad hypotheses faster.  
10. **AI Acceleration vs. Grounded Verification:** LLMs dramatically accelerate legacy summarisation, but only produce real value when anchored to deterministic graphs, source lineage, and runnable tests or runtime data.

---

## 7\. What "Good" Looks Like (Credible-Source Principles)

Foundational software engineering literature and modern field reports converge on a disciplined standard:

* **Reconstruct Only Enough Architecture to Transform (SEI Horseshoe Model & Industrial Research):** Move *up* from legacy code to reconstructed architectural views, transform at the architecture level, and step *down* into target implementation—staying tightly tied to business outcomes rather than abstract academic analysis.  
* **Find Seams and Plant "Embedded Sensors" (Michael Feathers, *Working Effectively with Legacy Code*):** Identify seams where behaviour can be isolated without rewriting surrounding code, and write **characterization tests** that record what the system actually does today before changing anything.  
* **Displace Incrementally Along Seams (Martin Fowler; Cartwright, Horn & Lewis, *Patterns of Legacy Displacement*):** Clarify business outcomes, break displacement into small parts along seams, deliver value incrementally so returns fund continued work, and evolve organisational habits alongside the tech.  
* **Solve Measurable Problems and Know What *Not* to Fix (Marianne Bellotti, *Kill It with Fire*):** Anchor strategy on concrete baselines (SLOs, latency, outage frequency, cost), deliberately leave low-impact legacy modules untouched, and settle architectural debates with short, time-boxed experiments.  
* **Weight Code by History and Prove Parity Live (Adam Tornhill, *Software Design X-Rays*; Maude Lemaire, *Refactoring at Scale*):** Overlay VCS churn, temporal coupling, and author silos onto static complexity to find true maintenance hotspots, then validate new seams with runtime baselines and shadow/parity diffs before cutover.  
* **Constrain AI with Graphs, Lineage, and Checks (Thoughtworks / Martin Fowler, 2024–2026):** Pair LLMs with deterministic AST knowledge graphs, triangulate across multiple lenses (UI, code, schemas, runtime), preserve strict lineage back to source artifacts, and treat AI as an evidence-constrained analyst—never an oracle.

---

[Back to the contents](./README.md)
