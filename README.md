# ml-study-notes

> Working notes, derivations, and from-scratch implementations for ML concepts I'm actively learning — focused on the math and code behind modern CV/ML systems.

This is a **living document** — updated as I work through papers, courses, and projects. Not a polished textbook, but honest working notes with the rough edges left in.

---

## Structure

```
notebooks/
├── 01_linear_algebra_for_ml.ipynb    — SVD, eigendecomposition, attention as matrix ops
├── 02_attention_mechanism.ipynb      — Bahdanau → scaled dot-product → multi-head
└── 03_convolutions_and_cnns.ipynb   — dilated conv, separable conv, ResNet, init

paper-notes/
├── TEMPLATE.md                       — reusable paper reading template
├── unet_2015.md                      — Ronneberger et al. (2015)
└── [more notes added as I read]
```

---

## Notebooks

### 01 — Linear Algebra for ML
The linear algebra that actually matters for understanding modern ML — not a survey, just the pieces I keep needing.

| Topic | Key idea |
|-------|----------|
| Dot product / cosine sim | Foundation of attention, embedding similarity |
| Matrix mult as transformation | Every linear layer, geometric intuition |
| PCA / eigendecomposition | Dimensionality reduction, covariance geometry |
| SVD | Low-rank approximation, LoRA connection |
| Attention as matrix ops | $QK^\top / \sqrt{d_k}$ visualized |

### 02 — Attention Mechanism
From Bahdanau's original additive attention (2015) to scaled dot-product and multi-head attention (Vaswani 2017). Each implemented from scratch.

Key implementations:
- `BahdanauAttention` — additive attention with learned compatibility
- `scaled_dot_product_attention` — with optional causal mask
- `MultiHeadAttention` — full implementation with $h$ parallel heads
- Complexity analysis and Flash Attention intuition

### 03 — Convolutions and CNNs
The toolkit behind everything from VGG to modern detection heads.

Key implementations:
- Visualizing classic kernels (Sobel, Laplacian, Gaussian) 
- Receptive field calculator
- `DepthwiseSeparableConv` (MobileNet)
- `ResidualBlock` with gradient flow visualization
- Weight initialization comparison (Kaiming vs Xavier vs random)

---

## Paper Notes

Each paper gets a note using the `TEMPLATE.md` format:
- One-line summary
- Problem + motivation
- Key idea and equations
- Experiment results
- Strengths/weaknesses
- Personal takeaways
- Follow-up papers

Current notes: [U-Net 2015](paper-notes/unet_2015.md)

---

## What I'm Reading Next

- [ ] Attention Is All You Need (Vaswani 2017) — full Transformer
- [ ] ViT (Dosovitskiy 2020) — Vision Transformer
- [ ] nnU-Net (Isensee 2021) — automated segmentation
- [ ] Flash Attention (Dao 2022) — IO-aware attention
- [ ] LoRA (Hu 2022) — low-rank fine-tuning

---

## Resources I've found most useful

**Books:**
- Gilbert Strang, *Introduction to Linear Algebra* — the best linear algebra book for ML
- Goodfellow et al., *Deep Learning* — free online, chapters 2–9 cover the math foundations

**Courses:**
- 3Blue1Brown *Essence of Linear Algebra* — best geometric intuition
- Andrej Karpathy *Neural Networks: Zero to Hero* — actually building everything from scratch
- Stanford CS231n — the CV course with excellent lecture notes

**Papers (foundational):**
- [He et al. 2016 — ResNet](https://arxiv.org/abs/1512.03385)
- [Vaswani et al. 2017 — Transformer](https://arxiv.org/abs/1706.03762)
- [Ronneberger et al. 2015 — U-Net](https://arxiv.org/abs/1505.04597)
