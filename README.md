# Human-led AI playbook

A human protocol for working with AI while protecting mental health, agency, attention, and life outside work.

**Human mental health and dignity take precedence over productivity, throughput, cost savings, and the pressure to keep up with AI.**

If a workflow conflicts with a person's stated boundaries or is reported to be overwhelming, change, reduce, or pause the workflow. Do not ask the person to absorb the cost just to keep the system productive.

Created by [Marcin Orocz — orocz.com/ai](https://orocz.com/ai).

## Start small

1. Choose one useful outcome and decide what “enough” means.
2. State your boundaries: when you are unavailable, what needs your decision, and when work should stop.
3. Ask the agent to prepare the [task brief](templates/task-brief.md) from what it already knows.
4. Use the [human protocol](playbooks/human-led-ai.md). A break or a decision not to proceed is a valid outcome.

No daily reporting ritual, health disclosure, or productivity streak is required.

## What belongs here

- Human choice, consent, and the right to stop.
- Manageable decisions, concise communication, and freedom from manufactured urgency.
- Informed approvals: evidence, uncertainty, consequences, and recovery options.
- Workflows that slow new approval demands when agreed human review capacity is full.
- Rest, relationships, privacy, and the right to be unavailable.
- Optional, pre-agreed time and spending pauses, with narrowly scoped trusted-person release and independent recovery.
- Honest evidence and the ability to disagree with AI.
- Cognitive hygiene, plain language, and shared factual records that guard against sycophantic or siloed AI outputs.
- Practices for sharing work without transferring all coordination burden to a person.

This is a collaboration protocol, not a clinical assessment or treatment program. It makes no claim to prevent or treat mental health conditions.

## Resources

| Resource | Purpose |
| --- | --- |
| [Human protocol](playbooks/human-led-ai.md) | Human rights, agent commitments, pauses, and return to work |
| [Task brief](templates/task-brief.md) | A useful outcome within human boundaries |
| [Decision card](templates/decision-card.md) | A small, clear choice with a genuine pause option |
| [Small tasks, bounded human demand](notes/claude-agent-os-human-demand.md) | Lessons from Kamil Matysik's Claude Agent OS and our human-first additions |
| [Instruction hygiene and deterministic guardrails](notes/instruction-hygiene-and-knowledge-base.md) | Keeping agent `.md` files small, conflict-free, and enforced by code instead of repeated reminders |
| [Cognitive hygiene and shared reality](notes/cognitive-hygiene-and-shared-reality.md) | Protecting independent thinking, plain language, and shared team facts against sycophantic drift |
| [Blind-first evidence and preserved uncertainty](notes/blind-first-evidence-and-uncertainty.md) | Empirical case study (*npj Digital Medicine*, 2026) on textual priors, authority cues, and two-pass blind review |
| [Sources](SOURCES.md) | Origins, scope, and specialist technical references |
| [Contributing](CONTRIBUTING.md) | Improve the protocol without adding pressure or surveillance |

## Technical implementation belongs with specialists

For implementation, consult the maintainers and documentation of [Cezar](https://github.com/open-mercato/cezar) for coding-agent orchestration and [Basal](https://github.com/rkinas/basal) for typed decisions and classification. [Claude Agent OS by Kamil Matysik](https://github.com/KamilMatysikAI/claude-agent-os) offers a file-based approach to coordinating agent work and explicit human tasks. See our [human-demand analysis](notes/claude-agent-os-human-demand.md). Other tools may fit a particular context better.

These are references, not integrations, safety certifications, or universal recommendations. This project does not maintain engines, model benchmarks, deployment instructions, or orchestration infrastructure. Whatever tool you choose, check whether its actual behavior respects your boundaries. A Markdown file cannot enforce them.

## How we judge usefulness

Does the person have more choice, less unwanted interruption, and a manageable amount of review work? Can they stop without pressure and resume without rebuilding the context?

Review includes understanding evidence, checking results, and following up—not just clicking approve. Optional observations of review effort, unwanted interruptions, and work outside agreed hours should improve the workflow, never become employee scores or health surveillance.

A faster workflow does not pass if it violates the person's boundaries. Rest does not need to produce a measurable business return.

## Author, provenance, and reuse

Learn more or get in touch at [orocz.com/ai](https://orocz.com/ai). Repository content and contributions are in English.

This independent project began with a Microsoft leadership guide and was refocused around a human-first design commitment. See [SOURCES.md](SOURCES.md). Prepared with AI assistance; practices remain open to critique and evaluation.

Original contributions are available under the [MIT License](LICENSE). Third-party materials are not included or relicensed.
