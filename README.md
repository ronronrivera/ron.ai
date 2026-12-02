# ron.ai

A GPT-style language model built from scratch in PyTorch: tokenizer, transformer, training and cloud deployment.

The goal of this project is to learn by building every piece myself instead of importing a ready-made model. It's a small model (tens of millions of parameters), trained on Google Colab, but it uses the same building blocks as large production LLMs.

---

## Tech stack

| Purpose | Tool |
|---|---|
| Language | Python |
| Deep learning | PyTorch |
| Compute | Google Colab (T4 GPU) |
| Datasets | Hugging Face `datasets`: TinyStories, FineWeb-Edu |
| Tokenization | Custom BPE, `tiktoken` / HF `tokenizers` |
| Experiment tracking | Weights & Biases |
| Serving | FastAPI, Hugging Face Spaces |

---


- Andrej Karpathy's [nanoGPT](https://github.com/karpathy/nanoGPT) and "Let's build GPT" lecture
- *Attention Is All You Need* (Vaswani et al., 2017)
- [TinyStories](https://huggingface.co/datasets/roneneldan/TinyStories) and [FineWeb-Edu](https://huggingface.co/datasets/HuggingFaceF
