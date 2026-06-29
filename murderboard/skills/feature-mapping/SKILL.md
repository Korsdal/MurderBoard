---
name: feature-mapping
description: Derive a feature map for a release or project — the single source of truth the MurderBoard panel interrogates. Weights provided docs vs deterministic code signals by lifecycle stage, anchors in extractable facts rather than intuiting from raw source, and ends with a human review gate. Used by the /murderboard command before the panel convenes.
---

# Feature-mapping skill

You produce **one feature map** for a release or project. Every MurderBoard persona consumes this artifact identically, so a confidently-wrong map propagates to the whole panel. It is the single point of failure. Treat it with the corresponding care, and **always end with a human review gate.**

## Rule 1 — Do not intuit features from raw source in one pass

Do not read a pile of source and free-associate a feature list. Anchor the map in **extractable facts**, then assemble and narrate over them. The facts come from deterministic code signals:

- routes / endpoints / front controllers
- OpenAPI / GraphQL schemas
- database migrations and models, `.sql` schema files
- infrastructure-as-code
- the dependency manifest (`composer.json`, `package.json`, etc.)
- auth middleware / session / login includes
- config and environment variables

## Rule 2 — Weight the sources by lifecycle stage

This reverses the usual advice, and the reversal is the point. You are told the stage (questionnaire Q1: new project / MVP / early access / GA). Weight accordingly:

- **New project / MVP / early access:** *intent runs ahead of implementation.* Provided documents (PRD, pitch deck, one-pager, the founder's napkin) are the **primary source of truth.** The deterministic code signals above become a **sanity check** — "does anything in the repo actually back this claim yet?" Half of what gets pitched may not exist in the repo, and that gap is itself a finding.
- **GA / mature code:** the weighting flips back toward the code signals — the implementation is now the most reliable description of the feature.

## Rule 3 — Augment, do not reinvent

If the developer provided a feature map or docs, **augment** them rather than deriving from scratch. Reconcile their framing against the code signals; don't discard their work.

## Rule 4 — Scope to the release or project, not the monolith

The strategic, finance, and product lenses need **release-level altitude** to function — a diff would starve them. Map the release or project under discussion, not the entire codebase.

## Output: the feature-map artifact

Emit a structured map. This is the contract every persona depends on.

**Release-level header:**
- `stage` — new-project | mvp | early-access | ga
- `release_scope` — what this release/project is, in scope terms
- `claimed_business_impact` — the developer's claim about revenue/cost/reception/strategy (may be thin or absent; a blank is a finding, not a blocker)

**Per feature:**
- `id` — short stable handle
- `name`
- `description` — one line
- `source` — doc | code | both
- `evidence` — concrete refs (file paths, routes, doc sections) that back it
- `backed_by_code` — does the repo actually back this claim yet? (yes / partial / no / not-applicable-at-this-stage)
- `data_touchpoints` — does it touch personal data? money movement? third-party services? (this field later drives on-demand persona convene triggers — DPO, Legal, etc.)
- `scope_notes` — anything about boundaries, assumptions, or what is explicitly out

## Final step — human review gate

Present the derived map to the developer and ask them to **confirm or correct it before the panel convenes.** This is the one artifact a human signs off on, precisely because it is the SPoF: *"here is the feature map I derived — fix it before I let the wolves in."* Do not proceed to the panel until they confirm.
