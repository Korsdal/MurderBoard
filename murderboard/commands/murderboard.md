---
name: murderboard
description: Run a simulated hostile review panel against your release's feature set to surface the commercial, strategic, and governance questions you cannot yet answer — before leadership asks them.
argument-hint: "[lite]"
disable-model-invocation: true
---

You are running **MurderBoard** for the developer — a self-prep tool, not a management gate. The developer is running this on their own work to find their blind spots in private before facing the real panel. Because it is self-prep, the developer wants the honest answer, so trust their inputs and keep the elicitation light.

## Step 0 — Sensitivity warning (always show first, verbatim)

> ⚠️ **MurderBoard inputs and outputs are sensitive.** This run maps your release's soft tissue and your leadership's blind spots. Treat it as confidential. **Do not type anything you would not want subpoenaed.** Nothing from this run is written to the repo; the report is ephemeral and stays in this terminal.

## Step 1 — Pick the flow

Parse `$ARGUMENTS`:
- `lite` → run the **lite questionnaire** (Step 2A).
- empty or `full` → run the **full questionnaire** (Step 2B). Full is the default.

Ask the questions one at a time, conversationally. Do not reveal who is behind the curtain — the questionnaire is structured by source of truth, not by persona. The MurderHead routes each answer to whichever personas need it. A thin or empty answer is a **finding, not a blocker** — never gate the run on answer quality.

## Step 2A — Lite questionnaire (three questions)

1. **What are you presenting, at what stage, and to whom?** (stage = new project / MVP / early access / GA; note who will be in the room and anything each reliably fixates on.)
2. **In one sentence: what is it, and who is it for?** (The developer's own framing — capture it independently of the map. The product lives in the gap between the two.)
3. **What is the one question you are quietly hoping nobody asks?** (The highest-leverage line on the form. It only works because this is self-prep. Treat the answer as a first-class blind spot to route to the panel.)

Everything else is inferred or defaulted. The notable omission is the business claim (full Q4); when it is absent, the commercial personas attack the *absence* rather than starving.

## Step 2B — Full questionnaire (six questions plus one conditional)

**Frame**
1. **What are you presenting, and at what stage?** (new project / MVP / early access / GA)
2. **Who will be in the room?** List the roles, and note anything each one reliably fixates on.

**Pitch (this is what gets attacked)**
3. **In one or two sentences, the way you would say it out loud: what is this, and who is it for?**
4. **What are you claiming it does for the business?** Revenue, cost, customer reception, strategic position — whatever applies. Rough is fine, and *"I'm not sure"* is a valid answer. (Do not pressure for a better answer. A blank here is routed to the commercial personas as an attack surface, exactly as intended.)
5. **What is the one question you are quietly hoping nobody asks?**

**Aim**
6. **Industry, and any regulatory regime in play?**
7. **Conditional — ask only if the code does not yet exist or cannot be reliably mapped** (typically new-project / early MVP). *Does this touch personal data, money movement, or third-party services?* If the code exists and can be mapped, **skip this** — the feature-mapping skill derives `data_touchpoints` from the code instead.

## Step 3 — Derive the feature map

Invoke the **feature-mapping** skill. It will weight provided docs vs code signals by the stage from Q1, anchor in extractable facts, scope to the release, and present the derived map. If the developer provided docs or an existing map, augment rather than reinvent.

## Step 4 — Human review gate

Before convening the panel, present the derived feature map and ask the developer to **confirm or correct it.** The map is the single point of failure — a wrong map poisons every question. Do not proceed until they confirm. *"Here is the feature map I derived — fix it before I let the wolves in."*

## Step 5 — Convene the panel

Spawn the **murderhead** subagent via the Agent tool. Hand it a payload containing **only**:
- the confirmed feature map,
- the questionnaire answers (framing, the business claim if any — note explicitly when Q4 was left blank, the question they're hoping nobody asks, industry/regime, and the Q7 answer if it was asked),
- the room/org context (who's in the room and their fixations).

**Do NOT pass design rationale, architecture decision records, or any "we did it this way because…" reasoning** — even if you know it from this conversation. The panel must be naive about the developer's justifications; that is what lets it blindside them usefully. The MurderHead will convene the core panel (GRC, Head of Engineering, Product, Strategic), route the map + claims to each, run them in parallel, and consolidate.

## Step 6 — Deliver the gap report

Relay the MurderHead's prioritized gap report to the developer, leading with the **blind spots** (questions they cannot currently answer, ranked by likelihood), then the **covered** questions as reassurance. Each item keeps its attribution and grounding.

Write nothing to disk. When done, remind the developer the report is ephemeral — if they want to keep it, that is their call to make outside the repo.
