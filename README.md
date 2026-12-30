## Lakshmi Chakradhar Vijayarao

I study when the evidence used to make claims about large language models can be trusted: whether a detector score, a label, a faithfulness test or an intervention result reflects the **model** or the **instrument** that measured it. I build the checks that tell the two apart, and turn them on my own results, on published ones, and on the open-source tools the field uses to score models.

[Email](mailto:lakshmichakradhar.v@gmail.com) · [LinkedIn](https://linkedin.com/in/lakshmichakradharvijayarao) · [ORCID](https://orcid.org/0009-0002-9858-5571) · M.S. Computer Science, UT Dallas (2025)

---

#### Current work

- **What the ± on agent leaderboards measures.** Terminal-Bench, SWE-rebench, HAL and Vals.ai report run-to-run spread as the uncertainty of a score, which holds the tasks fixed. I measure what that does to claims about gaps between agents, and propose task-level intervals in the tools that compute them ([olmo-eval #658](https://github.com/allenai/olmo-eval/pull/658), [Terminal-Bench #3114](https://github.com/harbor-framework/terminal-bench/issues/3114), [EvalEval #427](https://github.com/evaleval/every_eval_ever/issues/427)).
- **Harmful overthinking under validated measurement** (write-up in progress): re-measuring a published reasoning-model failure metric with a validated verifier and a chance baseline.

#### Papers

| | Status | Code |
|:--|:--|:--|
| **Rerun Spread Is Not a Leaderboard Error Bar: Terminal-Bench 2.0 and How Public Leaderboards Report Uncertainty**<br/><sub>On the public Terminal-Bench 2.0 runs, the leaderboard's own interval formula calls 144 of 190 pairs of submissions different; an interval with tasks as the unit calls 60. Four of the five public leaderboards that state a method for repeated runs report run-to-run spread as the uncertainty of a score.</sub> | Note, Dec 2026 · [note](https://doi.org/10.5281/zenodo.25678917) | code in the record · [olmo-eval PR #658](https://github.com/allenai/olmo-eval/pull/658) |
| **The Chance Level of the Intervention g-mean² Depends on the Model Being Monitored**<br/><sub>A random monitor is said to score 0.25 on OpenAI's monitorability metric; on the paper's own worked example it scores 0.354, and one monitor of fixed quality scores from 0.48 to 0.90 on models that differ only in base rate and hint-following. Checked with OpenAI's released metric code, unchanged.</sub> | Note, Dec 2026 · [note](https://doi.org/10.5281/zenodo.25674184) | code in the record · [issue #63](https://github.com/openai/monitorability-evals/issues/63) |
| **Evidence or Commitment? Two-Stage Multimodal Chain-of-Thought Learns to Copy the Stated Answer, and Training Yields No Recovery Beyond Question-Only**<br/><sub>The answer stage of MM-CoT follows a wrong stated answer 91–94% of the time. The habit is learned from the training rationales: removing their stated-answer sentences cuts following by 29.6 points (three seeds) at no accuracy cost. Training on wrong stated answers raises recovery from 1% to 31%, but never beyond a question-only model.</sub> | Preprint, Dec 2026 · [preprint](https://doi.org/10.5281/zenodo.25671559) | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/mmcot-evidence-or-commitment) |
| **The Join String in Injected-Reasoning Studies: Effects on Recovery in Four Thinking Models, and a Reporting Rule**<br/><sub>How a planted false statement is joined to the thinking-block opener changes recovery by 21 points in DeepSeek-R1-Distill-Llama-8B, through early closure of the thinking block; the effect is model- and scorer-specific. A pre-registered reporting rule for injected-reasoning studies.</sub> | Preprint, Dec 2026 · [preprint](https://doi.org/10.5281/zenodo.25671557) | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/injected-reasoning-join) |
| **What a Failure Detector Adds Beyond the Question: Reproducible Model-Specific Errors, and Why the Answer Depends on How Difficulty Is Measured**<br/><sub>A failure detector's AUROC gain over question difficulty falls from about 0.12 to 0.02 as difficulty is measured from one reference model up to ten. Each model has a repeatable error pattern of its own that its internal signals barely read (R² ≤ 0.15).</sub> | Preprint, Dec 2026 · [preprint](https://doi.org/10.5281/zenodo.25340232) | [baseline-increment](https://github.com/Lakshmi-Chakradhar-Vijayarao/baseline-increment) |
| **Fit Here, Report There: Optimism from Reused Selection Data in Hidden-State Hallucination Probes and Their Separability Ceilings**<br/><sub>Reusing selection data inflates probe AUROC only slightly (+0.0068) but lets through 0.85 extra errors per 100 answered queries; 18 of 39 published papers that choose a layer choose it on the data they report. A training-free separability ceiling overstates probe AUROC by 0.32–0.41.</sub> | Preprint, Dec 2026 · [preprint](https://doi.org/10.5281/zenodo.25339895) · extends a poster at the NeurIPS 2026 Workshop on Trustworthy AI Evaluation ([workshop version](https://doi.org/10.5281/zenodo.23624980)) | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/selection-leakage-calibration-audit) |
| **When a Patching Null Is Not Evidence: A Closed-Book Case Study and a Validity Checklist for Activation Patching**<br/><sub>GPT-2's closed-book null was uninterpretable (3.3% correct, 53.6% repetitive output). A commonly used held-out check passes a pure-noise direction 6.7–13.9% of the time; only 2 of 18 published null results pass all three checks.</sub> | Preprint, Dec 2026 · [preprint](https://doi.org/10.5281/zenodo.25340589) | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/ffn-mechanism-audit) |
| **What RAG Hallucination Detectors Add Beyond Task Metadata on RAGTruth: Six Detectors under One Audit**<br/><sub>Six RAG hallucination detectors sit 0.095 apart by pooled AUROC on RAGTruth but 0.238 apart within a task: 73% of pooled pairs compare responses from different tasks, where a model that knows only task type, length and passage count already scores 0.79. Their gains over that model range from +0.121 to +0.018. A pre-registered check on RAGBench did not reproduce the pattern, so the claim is scoped to RAGTruth. A one-line fix to ReDeEP's released code was sent to its authors as a pull request.</sub> | Preprint, Dec 2026 · [preprint](https://doi.org/10.5281/zenodo.25340472) | [PR #17](https://github.com/Jeryi-Sun/ReDEeP-ICLR/pull/17) |
| **No Evidence Beyond Measured Difficulty: A Validity Check on Difficulty Baselines for LLM Failure Probes**<br/><sub>An apparent early-warning signal was answer length under ROUGE-L labels and question difficulty under corrected ones; the hidden-state probe adds no evidence of information beyond the model's own measured difficulty on three models (5,200 runs), but difficulty measured from another model's samples does not absorb it.</sub> | Preprint, Dec 2026 · [preprint](https://doi.org/10.5281/zenodo.25176679) | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/p3-self-refinement-reaudit) |
| **AIG: Towards a Mechanistic Science of Retrieval Integrity in Associative Memory Systems**<br/><sub>Retrieval geometry degrades before output accuracy fails; a retrieval-isolation score warns ahead of failure in 94.4% of 270 trials.</sub> | Presented, MeMo Workshop, University of Rome Tor Vergata, June 2026; proceedings to appear in CEUR-WS | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/aig-associative-memory-governance) |
| **Confident and Wrong: Detecting Confabulation from Hidden States Where Output Confidence Is Blind**<br/><sub>Preliminary: not yet tested against difficulty, length and P(True) baselines; steering along the probe did not change answers.</sub> | Preliminary | [code](https://github.com/Lakshmi-Chakradhar-Vijayarao/detection-without-control) |

#### Software

- **[baseline-increment](https://github.com/Lakshmi-Chakradhar-Vijayarao/baseline-increment)** ([PyPI](https://pypi.org/project/baseline-increment/)): does a detector's score add anything beyond cheap baselines such as task, length and question difficulty? Grouped cross-validation, refit bootstrap and a permutation null, validated on simulated scenarios. Listed in the [Inspect extensions directory](https://inspect.aisi.org.uk/extensions/) (merged [PR #6664](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6664)).
- **[credence-guard](https://github.com/Lakshmi-Chakradhar-Vijayarao/credence-ai)** ([PyPI](https://pypi.org/project/credence-guard/)): Claude Code hooks that hold coding agents to requirements you approved and check an agent's "all tests pass" against a fresh, full pytest run (narrowed suites, piped exit codes and edited tests do not count).
- **[gatedrag-release](https://github.com/Lakshmi-Chakradhar-Vijayarao/gatedrag-release)**: an LLM release gate whose own error rates are measured against a simple rule.
- **[abstain-or-gate](https://github.com/Lakshmi-Chakradhar-Vijayarao/abstain-or-gate)**: a pre-registered test of abstention training (QLoRA SFT then DPO) against a calibrated runtime gate at matched coverage; training did not beat the gate.

#### Open source: fixing how evaluation tools score models

I find and fix places where evaluation code reports a number its data doesn't support: a failed or unparseable judge call counted as a real verdict, answer matching that reads a letter or word out of context, confidence intervals or p-values computed at the wrong unit, and rankings that depend on the order of tied scores. Merged fixes include [EleutherAI/delphi](https://github.com/EleutherAI/delphi/pull/210), [vLLM Semantic Router](https://github.com/vllm-project/semantic-router/pull/9399), [SAELens](https://github.com/decoderesearch/SAELens/pull/857), [FlashRAG](https://github.com/RUC-NLPIR/FlashRAG/pull/297), [AgentCompass](https://github.com/open-compass/AgentCompass/pull/527), [MathVista](https://github.com/lupantech/MathVista/pull/47), [OpenLIT](https://github.com/openlit/openlit/pull/2336), [ExtractBench](https://github.com/run-llama/ExtractBench/pull/284), [alibaba/skill-up](https://github.com/alibaba/skill-up/pull/527), [llm-jp-judge](https://github.com/llm-jp/llm-jp-judge/pull/70) and [ragbits](https://github.com/deepsense-ai/ragbits/pull/1003).

#### How I work

- Pre-registration with kill criteria, held-out evaluation, cheap baselines first, and validated instruments before any claim.
- Every claim is tracked in a registry. When a held-out or controlled test fails, the claim is withdrawn and the repository says so in a dated note. Example: an early-answer-commitment result in reasoning models ("90% fewer thinking tokens") was withdrawn in November 2026 after an instrument check showed the probe tracked position in the reasoning chain.

#### Service

Reviewer, NeurIPS 2026 Workshop "Who Verifies the Agents? Toward Reliable Agent Development".

<details>
<summary>Earlier projects (archived; each README opens with a dated status note)</summary>

| Project | What it was | Where it led |
|:--|:--|:--|
| [mech-int](https://github.com/Lakshmi-Chakradhar-Vijayarao/mech-int) | Component-level analysis of hallucination in GPT-2 | When a Patching Null Is Not Evidence |
| [harp](https://github.com/Lakshmi-Chakradhar-Vijayarao/harp) | Hidden-state hallucination detector on Qwen2.5-3B | Fit Here, Report There |
| [fail-chain](https://github.com/Lakshmi-Chakradhar-Vijayarao/fail-chain) | Failure propagation in self-refinement pipelines | Measured Difficulty, Not Early Warning |
| [guardian](https://github.com/Lakshmi-Chakradhar-Vijayarao/guardian) | Local-Fisher reliability filter on Mistral-7B | Fit Here, Report There |
| [geom-proof](https://github.com/Lakshmi-Chakradhar-Vijayarao/geom-proof) | Fisher-separability bound on detector AUROC | Fit Here, Report There |

</details>
