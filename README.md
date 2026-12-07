# Mikhail Davis

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=22&duration=3200&pause=1200&color=2E86AB&center=true&vCenter=true&width=600&lines=Economist+by+day.;Systems+builder+by+night.;Single-file+PHP%2FSQLite%2C+zero+dependencies.;Nothing+ships+without+an+honesty+label." alt="Typing SVG" />
</p>

By training I'm an economist — I spend my days thinking in incentives, tradeoffs, and the gap between a model and the thing it's modeling. By night (and most weekends), I build the software I wish existed: single-file PHP/SQLite systems — zero-dependency monoliths you can read top to bottom, deploy on modest hosting, and trust, since the architecture leaves little room for complexity to hide.

I run this practice under a personal discipline I call the **Gödel-Unified Council**: a standing rule that nothing gets called "done" until its scope is written down and its actual state is labeled honestly — not aspirationally. An economist's instinct for not confusing the model with reality turns out to transfer pretty well to software.

**Jump to:** [Stack](#stack) · [Activity](#activity) · [By the numbers](#by-the-numbers) · [Featured projects](#featured-projects) · [How I label status](#how-i-label-status)

<a id="stack"></a>
## Stack

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-8BC0D0?style=flat-square&logo=alpinedotjs&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)

<a id="activity"></a>
## Activity

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=mgdavisxvs&hide_border=true&theme=default" alt="GitHub streak stats" />
</p>

<a id="by-the-numbers"></a>
## By the numbers

![Repos](https://img.shields.io/badge/Repos-151-blue?style=for-the-badge)
![Active](https://img.shields.io/badge/Active%20own%20work-71-informational?style=for-the-badge)
![Archived](https://img.shields.io/badge/Archived%2Fretired-43-lightgrey?style=for-the-badge)
![Forks](https://img.shields.io/badge/Forks-37-green?style=for-the-badge)
![PHP share](https://img.shields.io/badge/PHP-57%2F71%20active-777BB4?style=for-the-badge&logo=php&logoColor=white)

| | |
|---|---|
| **Repos (total)** | 151 — mostly private workbenches, not a storefront |
| **Active, own work** | 71 (37 forks, 43 archived/retired scaffolds) |
| **Primary language** | PHP, 57 of 71 active repos — single-file, zero-Composer by default |
| **Recurring architecture** | SQLite for storage, no framework, no build step — `php -S` and you're running |
| **Governance layer** | Every project under GUC gets a scope doc and an honesty label before it ships |

<details>
<summary><strong>Why PHP + SQLite, and why single-file?</strong> (click to expand)</summary>
<br>

An economist's bias: minimize the number of moving parts you have to model. One file means one place to read the whole system's behavior — no hidden state spread across a framework's lifecycle hooks, no dependency tree to audit for a CVE. SQLite means no server process to keep alive, no connection pool to tune, and a database you can back up with `cp`. It's a constraint, not a dogma — a few projects below reach for Python or TypeScript where the problem calls for it (ML inference via ONNX, a browser-native frontend) — but the default is "could I understand this file in one sitting," and most of the time the answer stays yes because the architecture never had the chance to sprawl.

</details>

<a id="featured-projects"></a>
## Featured projects

<details open>
<summary><strong>🏗️ g7</strong> — GC Commander V7, a self-hosted ERP for general contractors</summary>
<br>

- Roughly 1,400 feature modules across estimating, PM, contracts, scheduling, finance, and procurement
- Python/ONNX sidecar for inference work the PHP core delegates out
- Its own evidence-labeling and PHPUnit testing conventions, the same spirit as the GUC scale below

[→ github.com/mgdavisxvs/g7](https://github.com/mgdavisxvs/g7)
</details>

<details>
<summary><strong>🏙️ boston-apex-mm</strong> — CityLedger, a municipal permit-ops platform</summary>
<br>

Built around a real public-works workflow: permits in, inspections out.
- Admin dashboard, contractor portal, and an inspector field-capture app
- Risk scoring on incoming permit applications
- CSV / Socrata / ArcGIS data ingestion for municipal open-data feeds
- Cron worker, test suite, and CI

[→ github.com/mgdavisxvs/boston-apex-mm](https://github.com/mgdavisxvs/boston-apex-mm)
</details>

<details>
<summary><strong>🛰️ operator-console-apexmd</strong> — an ops console for running the rest of this fleet</summary>
<br>

- Issue tracking, CI/CD, and deployment/canary automation in one place
- GitHub sync and an AI gateway for routing model calls
- Paired with a separate Python agent framework
- 94-file test suite

[→ github.com/mgdavisxvs/operator-console-apexmd](https://github.com/mgdavisxvs/operator-console-apexmd)
</details>

<details>
<summary><strong>⚙️ forge-apexmd</strong> — a DSL compiler and codegen toolchain</summary>
<br>

- 219 modules, 40 codegen targets
- Hand-rolled DSL with its own compiler pipeline
- Ships a web IDE and an LSP server, so editors get real completions against the DSL

[→ github.com/mgdavisxvs/forge-apexmd](https://github.com/mgdavisxvs/forge-apexmd)
</details>

<details>
<summary><strong>🧩 mged</strong> — Project Hub, a pluggable control plane</summary>
<br>

- Kernel/module architecture — projects, notes, todos, calendar, monitoring, and AI chat all ship as plugins
- Plugin system is the actual extension point, not a theming layer
- CI deploy workflow

[→ github.com/mgdavisxvs/mged](https://github.com/mgdavisxvs/mged)
</details>

<details>
<summary><strong>🎨 art6</strong> — Artist Apex, a large PHP monolith with AI chat extensions</summary>
<br>

- ~157,000-line single-file PHP core
- AI chat extensions backed by SQLite
- A Python/ONNX helper process for the ML inference the core can't do itself

[→ github.com/mgdavisxvs/art6](https://github.com/mgdavisxvs/art6)
</details>

<details>
<summary><strong>📋 campaign</strong> — VIGIL ("40 Dayz & 40 Nightz")</summary>
<br>

A small, focused PHP/SQLite project tracker — proof that not everything here needs to be a monolith.

[→ github.com/mgdavisxvs/campaign](https://github.com/mgdavisxvs/campaign)
</details>

<details>
<summary><strong>🏛️ pharos</strong> — environment-awareness & energy-cost intelligence engine</summary>
<br>

Single-file PHP/SQLite app that watches its own host and prices what it costs to run. Zero Composer dependencies.
- 8 operational panels: system health, capabilities, cost-of-compute, workload router, bottlenecks, alerts, dispatch queue, operations
- 51-jurisdiction energy-cost + CO₂e model, with bill import gated by tally-stick reconciliation (refuses a rate the bill itself contradicts)
- Local-inference economics for Ollama: $/MTok marginal vs. loaded cost, CO₂e/MTok, break-even duty cycle against a cloud price sheet
- Every value carries a confidence label — `measured`, `inferred`, `manual`, or `unknown` — and the system never silently upgrades one

[→ github.com/mgdavisxvs/pharos](https://github.com/mgdavisxvs/pharos)
</details>

<a id="how-i-label-status"></a>
## How I label status

Across these projects I use a consistent evidence scale instead of calling everything "done" — the same discipline an economist applies to a model: state what you're confident about, flag what you're not, and don't let one quietly inflate into the other.

| Label | Meaning | What it does *not* claim |
|---|---|---|
| **Concept** | Problem and proposed scope are documented. | Code may not exist yet. |
| **Prototype** | A limited workflow can be demonstrated. | Not hardened, not tested against edge cases — built to show the idea works, not to survive contact with real use. |
| **Runnable** | Installation and basic operation are documented. | Hasn't been exercised against failure modes, bad input, or load. |
| **Verified** | Core workflows and failure cases have recorded results. | Isn't necessarily running anywhere outside a dev environment. |
| **Deployed** | A running deployment exists and its scope is stated. | Doesn't mean anyone other than me depends on it yet. |
| **Adopted** | Real practitioners use it, with shareable evidence. | The ceiling of the scale — evidence of outside use, not just outside interest. |

A project only moves up a label when there's something concrete to point to — a test result, a running instance, a user — not because it feels basically done. Most of what's above sits somewhere between **Runnable** and **Verified**; **Adopted** is intentionally rare, because it's the one label I can't award to myself.

---
*This page and the project list above were last reviewed 2026-12-07.*
