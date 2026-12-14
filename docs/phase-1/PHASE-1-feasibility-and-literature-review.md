# AfroVision — Phase 1: Research Feasibility & Literature Review

**Project:** Beyond Translation: Developing and Evaluating Code-Switched Visual Question Answering for isiZulu and isiNdebele
**Phase:** 1 of 13 (feasibility only, so no code, data or experiments yet)
**Date:** 14 December 2026
**Status:** Approved by the student on 14 Dec 2026, with the decisions recorded in §13. Key facts re-verified against full texts.

---

## 0. How to read this report (verification status)

The first draft was written with web search only, because arxiv.org and huggingface.co were blocked. After the network was opened (14 Dec 2026), I **re-checked the most important facts directly** in the Afri-MCQA paper and dataset card, the CVQA dataset card, the IrokoBench paper and the Nooralahzadeh & Sennrich arXiv page. These are marked ✅✅. Every other claim is labelled:

| Label | Meaning |
|---|---|
| ✅✅ **Verified (full text / dataset card)** | Checked directly in the paper or dataset card. |
| ✅ **Verified (listing)** | Title, authors, venue or headline numbers seen on an official listing (arXiv abstract, ACL Anthology, NeurIPS proceedings). |
| 🟡 **Secondary** | Seen only in a secondary summary (blog, aggregator, Wikipedia) or a truncated excerpt. **Confirm against the paper before citing.** |
| ⚪ **Prior knowledge** | From my background knowledge, not re-verified this session. **Must be checked.** |

Nothing in this report is an experimental result. No model has been run, trained or evaluated.

---

## 1. Analysis of the research problem

Vision-language models (VLMs) answer questions about images. For speakers of isiZulu and isiNdebele, three failure modes interact:

1. **Language understanding failure:** the model sees the image correctly but misreads the question (e.g. Nguni noun-class prefixes and concords, agglutinative verbs such as *uphetheni* = "what is s/he holding").
2. **Grounding failure / hallucination:** the model understands the question but invents image content. Hallucination is known to be severe even in English (Li et al., 2023, POPE ✅), and may get worse when the question is harder to parse.
3. **Output-language failure:** the model answers in English, or in the wrong language, even when the answer is correct.

Code-switching ("What is the **umuntu** carrying?") adds a fourth dimension. Performance may depend on **which** words are switched (the object noun, the verb, the question word) and **how much** is switched. That is measurable, for example with the Code-Mixing Index (CMI, Das & Gambäck ⚪) and switch-point features.

These failures can be separated experimentally: the same image with parallel questions under controlled language conditions lets you attribute each error to language, grounding or output-language. That attribution is the core of a defensible research design.

---

## 2. A critical scoping issue: *which* isiNdebele?

This must be decided before any data is collected.

"isiNdebele" names **two distinct languages** (✅/🟡 Wikipedia, SADiLaR, Pretoria phonology thesis):

| | **Northern Ndebele** | **Southern Ndebele** |
|---|---|---|
| ISO 639-3 | `nde` | `nbl` |
| Where | Zimbabwe (Matabeleland), Botswana | South Africa (official language) |
| Relationship | Very close to isiZulu. Reported >85% shared lexicon 🟡 (Wikipedia; some linguists class it as a Zulu dialect, others as a language) | A different Nguni language with its own history |
| NLP resources found | Almost none: a news text collection in MOT (Palen-Michel et al., 2022 ✅, classed as a "left-behind" language); 2001 orthography rules 🟡 | NCHLT text corpus ✅, the Gaustad et al. (2022) annotated dataset ✅, the SWiP project 🟡 |
| Machine translation | No NLLB-200 support found 🟡/⚪ | No NLLB-200 support ⚪ |

**Consequences:**
- Most corpora labelled "isiNdebele" are **Southern** Ndebele. Using them for Zimbabwean Northern Ndebele would be a methodological error.
- If the project targets **Northern Ndebele**, there is effectively **no machine translation and no VQA resource**. Human annotation is the only route, and that strengthens the research gap.
- Northern Ndebele's closeness to isiZulu doesn't mean the two can be treated as one language (your brief is right on this). But it creates a scientifically interesting question: **does adaptation to isiZulu transfer to Northern Ndebele?**

➡ **Decision needed (D1):** Northern Ndebele (Zimbabwe) or Southern Ndebele (South Africa)? I recommend **Northern Ndebele** if your annotators and intended users are Zimbabwean. The rest of this report assumes that, and notes where the answer would change things.

---

## 3. Literature review

### 3.1 African-language NLP benchmarks (text)

| Work | What it is | Relevance |
|---|---|---|
| **IrokoBench**: Adelani et al., NAACL 2025 (arXiv 2406.03368) ✅ | Human-translated benchmark for 17 African languages: NLI (AfriXNLI), maths (AfriMGSM) and knowledge QA (AfriMMLU). CC BY-SA 4.0 🟡. The best open model (Gemma 2 27B) reached only 63% of GPT-4o; translate-test helped English-centric models ✅ | Shows a large English vs African-language gap in **text**, and that translate-test is a strong baseline we must compare against. **Covers isiZulu, isiXhosa, chiShona and Sesotho; no Ndebele** ✅✅ (paper §2: 17 African languages listed). |
| **AfroBench**: Ojo et al., Findings of ACL 2025 (arXiv 2311.07978) ✅ | 15 tasks, 22 datasets, 64 African languages. GPT-4o is more than 25 points worse on African languages than English; Gemma 2 27B more than 40 points worse ✅ | Quantifies the cross-lingual gap. Open code and prompts are reusable for evaluation design. |
| **Code-switched ASR corpus (soap operas)**: van der Westhuizen & Niesler, LREC 2018 ✅ | English–isiZulu (and 3 other pairs) code-switched speech from South African soap operas. 10,343 CS utterances; insertional switching (English words inside Zulu) most frequent ✅ | Empirical evidence of **how** Zulu–English switching occurs naturally. It can guide realistic code-switched question design. Access terms unclear (contact the authors). |
| **Gaustad et al., 2022**, *Data in Brief* ✅ | Parallel morphologically annotated data for isiNdebele (**Southern**), isiXhosa, isiZulu, Siswati | Useful for Zulu morphology. **Not** Northern Ndebele. |
| **Multilingual Open Text (MOT)**: Palen-Michel et al., LREC 2022 (arXiv 2201.05609) ✅ | Public-domain news in 44 languages, **including Northern Ndebele (`nde`)**: about 22.5k articles ✅ | One of the very few Northern Ndebele text sources. Text only. |

### 3.2 Multilingual and African vision-language benchmarks

| Work | What it is | Relevance |
|---|---|---|
| **Afri-MCQA**: Tonja et al., ACL 2026 (arXiv 2601.05699) ✅ | About 7.5k culturally grounded image Q&A pairs, 15 African languages, 12 countries (a later dataset card reports about 8k, 16 languages, 13 countries 🟡). Parallel English/native, text **and speech**, created by native speakers ✅. Licence: academic / CC BY-NC 4.0 🟡. Reports **near-zero accuracy on open-ended VQA in native languages** ✅ | **The closest prior work.** ✅✅ Dataset card: **CC BY-NC 4.0**, not gated, 16 language tags including **`zu` (isiZulu)**; **no Ndebele (`nd`/`nr`) and no Shona**. The isiZulu config has dev/test splits (99/150 rows on the card; the paper's Table 2 reports 528 Zulu Q&A items). The paper evaluates both multiple-choice and **open-ended** VQA (LLM-judge + chrF++). In the open-ended appendix tables, isiZulu chrF++ scores for small open models (Gemma 3, Qwen2.5-VL 3B/7B) are in the single digits to high teens, while Gemini-2.5 Pro reaches about 34–44. A full-text search finds **no mention of code-switching or code-mixing** ✅✅. It is **culture-focused**, not a controlled study of language composition. |
| **CVQA**: Romero et al., NeurIPS 2024 D&B (arXiv 2406.05967) ✅ | About 10k culturally diverse questions, 31 languages, 30 countries (v2), native-speaker authored ✅ | A multilingual cultural VQA design reference. ✅✅ Dataset card language tags: African languages are only **Amharic, Oromo and Igbo** (plus Arabic). **No isiZulu, no Ndebele.** Multiple-choice only, test split (10,374 items). |
| **xGQA**: Pfeiffer et al., Findings ACL 2022 ⚪ | GQA test-dev in 7 typologically diverse languages, for zero/few-shot transfer ✅ (description) | A standard multilingual VQA transfer protocol. No African languages ⚪. |
| **MaXM**: Changpinyo et al., 2023 ⚪ | Multilingual VQA with answers in the target language ⚪ | Shows English VLMs fail to **answer in** the target language (mBLIP paper ✅). This supports our output-language consistency metric. |
| **POPE**: Li et al., EMNLP 2023 ✅ | A polling-based object-hallucination evaluation (yes/no "Is there a X?"). Found severe hallucination in LVLMs ✅ | Directly reusable for our **visual grounding** measure, in each language condition. |

### 3.3 Code-switching and multimodality

| Work | What it is | Relevance |
|---|---|---|
| **MuCo-VQA**: Khan, Gupta & Ekbal, Findings EMNLP 2021 (arXiv 2109.04653) ✅ | About 3.7M multilingual and **code-mixed** VQA questions (Indic languages), built automatically from VQA with Google Translate and Matrix Language Frame theory, i.e. **silver** data ✅ | The main prior code-mixed VQA work. **Machine-generated, Indic, not African.** Shows synthetic code-mixing is a recognised technique. |
| **Chandu et al., 2018** 🟡 | Small human Hindi–English code-mixed question sets, including 774 image-based questions 🟡 | Human code-mixed VQA exists, but it is tiny and Indic. |
| **Nooralahzadeh & Sennrich**, AAAI 2023 (arXiv 2209.02982) ✅✅ | Improves cross-lingual VQA generalisation with a linguistic prior loss, sparse sub-networks and **code-mixing augmentation** ✅ | **Important for novelty:** code-mixing *augmentation* for VQA transfer is **not new**. Our contribution can't just be "add code-switched training data". |
| **Survey**: "Beyond Monolingual Assumptions" (arXiv 2510.07037) ✅ | Survey of code-switched NLP in the LLM era, across modalities ✅ | Notes the lack of large, diverse code-switching benchmarks 🟡. |
| **Small-VLM code-switching study** (arXiv 2612.03605) 🟡 | An interpretability study of Hindi–English code-switching in Qwen2-VL-2B, InternVL3-2B and PaliGemma-3B 🟡 | Very recent and adjacent. It confirms the topic is active, and that the space is **not** yet filled for African languages. |

### 3.4 Adaptation methods

| Work | Relevance |
|---|---|
| **LoRA** (Hu et al., ICLR 2022, arXiv 2106.09685) ⚪ and **QLoRA** (Dettmers et al., NeurIPS 2023, arXiv 2305.14314) ⚪ | Parameter-efficient fine-tuning; QLoRA makes 7B-scale tuning feasible on one 24–48 GB GPU. |
| **Romanian VQA with LoRA** (arXiv 2512.14926) ✅ | LoRA on LLaVA, Qwen2-VL and Llama 3.2 Vision for a single low-resource-ish language, with frozen vision encoders. Best Qwen2-VL variant +6 BERTScore F1 over base ✅. **Shows that "LoRA adapts a VLM to language X" alone is not a novel contribution.** |
| **mBLIP** (Geigle et al., arXiv 2307.06930) ✅ | Efficient multilingual VLM bootstrapping. Narrows the language gap on xGQA ✅ | A baseline idea for multilingual re-alignment. |
| **XMDETR** (Wang et al., CVPR-W 2023) ✅ | Argues translation is unreliable for low-resource languages, and adapts without translated data ✅ | Supports the **"Beyond Translation"** framing. |
| **Pangea** (Yue et al., ICLR 2025, arXiv 2410.16153) ✅ | Fully open multilingual multimodal LLM, 39 languages, 6M instructions (PangeaIns) ✅ | A strong multilingual baseline candidate. Whether isiZulu is among the 39 is **not confirmed**. |

---

## 4. Research gap

What exists:
- African multimodal QA **exists** (Afri-MCQA, ACL 2026), and it includes isiZulu. So **"the first African multilingual VQA system/benchmark" is not a defensible claim**, and we must not make it.
- Code-mixed VQA **exists** for Indic languages (MuCo-VQA, machine-generated), and code-mixing augmentation for VQA transfer **exists** (Nooralahzadeh & Sennrich).
- LoRA adaptation of VLMs to a new language **exists** (e.g. Romanian).

What I found **no evidence of** (searches of arXiv/ACL/NeurIPS listings; to be re-checked in the full literature review):

1. **G1: Human-validated code-switched VQA for any Nguni language.** Afri-MCQA covers monolingual isiZulu and English and **does not mention code-switching anywhere** (✅✅ full-text search). MuCo-VQA is synthetic and Indic.
2. **G2: Any VQA resource for Northern Ndebele (`nde`).** Neither Afri-MCQA, CVQA nor IrokoBench includes any Ndebele variety ✅✅.
3. **G3: A controlled analysis of *where* and *how much* switching affects VQA**, i.e. switch position (question word / object noun / verb / attribute) and proportion (CMI), with the image and meaning held constant.
4. **G4: Related-language multimodal transfer:** whether adapting a VLM on a better-resourced language (isiZulu) transfers to a closely related, near-zero-resource one (Northern Ndebele), and whether code-switched inputs behave differently from monolingual ones under that transfer.
5. **G5: Morphology-aware answer evaluation for Nguni VQA.** Exact match is brittle for agglutinative answers (e.g. *ubhasikidi* vs *ngobhasikidi*). Afri-MCQA used chrF++ 🟡. No VQA work I found validates an automatic metric against human judgements for Nguni answers.

---

## 5. Assessment of the proposed contribution

> *Proposed:* "A controlled evaluation framework and language-aware adaptation approach for improving code-switched VQA in isiZulu and isiNdebele."

**Verdict: the evaluation framework part is defensible. The adaptation part, as currently worded, is not novel enough.**

- ✅ **Controlled evaluation framework:** defensible, because no comparable human-validated, parallel, code-switching-controlled VQA benchmark for Nguni languages was found (G1–G3).
- ⚠️ **"Language-aware adaptation":** if this means LoRA fine-tuning on local-language or code-switched data, prior work already does this (Romanian LoRA VQA; code-mixing augmentation for xGQA). An examiner could fairly call it incremental.

### Recommended, more defensible contribution

**C1: ZuNde-CS-VQA, a controlled benchmark** (working name)
Parallel, human-validated questions for the same images under **five language conditions** (EN, ZU, ND, EN–ZU CS, EN–ND CS). CS variants are **systematically controlled** for switch position and proportion, with isiZulu and isiNdebele annotated, validated and reported **separately**. It is small but carefully built. This is the primary contribution.

**C2: Zulu-to-Ndebele multimodal transfer study** (addresses G4)
Adapt a VLM with isiZulu and EN–ZU code-switched data only, then evaluate **zero-shot on Northern Ndebele** and EN–ND code-switched questions, comparing against Ndebele few-shot adaptation. This answers a real, under-studied question for near-zero-resource languages. Its value doesn't depend on beating the state of the art.

**C3: A language-aware pipeline**, tested properly against the baselines rather than assumed to win
- (a) **Language and switch-point identification** (a token-level LID for EN/ZU/ND; a lexicon plus character n-gram classifier is feasible).
- (b) **Language-conditioned adaptation**: compare (i) a single shared LoRA adapter vs (ii) **language-routed adapters** (one per language, selected by the LID), vs (iii) composition-aware prompting. This is the actual "language-aware" element, and it's testable.
- (c) **Selective translation with a semantic-preservation check**: translate only the switched spans, or not at all, and back-translate or embed to check that meaning is preserved. Compared against full translate-test.
- (d) **Answer-language consistency check** (respond in the requested language; flag mismatches).

**C4: Metric validation** (addresses G5)
Correlate EM, token-F1, chrF++, a lemma/stem-normalised match and LLM-judge scores with **human correctness ratings** from native speakers, for each language. This is a small but publishable methodological finding.

**Wording to use:** "To our knowledge, and based on a systematic search of [databases] up to [date], no prior work has…". Never say "first" without that qualifier.

This refinement still covers all six of your research questions:

| RQ | Addressed by |
|---|---|
| RQ1 (EN vs ZU vs ND baseline) | C1 + zero-shot baselines (Models A/B) |
| RQ2 (effect of code-switching) | C1 CS conditions |
| RQ3 (position and proportion) | C1 controlled CS variants + regression on CMI/position |
| RQ4 (can adaptation help CS?) | C3 vs Models A–D |
| RQ5 (no English degradation) | English held-out set, before/after adaptation |
| RQ6 (generalisation) | Unseen-image test split, paraphrase split, ZU→ND transfer (C2) |

### Draft hypotheses (to formalise in Phase 2)

- **H1:** Zero-shot VQA accuracy is significantly lower for ZU and ND than for EN on the same images (paired test, p < 0.05).
- **H2:** EN–ZU/ND code-switched questions score between the monolingual EN and local-language scores.
- **H3:** Switching the **object noun** hurts more than switching the question word. Accuracy decreases as CMI increases.
- **H4:** Language-routed adaptation (C3b) beats both the base model and translate-test on CS questions.
- **H5:** Adaptation reduces English accuracy by no more than a pre-registered margin (e.g. 2 points; a non-inferiority test).
- **H6:** ZU-only adaptation improves ND performance over the base model (positive transfer), but less than ND-specific adaptation.

---

## 6. Data reality check

- **Pilot of 200–500 image–question pairs** is right for a **test set**, but **too small to train on**. Fine-tuning needs separate training data.
- **Recommended data strategy:**
  - **Gold (human-validated):** test and validation sets only. For example, 300 images × 1 core question × 5 conditions, plus about 2 CS position variants = **about 2,000 questions**. Images must be split so that no image appears in two splits.
  - **Silver (training only, clearly labelled):** English VQA questions on licensed images (e.g. a COCO-based subset; check the licence ⚪), machine-translated to isiZulu (NLLB supports `zul_Latn` ✅) **then spot-checked**, plus synthetic CS generated from a **human-validated bilingual lexicon** of visual nouns and verbs. Silver data is **never** used as evaluation ground truth, as your brief requires.
  - **Northern Ndebele:** no MT exists. Training data comes only from human annotators, or isn't used at all, which is what makes C2 (transfer) the natural design.
  - **External test:** the Afri-MCQA isiZulu subset (about 500 items, academic or non-commercial licence 🟡) as an out-of-distribution check.
- **Images:** prefer your own photos taken with consent, CC-licensed images, or COCO. Avoid identifiable faces unless consent is documented. Cultural relevance (local markets, clothing, transport) improves validity.
- **People:** at least **2 competent speakers per language**, so that inter-annotator agreement (Cohen's/Fleiss' κ) can be reported. Northern Ndebele annotators are the **highest-risk dependency**.
- **Ethics:** human annotators and photos of people almost certainly need **university ethics clearance** before collection begins.

**Statistics:** with paired questions, use McNemar's test (binary correctness) and paired bootstrap 95% confidence intervals (continuous metrics), with Holm–Bonferroni correction across comparisons. With about 300 items per condition, differences under roughly 8–10 points may not reach significance. **This must be stated as a limitation, or the test set enlarged.** A formal power analysis belongs in Phase 2.

---

## 7. Candidate pretrained VLMs (for Phase 3 selection)

Licences and language support must be read from each **official model card** in Phase 3. The table records what I could verify now.

| Model | Size | Licence (as found) | Multilingual notes | Fine-tuning | Role |
|---|---|---|---|---|---|
| **Qwen2.5-VL-7B-Instruct** | 7B | Apache-2.0 reported 🟡 (the **3B uses the restrictive Qwen Research Licence** ✅) | Strong general VQA. African-language support not documented | Mature LoRA/QLoRA tooling ⚪ | **Primary candidate** |
| **Qwen3-VL** (smaller dense sizes) | various | Apache-2.0 reported for the flagship 🟡 | Newer. Must verify small sizes and licence | ⚪ | Alternative to Qwen2.5-VL |
| **Gemma 3 (4B / 12B)** | 4–12B | Gemma Terms of Use (custom) 🟡 | Pretrained on 140+ languages 🟡, the broadest coverage, so likely the best zero-shot Zulu | Supported in HF/PEFT ⚪ | **Primary multilingual baseline** |
| **PaliGemma 2** | 3B+ | Gemma terms ⚪ | Designed for task fine-tuning ⚪ | Good for small GPUs ⚪ | Low-compute option |
| **Pangea-7B** | 7B | Open (verify) ✅/⚪ | 39 languages, culturally diverse data ✅. Zulu coverage unverified | Open training code ✅ | Multilingual-VLM baseline |
| **InternVL3 (2B/8B)** | 2–8B | Verify ⚪ | Used in CS-VLM study 🟡 | ⚪ | Optional |
| **Aya Vision (8B)** | 8B | Likely non-commercial ⚪ | 23 languages ✅, probably no Zulu ⚪ | ⚪ | Optional comparison |

**Translation component (Model C):** NLLB-200 (supports isiZulu ✅, **not Northern Ndebele** 🟡/⚪). That limitation is itself a finding: translate-test is **impossible** for Northern Ndebele without a pivot, so the "Beyond Translation" framing is empirically motivated.

**Recommendation:** shortlist **Qwen2.5-VL-7B** (or the Qwen3-VL equivalent) as the model to adapt and **Gemma 3 4B** as the second architecture. Make the final choice in Phase 3 from a **50-item zero-shot pilot** across EN/ZU, not from popularity.

---

## 8. Hardware and compute estimate

Rule-of-thumb figures ⚪, to be measured in Phase 3:

| Task | Approximate GPU memory | Example hardware |
|---|---|---|
| 7B VLM inference, bf16 | about 16–20 GB | L4 24 GB / A10 24 GB / A100 |
| 7B VLM inference, 4-bit | about 6–8 GB | T4 16 GB |
| QLoRA fine-tune 7B VLM | about 16–24 GB (batch 1–2, gradient accumulation) | L4/A10 24 GB (tight), A100 40 GB (comfortable) |
| LoRA fine-tune 3–4B VLM | about 12–16 GB | T4 16 GB (slow) |

- **Training budget:** a few thousand silver examples × 2–3 epochs × 5 configurations × 3 random seeds is roughly **30–80 GPU-hours** ⚪.
- **Options:** university HPC (best), **Kaggle** (free, weekly GPU quota ⚪), Colab Pro, or rented GPUs (RunPod, Lambda, Modal; check current prices).
- **Important limitation of *this* environment:** there is **no GPU here**, and huggingface.co is **unreachable**, so **I cannot download model weights or run any model in this workspace**. I can write and unit-test all code (with mocked or tiny models), but baseline experiments and fine-tuning must run on your GPU environment. Results will only be reported once they have actually been produced there.
- **Demo app deployment:** the web app needs GPU inference, e.g. a Hugging Face Space with GPU, Modal or RunPod serverless, or university hardware. A CPU-only fallback with a small model is possible but slow. This should be planned in Phase 3.

---

## 9. Proposed timeline (about 26 weeks; adjust to your programme)

| Weeks | Phase | Key outputs |
|---|---|---|
| 1–2 | P1–P2 | Literature review (full-text verified), proposal, hypotheses, power analysis, **ethics application submitted** |
| 3–4 | P3 | GPU access secured; 50-item zero-shot pilot; model chosen |
| 4–9 | P4 | Annotation tool; image collection; gold test/validation sets; agreement (κ) |
| 8–10 | P5–P6 | Baseline pipeline (Models A, B, C); baseline results on gold data |
| 10–14 | P7–P8 | Silver training data; LoRA (D); language-routed method (E); ablations with 3 seeds |
| 12–18 | P9–P11 | FastAPI backend; Next.js frontend; model integration; research dashboard from real results |
| 18–20 | P12 | Tests, Docker, deployment |
| 20–26 | P13 | Error analysis, dissertation writing, supervisor review |

Phases overlap. Annotation (P4) is the **critical path** and should start as soon as ethics clearance allows.

---

## 10. Risks and limitations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Too few competent Northern Ndebele annotators | **High** | **High** | Recruit early (university language departments, community networks); pay annotators; reduce ND scope if needed |
| Ethics approval delay | Medium | High | Apply in weeks 1–2; use non-identifiable images |
| No GPU access | Medium | High | Kaggle or HPC; fall back to a 3–4B model and QLoRA |
| Small test set leads to inconclusive statistics | High | Medium | Paired design, power analysis, report confidence intervals honestly |
| Silver MT data is poor quality | Medium | Medium | Spot-check; use only for training; compare against gold-only few-shot |
| Brittle answer metrics for agglutinative answers | High | Medium | Human ratings + metric validation (C4) |
| Licence restrictions (models, Afri-MCQA non-commercial) | Medium | Low (academic use) | Read official licences in P3; document them in the README |
| Novelty challenged by newly published work | Medium | Medium | Re-run the literature search before submission; contribution framed as controlled study and transfer, not "first" |
| Language-variety confusion (`nde` vs `nbl`) | Medium | High | Decide D1 now; tag every item with ISO 639-3 |

---

## 11. Phase 1 recommendation

| Criterion | Assessment |
|---|---|
| **Original enough?** | **Yes, with the refinement in §5.** The benchmark (C1), Zulu→Ndebele transfer (C2) and metric validation (C4) address gaps I found no prior work on. Plain "LoRA on local-language data" alone would **not** be sufficiently original. |
| **Technically feasible?** | **Yes**, provided (1) GPU access of about 24 GB or more, (2) at least 2 competent speakers each for isiZulu and isiNdebele, and (3) ethics clearance. The scope is realistic for one Master's student if the gold set stays around 300 images. |
| **Suitable for Master's level?** | **Yes.** It has a clear problem, testable hypotheses, a new human-validated resource, controlled experiments, honest baselines (including translate-test), and a working demo application. |

**Overall: proceed to Phase 2 with the refined contribution.** Training a new VLM from scratch is not appropriate; this is an **adaptation (PEFT) and evaluation** project, and should be described that way.

---

## 12. Decisions and inputs needed before Phase 2

1. **D1: Ndebele variety:** Northern (Zimbabwe, `nde`) or Southern (South Africa, `nbl`)?
2. **D2: Refined contribution:** approve C1–C4 (or tell me which parts to drop or change).
3. **D3: Annotators:** how many isiZulu and isiNdebele speakers can you realistically involve, and are any linguistically trained?
4. **D4: Compute:** do you have university HPC or GPU access, or a budget for cloud GPUs?
5. **D5: Institution constraints:** submission deadline, required dissertation template or length, ethics procedure, and whether your supervisor has approved the topic.
6. **D6: Repository:** create an empty GitHub repository (e.g. `afrovision`) and give the Claude GitHub app access to it, so that every later phase is committed there.
7. **D7: Full-text verification:** because I couldn't open the papers here, please download and skim **Afri-MCQA, CVQA, IrokoBench and Nooralahzadeh & Sennrich**, specifically their language tables and code-switching content. Alternatively, allow arxiv.org and huggingface.co in this environment's network settings so I can check them myself.

---

## References (Phase 1, with verification status)

1. Tonja, A. L. et al. (2026). *Afri-MCQA: Multimodal Cultural Question Answering for African Languages.* ACL 2026. arXiv:2601.05699. Dataset: huggingface.co/datasets/Atnafu/Afri-MCQA (CC BY-NC 4.0). ✅✅
2. Adelani, D. I. et al. (2025). *IrokoBench: A New Benchmark for African Languages in the Age of Large Language Models.* NAACL 2025, pp. 2732–2757. arXiv:2406.03368. ✅✅
3. Ojo, J., Ogundepo, O., Oladipo, A., Ogueji, K., Lin, J., Stenetorp, P., Adelani, D. I. (2025). *AfroBench: How Good are Large Language Models on African Languages?* Findings of ACL 2025. arXiv:2311.07978. ✅
4. Romero, D. et al. (2024). *CVQA: Culturally-diverse Multilingual Visual Question Answering Benchmark.* NeurIPS 2024 Datasets & Benchmarks. arXiv:2406.05967. Dataset: huggingface.co/datasets/afaji/cvqa. ✅✅
5. Khan, H. R., Gupta, D., Ekbal, A. (2021). *Towards Developing a Multilingual and Code-Mixed Visual Question Answering System by Knowledge Distillation.* Findings of EMNLP 2021. arXiv:2109.04653. ✅
6. Nooralahzadeh, F., Sennrich, R. (2023). *Improving the Cross-Lingual Generalisation in Visual Question Answering.* AAAI 2023. arXiv:2209.02982. ✅✅
7. Li, Y. et al. (2023). *Evaluating Object Hallucination in Large Vision-Language Models.* EMNLP 2023, pp. 292–305. doi:10.18653/v1/2023.emnlp-main.20. ✅
8. van der Westhuizen, E., Niesler, T. (2018). *A First South African Corpus of Multilingual Code-switched Soap Opera Speech.* LREC 2018 (L18-1451). ✅ (exact title ⚪)
9. Gaustad, T. et al. (2022). *Linguistically annotated dataset for four official South African languages with a conjunctive orthography: IsiNdebele, isiXhosa, isiZulu, and Siswati.* Data in Brief. doi:10.1016/j.dib.2022.107994. ✅
10. Palen-Michel, C., Kim, J., Lignos, C. (2022). *Multilingual Open Text Release 1: Public Domain News in 44 Languages.* LREC 2022. arXiv:2201.05609. ✅ (authors/venue ⚪)
11. Yue, X. et al. (2025). *Pangea: A Fully Open Multilingual Multimodal LLM for 39 Languages.* ICLR 2025. arXiv:2410.16153. ✅
12. Geigle, G. et al. (2023). *mBLIP: Efficient Bootstrapping of Multilingual Vision-LLMs.* arXiv:2307.06930. ✅ (authors ⚪)
13. Wang et al. (2023). *Adapting Grounded Visual Question Answering Models to Low Resource Languages.* CVPR Workshops (MULA) 2023. ✅
14. *Parameter-Efficient Multimodal Instruction Tuning for Romanian Vision–Language Models.* arXiv:2512.14926. ✅ (authors ⚪)
15. *Beyond Monolingual Assumptions: A Survey of Code-Switched NLP in the Era of Large Language Models across Modalities.* arXiv:2510.07037. ✅
16. *Where Language Lives: Investigating Code-Switching Across Modalities in Small Vision-Language Models.* arXiv:2612.03605. 🟡
17. NLLB Team (2024). *Scaling neural machine translation to 200 languages.* Nature. doi:10.1038/s41586-024-07335-x. ✅
18. Hu, E. J. et al. (2022). *LoRA: Low-Rank Adaptation of Large Language Models.* ICLR 2022. arXiv:2106.09685. ⚪
19. Dettmers, T. et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* NeurIPS 2023. arXiv:2305.14314. ⚪
20. Pfeiffer, J. et al. (2022). *xGQA: Cross-Lingual Visual Question Answering.* Findings of ACL 2022. ⚪
21. Changpinyo, S. et al. (2023). *MaXM: Towards Multilingual Visual Question Answering.* Findings of EMNLP 2023. ⚪
22. Das, A., Gambäck, B. (2014). *Identifying Languages at the Word Level in Code-Mixed Indian Social Media Text* (Code-Mixing Index). ⚪

---

## 13. Decisions recorded (14 Dec 2026)

| # | Decision |
|---|---|
| D1 | **Northern Ndebele (Zimbabwe, `nde`)** is the target variety. Reason: no VQA dataset exists for **either** Ndebele variety (✅✅ checked in Afri-MCQA, CVQA and IrokoBench), so data availability doesn't separate them. Northern Ndebele gives the stronger research contribution (zero-resource; isiZulu→Ndebele transfer, C2) and matches the student's Zimbabwean annotator network. **Fallback:** if Northern Ndebele annotators can't be recruited by the end of Phase 4 planning, switch to Southern Ndebele (`nbl`) and re-scope C2. Every data item is tagged with an ISO 639-3 code (`eng`, `zul`, `nde`). |
| D2 | Refined contribution **C1–C4 approved**. |
| D3 | Student will try to recruit **3 annotators** (not yet confirmed; whether this means 3 in total or 3 per language, and the language split, still to be confirmed). The annotation design in Phase 2 must be valid for this number. |
| D4 | Compute: **Google Colab** first (development, zero-shot pilot, small LoRA runs), then a **rented GPU server** for the full experiments once the pipeline works. Code must therefore run in a notebook **and** as plain scripts with identical configs. |
| D5 | No hard deadline. Quality over speed. Ethics procedure to be confirmed with the institution. |
| D6 | GitHub repository: `KelvinM9187/afrovision`. |
| D7 | Network access to arxiv.org, huggingface.co and aclanthology.org enabled (personal "afrovision" environment). Key facts re-verified (§0). |
