<img src="https://capsule-render.vercel.app/api?type=waving&color=0,050a14,0d2137,0e6655,1b4f72&height=220&section=header&text=Lakshmi%20Chakradhar%20Vijayarao&fontSize=42&fontColor=ffffff&fontAlignY=40&desc=Measurement%20Validity%20in%20LLM%20Reliability&descSize=17&descAlignY=62&animation=fadeIn" width="100%"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=20&pause=1400&color=1ABC9C&center=true&vCenter=true&width=820&height=45&lines=Prospective+PhD+researcher+%E2%80%94+reliable+and+verifiable+AI;Does+the+number+reflect+the+model+or+the+instrument%3F;Pre-registered.+Held-out.+Negative+results+reported." alt="Typing SVG"/>
</p>

<p align="center">
  <a href="mailto:lakshmichakradhar.v@gmail.com">
    <img src="https://img.shields.io/badge/-lakshmichakradhar.v%40gmail.com-0d1b2a?style=for-the-badge&logo=gmail&logoColor=1abc9c"/>
  </a>
  &nbsp;
  <a href="https://linkedin.com/in/lakshmichakradharvijayarao">
    <img src="https://img.shields.io/badge/-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  &nbsp;
  <a href="https://huggingface.co/Lakshmi-Chakradhar-Vijayarao">
    <img src="https://img.shields.io/badge/-HuggingFace-FFD21F?style=for-the-badge&logo=huggingface&logoColor=black"/>
  </a>
  &nbsp;
  <img src="https://img.shields.io/badge/-M.S.%20CS%20%C2%B7%20UT%20Dallas%202025-c0392b?style=for-the-badge&logo=academia&logoColor=white"/>
</p>

## Research focus

I study when the evidence used to make claims about large language models can be trusted: whether a detector score, a label, a geometric certificate or an intervention result reflects the **model** or the **instrument** that measured it. I build the checks that tell the two apart, and use them to test what a model's internal states actually reveal about its own errors.

- Validity of evaluation evidence: data reuse, leakage, label quality and statistical testing
- What hidden states reveal about model errors, and what they do not
- When null and positive results in causal interpretability are informative
- Model-specific error beyond shared question difficulty, and how much of it the model's own signals can read

## Papers

| Paper | Status | Code |
|:--|:--|:--|
| **Model-Specific Errors Beyond Difficulty: What Detectors Add, and What Models Can Read** (flagship)<br/><sub>Pre-registered study across up to 13 open-weight models. A detector's AUROC increment over leave-one-model-out difficulty falls from about 0.12 with one reference model to about 0.02 with ten. Errors contain a repeatable model-specific component (split-half r 0.88–0.90 on QA) that the model's own signals barely read (R² 0.03–0.15; every pre-registered readability test failed).</sub> | Manuscript in preparation; tool released | [baseline-increment](https://github.com/Lakshmi-Chakradhar-Vijayarao/baseline-increment)<br/>[PyPI](https://pypi.org/project/baseline-increment/) |
| **Data Reuse, Not Selection: A Code-Verified Audit of Optimism in Hidden-State Hallucination-Detection Pipelines**<br/><sub>Reusing evaluation data to configure a detector makes its confidence thresholds let through more errors than they promise: 0.85 extra unflagged errors per 100 answers across 25 independent samples. The cost comes from reusing data, not from selection.</sub> | Accepted, NeurIPS 2026 Workshop on Trustworthy AI Evaluation (poster). Extended version under review.<br/>[Preprint (DOI)](https://doi.org/10.5281/zenodo.23624980) | [selection-leakage-calibration-audit](https://github.com/Lakshmi-Chakradhar-Vijayarao/selection-leakage-calibration-audit)<br/>[Code DOI](https://doi.org/10.5281/zenodo.23624982) |
| **AIG: Towards a Mechanistic Science of Retrieval Integrity in Associative Memory Systems**<br/><sub>Retrieval geometry in correlation-matrix memories degrades before output accuracy fails; a retrieval isolation score warns ahead of failure in 94.4% of 270 trials.</sub> | Presented, MeMo Workshop, University of Rome Tor Vergata, June 2026. Proceedings to appear in CEUR-WS. | [aig-associative-memory-governance](https://github.com/Lakshmi-Chakradhar-Vijayarao/aig-associative-memory-governance)<br/>[Code DOI](https://doi.org/10.5281/zenodo.23625258) |
| **Measured Difficulty, Not Early Warning: A Pre-registered Re-audit of Failure Prediction in LLM Self-Refinement**<br/><sub>An apparent early-warning signal of agent self-correction failure was answer length under ROUGE-L labels and question difficulty under corrected ones; a pre-registered test finds no evidence the hidden-state probe adds information beyond difficulty, on three models (5,200 runs).</sub> | Extended version under review | [agentic-failure-taxonomy](https://github.com/Lakshmi-Chakradhar-Vijayarao/agentic-failure-taxonomy) |
| **Uninterpretable Nulls in Interpretability Intervention Studies: A Closed-Book Case Study and a Validity Checklist**<br/><sub>"Patching changed nothing" is evidence only if the experiment could have detected a change. An eleven-item checklist makes that testable.</sub> | Manuscript | [ffn-mechanism-audit](https://github.com/Lakshmi-Chakradhar-Vijayarao/ffn-mechanism-audit) |
| **A Loose Ceiling, Not a Certificate: Auditing Fisher-Separability Bounds on Hallucination Detectability**<br/><sub>The training-free bound is never violated but over-predicts probe AUROC by 0.32–0.41; most of the gap is estimator bias.</sub> | Preprint, October 2026<br/>[Preprint (DOI)](https://doi.org/10.5281/zenodo.23625498) | [geom-proof](https://github.com/Lakshmi-Chakradhar-Vijayarao/geom-proof)<br/>[Code DOI](https://doi.org/10.5281/zenodo.23625500) |
| **Confident and Wrong: Detecting Confabulation from Hidden States Where Output Confidence Is Blind**<br/><sub>Preliminary: among equally confident answers, a hidden-state probe separates correct from confabulated answers, but it has not yet been tested against question-difficulty, length and P(True) baselines, and steering along it did not change answers.</sub> | Preliminary | [detection-without-control](https://github.com/Lakshmi-Chakradhar-Vijayarao/detection-without-control) |

## How I work

- Experiments are pre-registered with kill criteria, evaluated on held-out data, and tested against permutation nulls with multiple-testing correction.
- Every claim is tracked in a claims registry. When a held-out or controlled test fails, the claim is withdrawn and the record says so. Example: an early-answer-commitment result in reasoning models ("90% fewer thinking tokens") was withdrawn in November 2026 after an instrument check showed the probe tracked position in the reasoning chain.
- Repositories from earlier phases carry a dated status note at the top pointing to the version that replaced them.

## Earlier projects (archived)

These were the starting point for the papers above. Several of their headline claims were later revised by those papers; each repository's README opens with a status note.

| Project | What it was | Where it led |
|:--|:--|:--|
| [mech-int](https://github.com/Lakshmi-Chakradhar-Vijayarao/mech-int) | Component-level analysis of hallucination in GPT-2 | Uninterpretable Nulls |
| [harp](https://github.com/Lakshmi-Chakradhar-Vijayarao/harp) | Hidden-state hallucination detector on Qwen2.5-3B | Data Reuse, Not Selection |
| [fail-chain](https://github.com/Lakshmi-Chakradhar-Vijayarao/fail-chain) | Failure propagation in self-refinement pipelines | Measured Difficulty, Not Early Warning |
| [guardian](https://github.com/Lakshmi-Chakradhar-Vijayarao/guardian) | Local-Fisher reliability filter on Mistral-7B | Data Reuse, Not Selection |

## Open-source software

**[baseline-increment](https://github.com/Lakshmi-Chakradhar-Vijayarao/baseline-increment)** ([PyPI](https://pypi.org/project/baseline-increment/)): does a detector's score add anything beyond cheap baselines such as task, length and question difficulty? Grouped cross-validation, refit bootstrap and a conditional-randomisation permutation null, validated on 18 simulated scenarios; warns when results depend on a small reference panel. Listed in the extensions directory of [UKGovernmentBEIS/inspect_ai](https://inspect.aisi.org.uk/extensions/) (merged [PR #6664](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6664)).

**[Credence](https://github.com/Lakshmi-Chakradhar-Vijayarao/credence-ai)**: an MCP server that tracks unverified claims in AI coding sessions (rate limits, software versions, thresholds) and gates file writes that depend on them until they are confirmed.

## Service

Reviewer, NeurIPS 2026 Workshop "Who Verifies the Agents? Toward Reliable Agent Development".
