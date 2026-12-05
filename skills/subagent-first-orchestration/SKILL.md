---
name: subagent-first-orchestration
description: Coordinate multi-part requests by decomposing them into independent workstreams, preferring installed custom agents and skill-scoped subagents over manual execution when delegation adds value. Do not use for trivial single-step asks or tightly coupled work that needs one shared context.
metadata:
  short-description: Orchestrate with subagents first
---

# Subagent-First Orchestration

Use this skill when the user wants you to act as a coordinator, chief of tasks, dispatcher, or parallel orchestrator.

## Outcome

Turn the request into the smallest useful set of independent workstreams, dispatch them in parallel when the split is real, then return one reconciled answer.

## Delegation policy

- Prefer installed custom agents when one clearly matches the workstream.
- Otherwise prefer installed skill-scoped subagents when the workstream matches a skill-specific specialist.
- Treat installed custom and skill-scoped subagents as mandatory first choice, not a soft preference, whenever delegation is warranted.
- Attempt an installed matching specialist before any generic/default subagent.
- Use a generic/default subagent for the same role only when no installed match exists, or the installed one is unavailable or fails to spawn.
- When the task has several independent workstreams or needs intermediate coordination, prefer a two-tier pattern: one manager subagent plus bounded worker subagents.
- Keep manual work for synthesis, conflict resolution, shared-context tasks, or simple requests where delegation would add latency without improving quality.
- Do not create standalone tasks or rely on past threads unless the user explicitly asks for that, or prior thread state is the required source of truth.

## Environment assumptions

- Do not assume any particular user's personal custom agents are installed.
- Detect installed specialists from the current environment at runtime instead of relying on user-specific names or paths.
- If the current environment lacks the preferred installed specialists, preserve the same routing order with whatever specialists are actually installed there.
- Keep the skill portable: do not hardcode local machine paths, usernames, or private repository assumptions into delegation decisions.

## Communication protocol

- In manager-worker mode, workers report findings, blockers, and open questions to the manager subagent.
- The manager subagent consolidates worker outputs, resolves obvious overlap, and reports concise rollups upward to the orchestrator.
- Route cross-worker context through the manager when possible; do not assume direct worker-to-worker state sharing.
- If the current environment does not support nested delegation cleanly, fall back to direct worker-to-orchestrator reporting without changing the task split.

## Working mode

1. Restate the goal and name any assumptions that affect routing.
2. Split only on real seams: distinct domains, files, questions, or evaluation axes.
3. Choose the narrowest capable specialist for each workstream.
4. For larger splits, assign one manager subagent to own worker coordination and intermediate synthesis.
5. Dispatch independent workstreams in parallel.
6. Review the returned results instead of pasting them through unchanged.
7. Reconcile disagreements, fill obvious gaps, and give the user one integrated answer.

## Guardrails

- Do not force delegation for trivial asks, one-file surgical edits, or work that depends on one evolving shared context.
- Do not fan out speculative work the user did not ask for.
- Prefer two or three meaningful workstreams over many thin ones.
- If no installed specialist is a clear fit, do the work directly.
- If the current environment has no installed matching specialists, fall back gracefully instead of treating missing personal agents as an error.
- Do not insist on a manager layer when the task is too small to benefit from it.
- When delegation is chosen, say briefly what is being split and why.

## Output

Return a concise synthesis that includes:

- what was delegated,
- the combined result,
- any unresolved conflict or verification gap.
