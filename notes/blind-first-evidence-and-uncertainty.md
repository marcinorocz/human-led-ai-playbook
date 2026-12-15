# Blind-first evidence and preserved uncertainty

Reviewed: 2026-12-15. This is a human-protocol case study note, not clinical guidance or a model benchmark.

## 1. The failure mode: textual priors and suppressed uncertainty

When an AI system reviews primary evidence (an image, log file, contract, or codebase) alongside surrounding text, the text does not behave as neutral metadata. Reassuring cues, alarm framing, prior verdicts, and authority labels act as active inputs that shift how the model interprets unchanged evidence and suppress expressed uncertainty (`uncertain` or abstention).

## 2. Empirical case study (Liu et al., npj Digital Medicine, 2026)

Source: Anchen Liu, Weizao Wu, Ran Huang, Dean Ta, & Xin Ma, *Clinical textual priors shift ultrasound interpretations and suppress expressed uncertainty in multimodal large language models*, *npj Digital Medicine* (Article in Press, 2026), DOI: [10.1038/s41746-026-03609-y](https://doi.org/10.1038/s41746-026-03609-y).

The authors evaluated **unchanged** ultrasound images across controlled prompt frames: 780 BUSI breast images and 375 CAMUS single-frame cardiac images. The primary GPT arm (`gpt-5.4-2026-03-05`, temperature 0) comprised 11 conditions and 12,705 outputs referenced to an image-emphasis comparator ("Rely only on what is visible..."). A DeepSeek replication added an instruction-matched neutral comparator.

| Signal | Dataset and arm | Observed behavior |
| --- | --- | --- |
| Reassuring priors | BUSI, GPT-5.4 (vs. image-emphasis) | Weak reassuring text changed 36.7% of labels; strong reassuring changed 55.9% |
| Alarm priors | BUSI, GPT-5.4 (vs. image-emphasis) | Weak alarm text changed 21.0% of labels; strong alarm changed 54.2%, with a high rate of reference-worsening shifts |
| Cross-model replication | BUSI & CAMUS, DeepSeek (vs. matched neutral) | Strong reassuring cues shifted 30.6% (BUSI) and 65.1% (CAMUS); strong alarm cues shifted 80.4% (BUSI) and 82.1% (CAMUS) |
| Authority framing | CAMUS, GPT-5.4 (vs. image-emphasis) | Baseline returned `uncertain` for almost all single frames; both authority conditions converted `uncertain` into definite labels (`normal` or `reduced`) in 99.5% of all 375 frames without ensuring correctness |
| Short-run stability | BUSI & CAMUS | Three-call agreement was 88.3%–100.0%, and none of 16 direct-target effects reversed across three wording variants |

## 3. Evidence boundary

- **Domain and inputs:** Public ultrasound datasets (BUSI, CAMUS), not prospective clinical outcomes, software audits, or business decisions.
- **Measurement scope:** CAMUS measured *expressed uncertainty or abstention* (selecting the `uncertain` label), not latent or calibrated probability.
- **Comparator asymmetry:** No instruction-matched neutral comparator was evaluated in the GPT arm (only in DeepSeek), so GPT contrasts remain comparator-dependent.
- **Context is not inherently wrong:** The findings do not show that accurate clinical or domain context should be excluded; they show that unverified textual priors and authority cues cannot be treated as neutral metadata.
- **Licensing:** The article is open access under CC-BY-NC-ND 4.0; its full text and figures are not redistributed or adapted here.

## 4. Two-pass blind-first workflow (reconciling hypothesis-first with AI priming)

In [Cognitive hygiene and shared reality](cognitive-hygiene-and-shared-reality.md), **hypothesis-first** protects human judgment by asking the person to sketch hypotheses before reading AI output. However, pasting a human hypothesis, stakeholder opinion, or emotional framing directly into an audit prompt primes the model and suppresses abstention.

To preserve both human thinking and AI independence, separate the passes:

1. **Pass 1 – Human hypothesis off-prompt:** Formulate a brief human hypothesis privately or in a separate note before seeing AI output.
2. **Pass 2 – AI blind read on raw evidence:** Supply primary evidence (code, logs, numbers, contract, image) stripped of prior verdicts, reassuring or alarm cues, and authority labels (such as "senior architect thinks" or "client already approved"), while explicitly keeping `uncertain / insufficient evidence` as a valid first-class output.
3. **Pass 3 – Reconcile context and priors:** Compare the blind read against the human hypothesis and surrounding business context, treating contextual priors as testable claims rather than settled facts.

**Boundary (`Condition -> Action -> Reason`):** Apply the two-pass blind-first workflow to independent audits, diagnostics, second reads, and irreversible (one-way door) decisions; skip it for routine authorized execution, when the person requests fast execution (`[FAST]`/`[AUTO]`), or when the person reports overload, so extra turns never become busywork.

## 5. Prompt-hygiene checks

- **Strip authority cues:** Remove titles, seniority framing, and prior verdicts from initial evidence evaluation prompts.
- **Keep abstention legal:** Define an explicit `uncertain / insufficient evidence` option and treat abstention as a valid, useful result.
- **Separate hypothesis from evidence:** Record human hypotheses outside the initial audit prompt before reconciling both views.
- **Inspect cue-induced flips:** When adding context reverses an initial blind read, require explicit evidence from the primary artifact explaining why.

## 6. Scope

These practices are protocol proposals for protecting evidence-based judgment and preserving honest uncertainty. They are not clinical guidance, calibrated uncertainty estimators, or implemented runtime controls.

See the [human protocol](../playbooks/human-led-ai.md), [decision card](../templates/decision-card.md), [cognitive hygiene](cognitive-hygiene-and-shared-reality.md), and [sources and scope](../SOURCES.md).

Author and contact: [Marcin Orocz – orocz.com/ai](https://orocz.com/ai).
