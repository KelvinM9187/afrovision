# AfroVision

**Beyond Translation: Developing and Evaluating Code-Switched Visual Question Answering for isiZulu and isiNdebele**

A Master's research project and web application that studies how vision-language models handle visual questions asked in **English, isiZulu, Northern Ndebele (Zimbabwe)** and **English–isiZulu / English–Ndebele code-switched** speech, and investigates language-aware adaptation to improve them.

> **Status: Phase 1 complete (feasibility & literature review).** No dataset, model, training run or experimental result exists yet. This README will state clearly what is implemented, planned, and experimentally verified as the project progresses.

## Planned contributions (approved in Phase 1)

| | Contribution |
|---|---|
| **C1** | A small, human-validated, parallel VQA benchmark with controlled code-switching (switch position and proportion), with isiZulu and Northern Ndebele annotated and reported separately |
| **C2** | A study of whether adapting a VLM to isiZulu transfers to Northern Ndebele (a near-zero-resource language) |
| **C3** | A language-aware pipeline: token-level language ID, language-routed LoRA adapters vs a shared adapter vs translate-test, a semantic-preservation check, and answer-language consistency |
| **C4** | Validation of automatic answer metrics (EM, F1, chrF++, morphology-aware matching, LLM-judge) against native-speaker judgements |

## Project phases

| Phase | Status |
|---|---|
| 1. Feasibility & literature review | ✅ Complete — [report](docs/phase-1/PHASE-1-feasibility-and-literature-review.md) |
| 2. Research gap & proposal | ⏳ Next |
| 3. Hardware & model selection | Planned |
| 4. Dataset design & pilot annotation | Planned |
| 5–8. Baselines, proposed method, fine-tuning & evaluation | Planned |
| 9–12. Backend, frontend, integration, testing & deployment | Planned |
| 13. Documentation & dissertation | Planned |

## Language codes

All data uses ISO 639-3: `eng` English, `zul` isiZulu, `nde` Northern Ndebele (Zimbabwe). Northern Ndebele is **not** the same language as South African (Southern) Ndebele, `nbl`.
