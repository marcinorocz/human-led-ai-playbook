# Cognitive hygiene and shared reality

Reviewed: 2026-12-13. This is a human-protocol note, not a clinical assessment or scientific study.

## 1. Why cognitive hygiene matters (cognitive atrophy and personalization drift)

Human-led AI collaboration protects more than time and boundaries; it also protects independent judgment. Two coupled risks appear when teams rely on AI without guardrails:

1. **Cognitive atrophy (epistemic dispossession):** When an agent drafts every analysis, rewrites every message, and summarizes every meeting, people gradually lose practice in manual synthesis, plain writing, and critical reasoning. What starts as convenience turns into dependence when the person can no longer spot a flawed premise without asking the model again.
2. **Personalization drift and sycophantic silos:** Adaptive chats learn what a specific user rewards. Given identical source facts, a personalized assistant can produce shallow summaries for one person and deep analyses for another, or tailor conclusions to match the requester's expectations. In organizations, different teams can end up with confident, polished, and mutually incompatible versions of the same reality.

## 2. Source and evidence boundary

This note draws on an opinion column by Marek Skała, *„Głupiejemy. Poziom IQ zwyczajnie spada”. Wykorzystanie AI w firmach prowadzi do absurdów, a kompetencje zanikają [OPINIA]* (published 2026-11-24, Ringier Axel Springer Polska / Onet / Forbes Poland; consulted from a supplied PDF on 2026-12-13; no canonical URL has been verified, and the PDF is not redistributed).

Key observations reported in the column:

- **Personalization asymmetry (Natalia Hatalska at EFNI):** ChatGPT explicitly noted that an analysis was deeper because the user was recognized as a trendsetter; follow-up testing showed that identical input data produced substantially different conclusions and depth depending on who asked and what the chat had previously learned.
- **Divergent team summaries (theoretical workshop case):** Tested across seven corporate workshops, the scenario describes three departments meeting weekly. Instead of taking notes, participants record the meeting and ask AI for summaries. Soon each department trains its own chat to match local expectations. Attention during meetings drops, conflicts emerge after three months, and within six months the three departments hold incompatible records of the same meetings while losing skill in writing concise manual notes.
- **Tower of Babel jargon:** Bureaucratic and euphemistic language (such as reporting that a turtle suffered „predatory pressure” instead of a fox biting off its tail) obscures simple facts and erodes shared understanding.

**Evidence boundary:** The column is an opinion piece combining personal anecdotes, a theoretical workshop case, and unverified adoption figures (such as 8% official vs. >50% unofficial employee AI use in Poland). Its claim of falling human IQ is the author's journalistic opinion, not a peer-reviewed psychometric or clinical finding. We treat these stories as operational design prompts, not clinical evidence.

## 3. Five cognitive hygiene practices (human-first adaptation)

| Practice | Operational behavior | Human-first boundary |
| --- | --- | --- |
| Hypothesis-first for open work | On open strategic, architectural, or analytical tasks, invite the person's brief draft or 2–3 hypotheses before delivering a complete solution. | Skip immediately if the person tags `[FAST]`/`[AUTO]`, already shared hypotheses, or reports overload; never delay routine execution. For independent audits of primary evidence, keep the human hypothesis off the initial audit prompt and reconcile after a blind read (see [Blind-first evidence and preserved uncertainty](blind-first-evidence-and-uncertainty.md)). |
| Clean-slate review and structured dissent | Support explicit clean-slate checks that ignore prior user preferences and evaluate strictly on facts, providing at least 3 concrete counterarguments or risks on major decisions. | Dissent is factual and concise; never frame disagreement as a personal score or fault. |
| Reasoning-trace audit | After complex code, analysis, or plans, list 2–3 load-bearing assumptions and 1–2 practical failure points for human verification. | Keep the audit brief and actionable (compatible with a two-minute handover). |
| Protect independent writing and synthesis | When a person pastes their own draft (email, offer, meeting note), do not rewrite it from scratch unless asked; return pointed logic, clarity, and jargon feedback while leaving final editing to the person. | Offer a full draft only when explicitly requested or when the person asks to reduce workload. |
| Plain language over jargon | Replace corporate euphemisms and redundant Anglicisms with direct, concrete facts (e.g., „the client did not pay” instead of „a delay occurred in cash-flow execution”). | Match the domain's genuine technical terms without inventing bureaucratic phrasing. |

## 4. Protecting shared reality in teams

To prevent the three-department divergence failure mode, teams can combine AI tools with lightweight human anchors:

1. **One shared factual record for cross-team decisions:** Maintain a single canonical decision and fact log for shared meetings rather than letting separate departments steer private AI chats into competing narratives.
2. **Rotated brief human synthesis:** Keep AI transcripts as a searchable archive, not a substitute for human attention. Rotate a short, manual decision summary checked by participants before closing the meeting.
3. **Periodic clean-slate cross-checks:** Review high-consequence plans in a fresh context stripped of personalized chat history and departmental preferences, checking whether different teams still agree on the underlying facts and trade-offs.

## 5. Optional personal cadence (strictly opt-in)

This protocol requires **no fixed daily ritual**. A person who wants structured practice in independent thinking can adopt, modify, or drop a weekly cadence at any time without explanation:

- **Monday (Hypotheses first):** State your own sketch or 2–3 hypotheses before prompting AI on open strategic or design questions.
- **Tuesday (Manual synthesis):** Practice manual notes and deep reading without requesting automatic AI summaries.
- **Wednesday (Devil's advocate & plain language):** Run heightened counterargument checks and aggressively cut jargon from drafts.
- **Thursday (Independent writing):** Draft important messages yourself and limit AI input to substantive, pointed critique.
- **Friday (Reasoning audit):** Audit AI outputs explicitly for hidden assumptions and practical failure modes before shipping.

## 6. Scope

These practices are protocol proposals for preserving human judgment, shared facts, and communication clarity. They are not implemented runtime controls, cognitive diagnostics, or guarantees against error.

See the [human protocol](../playbooks/human-led-ai.md), [decision card](../templates/decision-card.md), and [sources and scope](../SOURCES.md).

Author and contact: [Marcin Orocz – orocz.com/ai](https://orocz.com/ai).
