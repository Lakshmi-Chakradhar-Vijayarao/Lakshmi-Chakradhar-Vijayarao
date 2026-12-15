### Lakshmi Chakradhar Vijayarao

I study when the evidence used to make claims about large language models can be trusted: whether a detector score, a label, a faithfulness test or an intervention result reflects the **model** or the **instrument** that measured it. I build the checks that tell the two apart, and turn them on my own results and on published ones.

[Email](mailto:lakshmichakradhar.v@gmail.com) · [LinkedIn](https://linkedin.com/in/lakshmichakradharvijayarao) · [Hugging Face](https://huggingface.co/Lakshmi-Chakradhar-Vijayarao) · M.S. Computer Science, UT Dallas (2025)

---

#### Current work: do tests of reasoning measure reasoning?

- **Stated-answer following in Multimodal-CoT** (pre-registered; active). The answer stage follows a wrong stated answer 91% of the time against correct evidence. Removing stated answers from the training rationales cut this to 66.9% at no accuracy cost (replicated on new seeds, −29.6 pp). A known corrupted-answer method cut following by 83 pp on constructed conflicts but only about 5 pp on the model's own natural errors: constructed-conflict tests overstate robustness.
- **Harmful overthinking under validated measurement** (three models complete; write-up in progress). A published reasoning-model failure metric reports 22–33 points. With a validated verifier, a swap-trace chance baseline and truncated traces separated, the effect is 0.5 points on Qwen3-4B (90% CI 0.0–1.3) and 2.2 points on R1-Distill-1.5B (0.6–3.9). On the paper's own Qwen3-8B, with its settings, the released scorer gives 15.0% against a chance baseline of 10.0%, and probing every line raises the baseline more than the score (26.7% vs 16.7%).

#### Papers

| | Status | Code |
|:--|:--|:--|
| **Data Reuse, Not Selection: A Code-Verified Audit of Optimism in Hidden-State Hallucination-Detection Pipelines**<br/><sub>Reusing evaluation data to configure a detector makes its thresholds let through 0.85 extra unflagged errors per 100 answers (25 independent samples). The cost comes from reuse, not selection.</sub> | Accepted, NeurIPS 2026 Workshop on Trustworthy AI Evaluation (poster) · [workshop version](https://doi.org/10.5281/zenodo.23624980) · [extended preprint](https://doi.org/10.5281/zenodo.25217028) | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/selection-leakage-calibration-audit) |
| **Model-Specific Errors Beyond Difficulty: What Detectors Add, and What Models Can Read**<br/><sub>Across up to 13 open-weight models, a detector's AUROC gain over leave-one-model-out difficulty falls from about 0.12 (one reference model) to about 0.02 (ten). Errors carry a repeatable model-specific part (split-half r 0.88–0.90 on QA) that the model's own signals barely read (R² 0.03–0.15).</sub> | Manuscript in preparation | [baseline-increment](https://github.com/Lakshmi-Chakradhar-Vijayarao/baseline-increment) |
| **Measured Difficulty, Not Early Warning: A Validity Check on Difficulty Baselines for LLM Failure Probes**<br/><sub>An apparent early-warning signal was answer length under ROUGE-L labels and question difficulty under corrected ones; the hidden-state probe adds no evidence of information beyond the model's own measured difficulty on three models (5,200 runs), but difficulty measured from another model's samples does not absorb it.</sub> | Preprint, Dec 2026 · [preprint](https://doi.org/10.5281/zenodo.25217086) | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/p3-self-refinement-reaudit) |
| **A Loose Ceiling, Not a Certificate: Auditing Fisher-Separability Bounds on Hallucination Detectability**<br/><sub>The training-free bound is never violated but over-predicts probe AUROC by 0.32–0.41; most of the gap is estimator bias.</sub> | Preprint, Oct 2026 · [preprint](https://doi.org/10.5281/zenodo.23625498) | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/geom-proof) |
| **When Is an Activation-Patching Null Interpretable? Outcome-Metric Checks and the Limits of a Held-Out Gate**<br/><sub>"Patching changed nothing" is evidence only if the experiment could have detected a change; an eleven-item checklist makes that testable.</sub> | Preprint, Dec 2026 · [preprint](https://doi.org/10.5281/zenodo.25217030) | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/ffn-mechanism-audit) |
| **AIG: Towards a Mechanistic Science of Retrieval Integrity in Associative Memory Systems**<br/><sub>Retrieval geometry degrades before output accuracy fails; a retrieval-isolation score warns ahead of failure in 94.4% of 270 trials.</sub> | Presented, MeMo Workshop, University of Rome Tor Vergata, June 2026; proceedings to appear in CEUR-WS | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/aig-associative-memory-governance) |
| **Confident and Wrong: Detecting Confabulation from Hidden States Where Output Confidence Is Blind**<br/><sub>Preliminary: not yet tested against difficulty, length and P(True) baselines; steering along the probe did not change answers.</sub> | Preliminary | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/detection-without-control) |

#### Software

- **[baseline-increment](https://github.com/Lakshmi-Chakradhar-Vijayarao/baseline-increment)** ([PyPI](https://pypi.org/project/baseline-increment/)): does a detector's score add anything beyond cheap baselines such as task, length and question difficulty? Grouped cross-validation, refit bootstrap and a permutation null, validated on simulated scenarios. Listed in the [Inspect extensions directory](https://inspect.aisi.org.uk/extensions/) (merged [PR #6664](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6664)).
- **[Credence](https://github.com/Lakshmi-Chakradhar-Vijayarao/credence-ai)**: an MCP server that tracks unverified values in AI coding sessions and gates file writes that depend on them until they are confirmed.

#### How I work

- Pre-registration with kill criteria, held-out evaluation, cheap baselines first, and validated instruments before any claim.
- Every claim is tracked in a registry. When a held-out or controlled test fails, the claim is withdrawn and the repository says so in a dated note. Example: an early-answer-commitment result in reasoning models ("90% fewer thinking tokens") was withdrawn in November 2026 after an instrument check showed the probe tracked position in the reasoning chain.

#### Service

Reviewer, NeurIPS 2026 Workshop "Who Verifies the Agents? Toward Reliable Agent Development".

<details>
<summary>Earlier projects (archived; each README opens with a dated status note)</summary>

| Project | What it was | Where it led |
|:--|:--|:--|
| [mech-int](https://github.com/Lakshmi-Chakradhar-Vijayarao/mech-int) | Component-level analysis of hallucination in GPT-2 | When Is an Activation-Patching Null Interpretable? |
| [harp](https://github.com/Lakshmi-Chakradhar-Vijayarao/harp) | Hidden-state hallucination detector on Qwen2.5-3B | Data Reuse, Not Selection |
| [fail-chain](https://github.com/Lakshmi-Chakradhar-Vijayarao/fail-chain) | Failure propagation in self-refinement pipelines | Measured Difficulty, Not Early Warning |
| [guardian](https://github.com/Lakshmi-Chakradhar-Vijayarao/guardian) | Local-Fisher reliability filter on Mistral-7B | Data Reuse, Not Selection |
| [geom-proof](https://github.com/Lakshmi-Chakradhar-Vijayarao/geom-proof) | Fisher-separability bound on detector AUROC | A Loose Ceiling, Not a Certificate |

</details>
