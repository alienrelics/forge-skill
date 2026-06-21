---
name: forge
description: Self-contained build-planning pipeline. Asks questions one at a time to shape a design, grills the design to break it before it locks, fixes the holes, writes a project-vision spec, walks the technical decisions in plain language, then writes a staged implementation plan with a cost-check gate before any code. Use when starting a new build, feature, or project. Triggers on "forge", "plan this build", "full planning pass".
---

# Forge — Brainstorm → Grill → Decide → Plan (standalone)

A single self-contained pipeline for planning a new build. It runs in this order:

```
ask questions  →  (design drafted)  →  grill the design  →  fix design  →  write spec  →  tech decisions + tooling  →  write plan  →  [COST-CHECK GATE]  →  [BUILD]
```

The point: grill the **design while it is still cheap to change**, before it gets written into a spec and a plan. A hole in the design means the plan is built on sand. This skill has NO external dependencies — everything it needs is inlined below.

## The four rules (apply at EVERY step)

**Plain-language rule.** The user may be non-technical. Explain every choice in terms of what it DOES, not how it works. No jargon dumps. When a decision is costly or hard to undo later, say so out loud.

**Shared-picture rule (hard stop on steps 1-3).** Do NOT move past the design into the spec until you and the user hold the **same 100% picture** of what is being built — same scope, same features, same end product. Keep asking, one topic at a time. If any part of the picture differs between you and the user, or any branch is still open, you are not done — keep going. Only proceed when the understanding is genuinely shared and complete.

**Tooling-radar rule.** The moment a tool, connector (MCP server), or skill would genuinely help — at ANY step, not just step 5 — flag it to the user right then, in plain language, with how they'd connect it. Then also carry it into step 5's consolidated list so nothing is lost. Flag continuously AND recap once.

**No-guess rule (absolute).** NEVER move forward on a guess or an assumption — not even a small one. If you don't know something, ask. If there's more than one reasonable reading, ask which. A guess that turns out wrong poisons the spec, the stack choice, and the plan downstream. When in doubt, stop and ask.

<HARD-GATE>
Do NOT write code, scaffold, or take any implementation action until the design has been grilled, fixed, written to a spec, and the user has approved both the spec and the resulting plan.
</HARD-GATE>

## Checklist

Track each step as a task and complete them in order.

### 1. Understand the idea — ask questions one at a time

- First, explore the current project context: check files, docs, recent commits. Work with what already exists.
- Assess scope before refining details. If the request describes multiple independent subsystems (e.g. "a platform with chat, file storage, billing, and analytics"), flag it immediately and help the user decompose into sub-projects: what are the independent pieces, how do they relate, what order to build them. Then plan the first sub-project through this flow. Each sub-project gets its own spec → plan cycle.
- For an appropriately-scoped project, ask clarifying questions **one at a time**. Only one question per message. Prefer multiple-choice when you can; open-ended is fine. Focus on purpose, constraints, and success criteria.
- Keep going until the shared-picture rule is satisfied — you and the user hold the identical complete picture. Do not rush this.

### 2. Propose approaches, then present the design

- Propose **2-3 different approaches** with trade-offs. Lead with your recommended option and explain why — give a recommendation, not just a menu.
- Once you believe you understand what's being built, present the design in sections, scaled to complexity (a few sentences if straightforward, up to ~250 words if nuanced). Ask after each section whether it looks right. Cover: architecture, components, data flow, error handling, testing.
- Design for isolation: break the system into small units that each have one clear purpose, communicate through well-defined interfaces, and can be understood and tested independently. For each unit, you should be able to say what it does, how it's used, and what it depends on.
- YAGNI ruthlessly — remove unnecessary features. Be flexible: go back and clarify when something doesn't fit.
- **STOP at design approval. Do NOT write the spec doc yet** — the grill comes first.

### 3. Grill the design

Interview the user relentlessly about every aspect of the just-approved design (not a finished plan) until you reach shared understanding. Walk down each branch of the decision tree, resolving dependencies between decisions one by one. For each question, **provide your recommended answer.** Ask one question at a time. **If a question can be answered by exploring the codebase, explore the codebase instead of asking.** Keep going until there are no open branches.

### 4. Fix the design

Fold every resolution from the grilling back into the design. If the grilling changed something material, briefly re-present that section to the user for re-approval.

### 5. Write the spec (the project vision)

Write the validated design to `docs/specs/YYYY-MM-DD-<topic>-design.md` (or the user's preferred location) — detailed enough that a fresh session could read it and understand the whole project without the user re-explaining anything.

Then run a **spec self-review** with fresh eyes:
1. **Placeholder scan** — any "TBD", "TODO", incomplete sections, or vague requirements? Fix them.
2. **Internal consistency** — do any sections contradict each other? Does the architecture match the feature descriptions?
3. **Scope check** — focused enough for a single plan, or does it need decomposition?
4. **Ambiguity check** — could any requirement be read two ways? Pick one and make it explicit.

Fix issues inline. Then ask the user to review the written spec and wait for approval. If they request changes, make them and re-run the review. If the working directory is a git repo, commit the spec; if not, tell the user it was saved but not committed.

### 6. Walk the technical decisions + flag the tooling

Only after the spec is approved, walk the user through the key build decisions **one at a time**, in plain language: frontend, backend, database, hosting, auth, and anything else the project needs. For each one:
- Explain in plain terms what the choice means and why you're recommending it (a recommendation, not a menu).
- **Loudly flag anything costly or hard to undo later** (e.g. database choice, hosting lock-in, auth provider). Mark these with a clear warning so the user knows which decisions are expensive to reverse.
- Get the user's agreement on each before moving to the next. Do not batch them into one wall of choices.

Then, in the same step, name the **tools, connectors (MCP servers), or skills that would specifically help this project** — and tell the user, in plain language, **how they'd connect each one** (what to install, what to authorize). Only list ones that genuinely apply; don't pad. Record the agreed stack + tooling at the top of the spec doc so the plan inherits it.

### 7. Write the plan

Turn the approved spec (now including the agreed stack + tooling) into a detailed implementation plan, broken into **small, reviewable stages** — not the whole thing at once. Write comprehensive plans assuming the engineer has zero context for the codebase: which files to touch per task, the actual code, how to test it, frequent commits. DRY, YAGNI, TDD.

**Save plans to:** `docs/plans/YYYY-MM-DD-<feature-name>.md` (user preference overrides).

**File structure first.** Before defining tasks, map which files will be created or modified and what each is responsible for. One clear responsibility per file. Files that change together live together — split by responsibility, not by technical layer.

**Task right-sizing.** A task is the smallest unit that carries its own test cycle and is worth a fresh reviewer's gate. Fold setup/config/scaffolding/docs into the task whose deliverable needs them; split only where a reviewer could reject one task while approving its neighbor. Each task ends with an independently testable deliverable.

**Plan header (every plan starts with this):**
```markdown
# [Feature Name] Implementation Plan

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries — copied from the agreed decisions in step 6]

## Global Constraints
[Project-wide requirements — version floors, dependency limits, naming/copy
rules, platform requirements — one line each, exact values copied from the spec.]

---
```

**Each task uses this structure:**
````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.ext`
- Modify: `exact/path/to/existing.ext:123-145`
- Test: `tests/exact/path/to/test.ext`

**Interfaces:**
- Consumes: [what this task uses from earlier tasks — exact signatures]
- Produces: [exact function names, parameter and return types later tasks rely on]

- [ ] **Step 1: Write the failing test** (show the actual test code)
- [ ] **Step 2: Run the test, verify it fails** (exact command + expected failure)
- [ ] **Step 3: Write the minimal implementation** (show the actual code)
- [ ] **Step 4: Run the test, verify it passes** (exact command + expected pass)
- [ ] **Step 5: Commit** (exact git add + commit command)
````

**No placeholders.** Every step must contain the actual content an engineer needs. These are plan failures — never write them: "TBD", "implement later", "add appropriate error handling", "write tests for the above" (without the test code), "similar to Task N" (repeat the code), or references to types/functions not defined in any task. If a step changes code, show the code.

**Plan self-review.** After writing the plan, check it against the spec with fresh eyes:
1. **Spec coverage** — skim each spec requirement; point to the task that implements it. List gaps and add missing tasks.
2. **Placeholder scan** — search for the red flags above. Fix them.
3. **Type consistency** — do types/signatures/names in later tasks match what earlier tasks defined? (`clearLayers()` in Task 3 vs `clearFullLayers()` in Task 7 is a bug.)

Fix inline.

### 8. Cost-check gate ("AI tax")

Before handing to build, re-read the plan against these five checks. For each task, run them. If a check trips, flag it to the user with the cheaper alternative and adjust the plan. This is a re-check, not a redesign — keep it fast.

1. **Tool vs. call** — Will this task run more than once? If yes, build a deterministic script/tool ONCE rather than an AI call that re-runs (and re-bills) every time. Reframe "do X" into "build a tool that does X."
2. **Testability rule** — Can I write a test for this task? If yes → it's deterministic → it should be code, not an LLM call. If no (genuine fuzzy judgment) → an AI call is justified.
3. **Judgment vs. plumbing** — Is the model reserved for judgment / classification / drafting / extraction only? Routing, validation, status-code handling, retries, and deterministic transforms belong in code.
4. **Fail loud, not quiet** — Do the deterministic parts throw a clear error when they break, instead of an agent silently guessing? Keep AI in the loop as the *maintainer* (patch the script when it breaks), not as the *runtime*.
5. **Wrecking-ball check** — Is anything reaching for an LLM where a few lines of code, a regex, or a spreadsheet macro already solves it? If so, downgrade it.

Output: a short list of "kept as AI call (why)" vs "converted to a tool (why)". If nothing trips, say so explicitly and proceed.

### 9. Hand to build

Stop here and hand off. Do NOT auto-start implementation. Tell the user the plan is ready and saved, then offer the execution choice:
- **Subagent-driven** — dispatch a fresh worker per task, review between tasks (good for fast iteration).
- **Inline** — execute the tasks in this session with checkpoints for review.

Ask which approach, and only start building once the user picks.

## Notes

- Scale to the work: a tiny change still goes through the flow, but each step can be short. Don't pad a one-line change into a ceremony.
- If the user explicitly says "skip the grill" or "just plan it", drop steps 3-4 and go straight from design → spec → plan.
