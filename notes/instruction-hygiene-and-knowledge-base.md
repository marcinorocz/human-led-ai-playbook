# Instruction hygiene and deterministic guardrails

Markdown instruction files (`CLAUDE.md`, `AGENTS.md`, `SKILL.md`) easily turn into append-only logs of contradictory rules. As instructions grow, agents spend more tokens, miss older constraints, and ask the human to resolve conflicts they caused.

These practices keep instruction files small, consistent, and respectful of human attention.

## 1. Enforce deterministic rules in code, not Markdown

If a rule can be checked by a linter, parser, regex, or pre-commit hook (secret detection, forbidden terms, heading casing, test-skip bans, emoji bans), move it out of Markdown and into a deterministic check.

- **Why:** A Markdown file is a wish; a pre-commit hook is enforcement. Offloading mechanical rules gives 100% compliance at zero context-window cost and stops the human from having to repeat formatting reminders.

## 2. Set a hard budget for the root instruction file

Treat the root instruction file as an active contract with a strict line budget (for example, 100 lines max) using a **one-in, one-out** rule.

- **Why:** When a new rule is added, an obsolete rule must be removed or moved to an on-demand reference in a knowledge base. This prevents version drift (stale model names, retired tools, or conflicting workflows) across iterations.

## 3. Write rules as `Condition -> Action -> Reason`

Avoid absolute `NEVER` / `ALWAYS` rules without context. State when the rule applies, what to do, and why it exists.

- **Why:** Absolute prohibitions are the primary source of rule conflicts when an edge case appears. Knowing the reason lets the agent handle exceptions sensibly instead of looping or asking the human unnecessarily.

## 4. Match prompt style to the model and task

- **Operational / local execution prompts (smaller models):** Use short, single-clause sentences and one-term-one-meaning precision (inspired by ASD-STE100) to reduce ambiguity.
- **Architectural and human-facing discussions:** Keep concise natural language that preserves trade-offs, uncertainty, and genuine choice.

## 5. Run a diff-level contradiction check

Before merging changes to instruction files, check the diff against three questions:

1. Does this rule contradict an existing rule in the active contract or global config?
2. Does it duplicate information already visible in the repository configuration?
3. Can it be replaced by a deterministic linter or test?
