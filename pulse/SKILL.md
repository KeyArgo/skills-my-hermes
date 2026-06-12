---
name: pulse
description: "Use when the user wants a quick rigorous take on a small open decision (1-2 turns). Inline analysis in chat, no plan file. For small architectural choices, naming, pick-a-library, reversible decisions. For multi-step tasks, use /shape. For closed-spec implementation plans, use /plan."
version: 1.0.0
author: KeyArgo
license: MIT
metadata:
  hermes:
    tags: [planning, pulse, quick, decision, design, methodology]
    related_skills: [plan, shape, deepthink]
---

# Pulse — Quick Rigorous Take

`/pulse` is the fastest path in the 4-pattern planning system. Use it for small open decisions where the stakes are low or the question is reversible.

## When to Use

**Use `/pulse` when:**
- The decision fits in 1-2 turns (one question, one answer)
- The stakes are low or the decision is reversible
- Examples: naming a variable, picking between 2 libraries, a quick architectural take

**Do not use when:**
- The task needs a plan file → use **`/shape`**
- The spec is clear and implementation is straightforward → use **`/plan`**
- The task is multi-domain, multi-worker, fuzzy goal, or > 1 day → use **`/deepthink`**

## The 4-Pattern Decision Tree

```
1. Is the design space OPEN or CLOSED?
   CLOSED → /plan
   OPEN   → continue

2. For OPEN — is the decision small (1-2 turns) or big (plan file)?
   SMALL  → /pulse (this skill)
   BIG    → continue

3. For BIG open design — is it multi-domain, multi-worker, fuzzy goal, or > 1 day?
   YES    → /deepthink
   NO     → /shape
```

## The Method

```
Phase 0:      CLARIFY — quick clarifying question (or skip if obvious)
Phase 2-PULSE: single inline analysis (no worker dispatch)
Phase 3-PULSE: 2 competing options (not 3 lenses)
Phase 4-PULSE: synthesis paragraph + recommended path
Phase 8-PULSE: 1-line retro, no artifact
```

**Phase 0 — CLARIFY:** One clarifying question max. If the question is obvious, skip.

**Phase 2-PULSE — Analysis:** Single inline analysis. State the tradeoffs clearly. If both options have merit, say so. If one is clearly better, say why.

**Phase 3-PULSE — Options:** Present exactly 2 options (not 3). "A vs B" is cleaner for a quick take than "A vs B vs C." If you find yourself describing a third option, pick the two strongest.

**Phase 4-PULSE — Synthesis:** One paragraph. State the recommendation and the reason. If the answer is "it depends," say what it depends on and give a default.

**Phase 8-PULSE — Retro:** One line at the end: "This was/wasn't a good fit for /pulse because..." Write this for yourself, not for the user.

## Escalation

If `/pulse` reveals the task is bigger than expected, escalate to `/shape` or `/deepthink` in a follow-up turn. `/pulse` is a fast path, not a stripped-down full path — it skips ceremony, not rigor.

## Related Skills

- **`/plan`** — closed-spec planning, produces a plan file. `/pulse` has no plan file output.
- **`/shape`** — multi-step design with mandatory naysayer. `/pulse` is inline analysis with no plan file.
- **`/deepthink`** — full 8-phase methodology. `/pulse` is the fast sibling for 1-2 turn decisions.

## Worked Example

**2026-06-09 — naming a new skill.** "Should I call it /lite or /shape?" Small open decision, 1-2 turns. `/pulse` produced a 1-paragraph recommendation with reasoning. The decision was made in the same turn. Full `/deepthink` would have taken 30 minutes and produced a packet for a 5-minute question.

## Verification Checklist

- [ ] Decision was small (1-2 turns) and reversible
- [ ] Exactly 2 options presented (Phase 3-PULSE)
- [ ] Recommendation stated with reasoning (Phase 4-PULSE)
- [ ] 1-line retro written (Phase 8-PULSE)
- [ ] Escalation to `/shape` or `/deepthink` if the task was bigger than expected
