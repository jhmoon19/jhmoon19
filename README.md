## Jinhyun Moon (문진현)

**Linguist at heart, engineer by grit.** 문장과 수식을 함께 읽는 NLP 엔지니어

I studied linguistics, cognitive science and computer science at Korea University, then an MSc
in Speech and Language Processing at the University of Edinburgh (Distinction, 2026). I look for
the places where language models break on language, such as a single *not* that flips a
sentence, and fix them in the data and in training.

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

### Also

- [TorchCode](https://github.com/jhmoon19/TorchCode): PyTorch building blocks (normalisation layers,
  activations, losses, initialisation, conv2d) implemented from their definitions
- [formant-vowel-synthesis](https://github.com/jhmoon19/formant-vowel-synthesis): source–filter
  synthesis of a vowel in NumPy, from an undergraduate phonetics course

Before the MSc: Language Engineer at NCSoft (2022, parallel corpora for machine translation) and
ML training data construction at KISTI (2020–21).

answlsgus@gmail.com · [LinkedIn](https://www.linkedin.com/in/jinhyun-moon)
