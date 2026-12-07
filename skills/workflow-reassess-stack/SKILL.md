---
name: workflow-reassess-stack
description: Reassess an AI architect's stack against model and host changes, observed workflow friction, or user corrections. Use primary sources and representative acceptance cases to support maintenance decisions.
---

# Reassess the stack workflow

Method version: 3.

Assess whether model or harness changes, workflow friction, or corrections should alter the stack's methods, configuration, or delegation. It runs on the monthly cadence when one is configured in the host scheduler, or on explicit request between scheduled runs.

## Uses

Read the applicable instructions below before acting.

- [ORCHESTRATE.MD](../../ORCHESTRATE.MD): start, resume, or status; PLAN.md; waits and handoffs; and the shared execution rules.
- context, search, verify, reconcile, decompose, storyline, and deslop as appropriate. If one is unavailable, use the procedure directly and say what did not run.

## Start, resume, or status

Follow [Start, resume, or report status](../../ORCHESTRATE.MD#start-resume-or-report-status). Resolve the authorized operational working folder, the current skill and workflow inventory, the working profile, the prior assessment, and the designated private maintenance or shared records. Never store operational findings or private configuration in public toolkit files.

- **Start:** establish the review period, relevant releases, current configurations, audience, and decisions to support.
- **Resume:** reload source dates, tested configurations, completed cases, pending comparisons, and decisions. Reuse valid evidence and rerun only what changed.
- **Status:** report coverage, evidence, gaps, regressions, recommendations, and next actions without making unrequested changes or inventing results.

Keep the instance in PLAN.md or its existing equivalent, using the fields in [ORCHESTRATE.MD](../../ORCHESTRATE.MD#planmd) plus configuration baselines. Store detailed evidence with the assessment.

## Assessment loop

1. **Collect the evidence for the review.** For model and harness changes, use current primary vendor documentation and release notes. Record dates, versions, availability, prerequisites, and uncertainty. For user corrections, inspect the original professional requests, feedback, and artifacts when available. Identify the first-pass shortfall, the correction, and its applicability. Record the coverage privately. Use titles and summaries to find sources. Verify execution claims from historical assistant reports against separate evidence.
2. **Inventory exposure.** Map each skill and workflow to its model, harness, tools, source access, artifact route, scheduling, memory, permissions, and handoff dependencies across ChatGPT Work, Codex, Claude Code, or other configured hosts. Report missing configuration rather than assuming parity.
   Reassess every entry for vendor-specific terminology, assumptions, examples, tools,
   and dependencies, including unchanged entries. Generalize reusable methods and
   move operational provider choices to private configuration. Naming a supported
   host is acceptable; requiring an employer's tools for a generic method is not.
3. **Assess effects.** Review context handling, reasoning, tool use, delegation, computer use, artifact quality, structured output, long-running work, resumption, evaluation, latency, and cost where evidence exists. Name the affected methods and the practical consequence for daily architecture work.
4. **Choose acceptance cases.** Use independently written synthetic inputs with observable expected outcomes. Include a realistic request that previously needed avoidable refinement when evidence supports one. Check what a usable first response or artifact should contain, which facts or constraints must survive, and what decision still needs the user's input. As relevant, exercise source routing, conflicting context, traceability, reconciliation, session preparation, writing, and artifact handoffs.
5. **Compare honestly.** Run equivalent inputs against current and candidate configurations only when access, authorization, and tools allow. Keep configuration versions, inputs, outputs, observations, and scoring criteria. If one side is unavailable, report a documentary assessment or an untested proposal; never fabricate comparisons, costs, or runtime results.
6. **Prioritize changes.** Map each durable lesson to the skill or file that owns the method. Distinguish a reusable correction from a local preference or project constraint. Make the smallest change that would prevent the rework. Record affected entries, trade-offs, expected effort, dependencies, and owners where they inform priority. Keep source-to-change mappings, evidence strength, and observed or proposed validation in private records.
7. **Apply or hand off.** Complete routine maintenance that is already authorized, with appropriate checks. Keep consequential changes reviewable and wait for the relevant authority. Coordinate with existing maintenance work and release candidates instead of producing duplicates.

## Action boundaries

- Never silently change default models, harnesses, permissions, source locations, production integrations, or artifact routes. Explain meaningful choices and intended actions, and report the understanding state. Current vendor documentation does not prove local compatibility.
- Do not create, modify, or duplicate schedules without explicit authorization. The monthly trigger is a host scheduler setting, not a runtime this skill provides. Preserve independently authorized maintenance routines.
- Keep detailed customer records in their shared folders and only relevant source references in the assessment. Every public memory data file stays zero bytes under memory/README.md; native-host memory controls remain unchanged.
- For a public candidate, follow the version-bound independent review, approval, and publication procedure in [AGENTS.md](../../AGENTS.md#public-boundaries).
- Produce requested decks and formal documents through [storyline](../storyline/SKILL.md); if no usable base exists, return the content brief and ask for a reference first.
- Save under the shared rules, and keep completed action IDs and evidence so resumed work repairs partial failures without repeating successful external actions.

## Handoff or completion

Return the review period, assessed inventory and configurations, primary sources, cases actually run, findings, prioritized recommendations, open decisions, owners, and next actions. Keep documentary checks, runtime observations, and untested expectations distinct.

Complete the scoped review or checkpoint an explicit waiting or incomplete state. A release announcement, a generated report, or a successful schedule registration does not show that the whole stack was tested or upgraded.
