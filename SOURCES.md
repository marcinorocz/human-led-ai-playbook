# Sources, scope, and technical references

## Project direction

The health-first commitment is an explicit project design decision led by Marcin Orocz. Mental health, dignity, and agency take precedence over productivity. This is a normative commitment, not a measured clinical finding.

Version 2.0 refocuses the project on the human protocol. It supersedes version 1.0's technology-oriented operating instructions; the earlier version remains in Git history.

## Original inspiration

Microsoft, *The Leadership Guide: Becoming Frontier with Microsoft 365 Copilot and Agents*, copyright 2025, consulted as the supplied PDF `-MSFT-E-Book-Guide-Leadership-EN_final1pdf.pdf`.

Relevant themes include human-led work (printed pp. 7–10), clear delegation (26–28), and organizational learning (33–34). The initial edition also drew on its governance and measurement sections. The present health-first hierarchy and pause protocol are this project's own proposals, not Microsoft guidance.

The source PDF is not redistributed. No official download URL has been verified for this edition. This project has no Microsoft affiliation or endorsement.

## Technical work: refer to specialist projects

| Project | Reference purpose |
| --- | --- |
| [Cezar](https://github.com/open-mercato/cezar) | Coding-agent orchestration and workflow implementation; consult its current documentation |
| [Basal](https://github.com/rkinas/basal) | Typed decisions and classification; consult its documentation and limitations |

Their documentation was consulted during the project's initial comparison. These links do not establish integration, endorsement, clinical suitability, or compliance with this protocol. Features, defaults, and limitations can change. Other tools may be more appropriate; evaluate them against the person's needs and boundaries.

We defer deployment, model selection, security engineering, benchmarking, and orchestration details to specialist maintainers and qualified implementers.

## Claude Agent OS: explicit human tasks and decisions

[Kamil Matysik's Claude Agent OS](https://github.com/KamilMatysikAI/claude-agent-os) is an additional reference for file-based coordination, short human tasks, recommended decisions, and evidence-based completion.

We consulted its README and the author's article supplied by a reader. The article's activity figures are self-reported and have not been independently reproduced. Our [analysis](notes/claude-agent-os-human-demand.md) records the consulted README blob and separates source practices from our additions: an overall human attention budget, pending requests versus accepted commitments, and slowing the inflow of human work.

These additions extend the human protocol to version 2.1. They do not establish an integration or certify the external project's controls.

## Chorouk Malmoum: human capacity at the approval stage

Source: a LinkedIn post by [Chorouk Malmoum](https://www.linkedin.com/in/chorouk-malmoum/), supplied in full by the project owner and consulted on 2026-10-16. A canonical post URL and publication date have not been verified; the link identifies the author, not the post.

The post uses a factory analogy to argue that accelerating coding alone can move the bottleneck to review, testing, or approval. It describes shared context, workflows, and guardrails as ingredients for work across the delivery lifecycle, and discusses Port.io.

Our version 2.2 additions apply that analogy to human attention: informed approval, bounded approval queues, protected offline time, and optional observation of review effort and interruptions. These are our design proposals, not claims made by the author or evidence of health benefits.

We have not evaluated Port.io or verified the post's claims about delivery speed or product capabilities. This reference does not imply affiliation, endorsement, integration, or certification. The supplied post and its images are not redistributed.

## Optional circuit breakers and trusted-person release

Version 2.3 adds a project-owner proposal prompted by a supplied X conversation with Kamil Matysik about context switching, input methods, and personal work boundaries. A canonical thread URL has not been verified. The conversation is anecdotal; it does not validate typing-based overload detection or health outcomes.

The driver-attention comparison is a design analogy only. Our proposed check-ins, operational time/spending limits, and voluntary trusted-person release are not claimed features of Claude Agent OS, Basal, or Cezar. Implementation and enforcement must be verified separately.

For the distinction between authentication and the surrounding authorization design, consult [NIST SP 800-63B-4: Authenticators](https://pages.nist.gov/800-63-4/sp800-63b/authenticators/), consulted on 2026-10-16. NIST states that manually entered OTP outputs are not phishing-resistant. NIST is cited for authentication properties, not as an endorsement of our trusted-person agreement or as evidence that it protects mental health. The release policy, privacy boundaries, and recovery requirements are this project's proposals.

## Marek Skała: cognitive atrophy, personalization drift, and shared reality

Source: an opinion column by Marek Skała, *„Głupiejemy. Poziom IQ zwyczajnie spada”. Wykorzystanie AI w firmach prowadzi do absurdów, a kompetencje zanikają [OPINIA]*, published 2026-11-24 (Ringier Axel Springer Polska / Onet / Forbes Poland), supplied in full as a PDF by the project owner and consulted on 2026-12-13. A canonical URL has not been verified, and the supplied PDF is not redistributed.

Relevant themes include Natalia Hatalska's observation from the European Forum for New Ideas (EFNI) that identical inputs yield substantially different AI analyses depending on who asks and what the chat has learned; a theoretical workshop scenario where three departments record weekly meetings into separate AI chats, lose meeting attention, and end up with three conflicting summaries and weakened manual synthesis skills; and a critique of bureaucratic „Tower of Babel” jargon that obscures concrete facts.

Evidence boundary: this is an opinion column based on anecdotes, a theoretical workshop case, and unverified adoption estimates (such as 8% official vs. >50% unofficial employee AI use in Poland). Its claim about declining IQ is journalistic opinion rather than clinical or psychometric evidence. Our version 2.4 additions (hypothesis-first prompting for open tasks, clean-slate checks, reasoning-trace audits, protecting independent drafts, plain language, and shared team decision logs) are our own protocol design proposals inspired by these risks, not empirical claims or endorsements.

## Liu et al. (npj Digital Medicine): textual priors and suppressed uncertainty

Source: Anchen Liu, Weizao Wu, Ran Huang, Dean Ta, & Xin Ma, *Clinical textual priors shift ultrasound interpretations and suppress expressed uncertainty in multimodal large language models*, *npj Digital Medicine* (Article in Press, 2026), DOI: [10.1038/s41746-026-03609-y](https://doi.org/10.1038/s41746-026-03609-y), consulted on 2026-12-15. The article is open access under CC-BY-NC-ND 4.0; the original text and figures are not redistributed or adapted here.

In a controlled within-image experiment on unchanged ultrasound images (780 BUSI breast images and 375 CAMUS single-frame cardiac images), GPT-5.4 (`gpt-5.4-2026-03-05`, temperature 0, 11 conditions, 12,705 outputs vs. an image-emphasis comparator) shifted 36.7% and 55.9% of BUSI labels under weak and strong reassuring priors, and 21.0% and 54.2% under weak and strong alarm priors. In CAMUS, where the baseline returned `uncertain` for almost all single frames, both authority-framed conditions converted `uncertain` outputs into definite labels in 99.5% of all frames without ensuring correctness. A DeepSeek replication including an instruction-matched neutral comparator showed 30.6% and 80.4% BUSI shifts and 65.1% and 82.1% CAMUS shifts under strong reassuring and alarm cues.

Evidence boundary: this is a controlled experiment on public ultrasound datasets rather than prospective clinical outcomes or non-medical audit tasks. CAMUS measured expressed uncertainty or abstention (`uncertain` label selection) rather than calibrated probability, and the GPT arm did not evaluate an instruction-matched neutral comparator (evaluated only in DeepSeek). The study does not establish that accurate domain context should be discarded; it supports separating primary-evidence review from prior verdicts and authority cues and preserving abstention, documented in [Blind-first evidence and preserved uncertainty](notes/blind-first-evidence-and-uncertainty.md).

## Evidence and limits

The protocol was prepared with AI assistance and expresses practices to evaluate. It has not been validated as a mental health intervention. Do not claim that it prevents burnout, diagnoses distress, or treats illness.

No productivity, accuracy, or return figures from the original guide are guarantees for this project. Future reports must distinguish observed behavior, voluntary feedback, hypotheses, and measured results.

Author and contact: [Marcin Orocz — orocz.com/ai](https://orocz.com/ai).
