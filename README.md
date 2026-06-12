# Hermes Planning Skills

A 4-skill planning system for Hermes Agent — from quick take to full methodology.

## Which skill do I need?

| You want to... | Skill | Time |
|---|---|---|
| Make a plan for a clear, well-scoped task | `/plan` | 10-30 min |
| Get a quick rigorous take on a small decision (1-2 turns) | `/pulse` | ~5 min |
| Shape a well-scoped design with skeptical review before committing | `/shape` | 30-60 min |
| Run the full structured methodology for complex, multi-domain work | `/deepthink` | hours-days |

**Decision tree:**

```
1. Is the design space OPEN or CLOSED?
   CLOSED → /plan
   OPEN   → continue

2. For OPEN — is the decision small (1-2 turns) or big (plan file)?
   SMALL  → /pulse
   BIG    → continue

3. For BIG open design — is it multi-domain, multi-worker, fuzzy goal, or > 1 day?
   YES    → /deepthink (full)
   NO     → /shape
```

## Install

Copy the 4 skill directories into your Hermes skills directory:

```bash
cp -r plan pulse shape deepthink ~/.hermes/profiles/<your-profile>/skills/software-development/
```

The skills will be loaded into a new Hermes session on next start.

## The 4 Skills

### `/plan`
Closed-spec implementation planning. Single-pass, produces a plan file in `.hermes/plans/`. Huddle is optional (Step 7). For when you know what you want and just need to figure out how to build it.

### `/pulse`
Quick rigorous take on a small open decision. Inline analysis in chat, no plan file. 2 competing options, synthesis paragraph, recommended path. For when the decision is reversible, low-stakes, or fits in 1-2 turns.

### `/shape`
Well-scoped design with mandatory naysayer review before committing to a plan. Composes `/plan` (deliverable) + `multi-model-review` (2-seat huddle with skeptic). For when the task is clear but the design space is wide-open (architecture choice, gamification UX, naming, brand work).

### `/deepthink`
Full 8-phase structured methodology: clarification, 3 parallel workers, 3 design lenses, synthesis, skeptic gate, 7-dim quality scorecard, Kanban dispatch, retrospective. For multi-domain, multi-worker, fuzzy-goal, or > 1 day tasks.

## License

MIT
