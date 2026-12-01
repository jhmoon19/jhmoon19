## Jinhyun Moon (문진현)

**Linguist at heart, engineer by grit.** 문장과 수식을 함께 읽는 NLP 엔지니어

I studied linguistics, cognitive science and computer science at Korea University, and completed
an MSc in Speech and Language Processing at the University of Edinburgh with Distinction (2026).
My work focuses on finding where language models fail on linguistic structure, such as a
negation that reverses a sentence's meaning, and on fixing these failures through data and
training.

### Making language models more robust

- **[epistemic-shift-distillation](https://github.com/jhmoon19/epistemic-shift-distillation)** · MSc dissertation  
  Text classifiers that hold up on negation, conditionals and epistemic modality: LLM-generated
  counterfactual data and pairwise distillation from Llama-3.3-70B into NeoBERT. SST-5 macro-F1
  22.3 → 40.9 with 8 labels per class.
- **[grpo-reward-hacking](https://github.com/jhmoon19/grpo-reward-hacking)**  
  Small-model GRPO (Qwen2.5-0.5B, GSM8K) that learned the answer format instead of the maths:
  diagnosed from the training signal, then fixed by redesigning the reward and the update.
  Dev accuracy 39.5 → 47.5%.
- **[rag-noise-robustness](https://github.com/jhmoon19/rag-noise-robustness)**  
  Why retrieval makes small models worse on MMLU biology, separated with positive and negative
  controls; a RAG + no-context ensemble cuts negative flips by 2–4× (Qwen2.5 0.5B–3B).

### Experience

- **Language Engineer**, NCSoft (2022): multilingual parallel corpora for machine translation
- **Machine Learning Data Constructor**, KISTI (2020–21): Q&A and semantic tagging data from
  scientific papers

answlsgus@gmail.com · [LinkedIn](https://www.linkedin.com/in/jinhyun-moon)
