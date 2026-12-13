# transformers-from-scratch-pytorch
From-scratch PyTorch implementations of BPE Tokenizers, Self-Attention, and Decoder-Only Transformers (GPT)
# Transformers From Scratch in PyTorch

From-scratch PyTorch implementations of core Large Language Model components, built without high-level wrapper libraries (`transformers`) to study tensor mechanics, attention scaling, and training dynamics.

## Repository Structure
- `01_bigram_baseline/` — Character-level bigram language model baseline
- `02_self_attention/` — Scaled dot-product & multi-head causal self-attention
- `03_gpt_architecture/` — Full decoder-only Transformer (LayerNorm, residual connections, AdamW)
- `04_bpe_tokenizer/` — Byte-Pair Encoding tokenizer trained from scratch

## Experiment Log & Benchmarks

| Model Stage | Parameters | Context Length | Val Cross-Entropy Loss | Hardware |
| :--- | :--- | :--- | :--- | :--- |
| Bigram Baseline | ~4.2K | 8 | *In Progress* | T4 GPU |
| Single-Head Self-Attention | ~35K | 32 | *Planned* | T4 GPU |
| Multi-Head GPT (4 Layers) | ~0.8M | 128 | *Planned* | T4 GPU |

## Setup & Reproduction
```bash
git clone https://github.com
cd transformers-from-scratch-pytorch
pip install torch numpy matplotlib
```
