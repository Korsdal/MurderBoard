# MurderBoard

A Claude Code plugin that runs a **simulated hostile review panel** against a release's feature set, so a developer can find the corporate and commercial questions they cannot yet answer — *before* leadership asks them in the room.

The name is borrowed from the mock-panel that lawyers and political nominees endure before the real thing. The point of a murder board is not to predict the exact questions. It is to surface the ones you cannot answer.

## What it is

- A **developer-run preparation tool** — you run it on your own work, in private.
- Triggered for **major releases and new projects**, typically at the MVP or early-access stage. The cadence is release-shaped, not commit-shaped.
- Focused on **features and their commercial impact**: market, sales, ROI, customer reception, governance-as-business-exposure.

## What it is not

- **Not a management gate or grading tool.** Run by the developer, for the developer. This is the design decision that makes its sharpest question — *"what are you hoping nobody asks?"* — honest. In a gate, nobody volunteers their soft spot.
- **Not a security or compliance audit.** Those live elsewhere.
- **Not a per-PR check.** running the tool is usage-heavy.

## How it works

1. **A short questionnaire** asks only for what the code and docs cannot tell — your framing, your business claim, and the one question you dread.
2. **A feature-mapping skill** derives a single feature map for the release, weighting your provided docs against deterministic code signals (routes, schemas, migrations, dependencies, auth, config) by lifecycle stage. You confirm or correct this map — it is the single source of truth the panel attacks.
3. **The MurderHead orchestrator** convenes a panel of function-based personas, routes them the feature map and your claims — **but never your justifications** — and consolidates their output.
4. **You get a prioritized gap report:** a ranked short list of grounded questions you *cannot currently answer*, plus the ones you can, as reassurance.

### The boundary principle

Personas receive the feature map, the org context, and your *claims* — but **not** your design rationale or "we did it this way because of the deadline" reasoning. A panel only blindsides you if it is naive about why you made your choices. They attack the claims and the code, not the defence. The MurderHead runs in its own isolated context to keep that boundary hard.

## Usage

```
/murderboard          # full prep: 6+1 questions, full core panel
/murderboard lite     # quick prep: 3 questions, full core panel
```

⚠️ **Sensitivity.** MurderBoard inputs and outputs map your release's soft tissue and your leadership's blind spots. They are sensitive by default. Nothing is written to your repo, and the report is ephemeral. **Do not type anything you would not want subpoenaed.**

## Install

From Claude Code, add this repository as a plugin marketplace, then install:

```
/plugin marketplace add Korsdal/murderboard
/plugin install murderboard@murderboard
```

For local development, point `marketplace add` at a local checkout of the repo instead of the GitHub path.

## Status

The **full panel** and **full questionnaire** are live:

- **Core panel (always convened):** GRC (business-risk mode), Head of Engineering, Product, Strategic impact (CEO/COO).
- **On-demand panel (convened when triggered):** DPO (personal data), Legal (external legal exposure), Finance (material cost / strategic unit), Infrastructure (new infra, scaling, external dependency), Marketing (customer-facing launch), Sales (customer-facing feature tied to a deal). The MurderHead evaluates each persona's `convene_when` (from `personas/registry.json`) against the feature map's `data_touchpoints` and the questionnaire, seats the ones that trip, and reports the panel composition — including which lenses it benched and why.
- **Both questionnaires:** the full 6+1 (`/murderboard`) and the lite three-question cut (`/murderboard lite`).
- Validated against a real PHP/SQL codebase: the core panel cleared the spec §14 bar and surfaced an undocumented architecture reversal plus live personal-data exposure as top blind spots.

### Extending the panel

- **Function-level personas (supported).** Add a new *function-based* reviewer your org always has in the room — a domain or role lens — by dropping a persona file in `agents/` and registering it in `personas/registry.json`. Extends the panel or overrides a default function. Keep it generic: the persona is a *role*, not a person.

> ⛔ **Hard line: do not map a panel role to a real, named individual.** Authoring a persona that encodes a specific human's attitudes (e.g. a `ceo.md` capturing the real CEO's known fixations) is mechanically possible but **out of bounds**. Such a file is a persistent, repo-resident map of your leadership's blind spots — far more dangerous than the ephemeral run inputs, and a direct violation of the "never write sensitive material to the repo" rule below. On leak it is ruinous *regardless of whether it is fair* — a written claim that "the CEO doesn't care about customer privacy" reads as an institutional admission. Named-individual personas are gated on the same data-classification decision that blocks the calibration loop (§13.1); until that is settled, don't author them, and never commit one.

### Roadmap

- **Deferred / blocked:** the calibration loop, named-individual persona authoring, and any persisted store — all blocked on a data-classification decision (spec §9, §10, §11, §13.1). Nothing persistent ships until that is settled.

## License

Apache-2.0. See [LICENSE](./LICENSE).
