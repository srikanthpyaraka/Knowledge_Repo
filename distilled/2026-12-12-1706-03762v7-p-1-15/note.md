---
title: "1706.03762v7 (p.1-15)"
url: "https://arxiv.org/pdf/1706.03762"
author: ""
published: ""
source_type: "arxiv-pdf"
captured: "2026-12-12"
signal_score: 98
verdict: "Direct"
stack: [Transformer, Google Brain, Google Research, Tensor2Tensor, WMT 2014 English-to-German, WMT 2014 English-to-French, P100 GPUs, PyTorch, TensorFlow]
tags: [Transformer, Self-Attention, Neural Machine Translation, Deep Learning Architecture, Attention Is All You Need]
why_saved: ""
tokens_used: 0
asset_count: 0
---

## Core Claim
The Transformer is a sequence transduction model architecture based solely on attention mechanisms, entirely dispensing with recurrence and convolutions, achieving superior parallelizability, lower training costs, and state-of-the-art translation quality.

## Architecture & Workflow Mechanics
1. Input sequences are mapped to continuous representations using learned embeddings and positional encodings of dimension d_model = 512.
2. The encoder consists of a stack of N = 6 identical layers, each containing a multi-head self-attention sub-layer followed by a position-wise fully connected feed-forward network, with residual connections and layer normalization around each sub-layer.
3. The decoder consists of a stack of N = 6 identical layers, adding a third sub-layer that performs multi-head attention over the output of the encoder stack, along with masked self-attention to prevent subsequent position leakage.
4. Scaled dot-product attention computes compatibility between queries (Q), keys (K), and values (V) using matrix multiplication scaled by 1/sqrt(d_k).
5. Multi-head attention projects queries, keys, and values h times into lower dimensions, runs attention in parallel, concatenates the heads, and projects through W^O.

## Hard Evidence & Benchmarks
- Achieved 28.4 BLEU on the WMT 2014 English-to-German translation task, improving over existing best results by over 2 BLEU.
- Established a new single-model state-of-the-art BLEU score of 41.8 on the WMT 2014 English-to-French translation task after training for 3.5 days on eight GPUs.
- Model uses N = 6 encoder and decoder layers with d_model = 512 and h = 8 parallel attention heads.

## Trade-Offs & Limitations
- For large values of d_k, unscaled dot products grow large in magnitude, pushing the softmax function into regions with extremely small gradients.
- Averaging attention-weighted positions reduces effective resolution, which must be counteracted by Multi-Head Attention.
- Sequential auto-regressive generation in the decoder remains required step-by-step.

## Key Snippets, Commands & Tables
```
Attention(Q, K, V) = softmax((QK^T) / sqrt(d_k)) V
```

```
MultiHead(Q, K, V) = Concat(head_1, ..., head_h) W^O
```

```
head_i = Attention(Q W_i^Q, K W_i^K, V W_i^V)
```

## Thread Counter-Arguments
- Recurrent neural networks factor computation along symbol positions, but their inherently sequential nature precludes parallelization within training examples.
- Convolutional models like ConvS2S and ByteNet require linear or logarithmic operations to relate signals from two arbitrary positions, making distant dependencies harder to learn compared to the constant number of operations in the Transformer.

## Actionable Takeaways
- [ ] Replace sequence-aligned recurrent and convolutional blocks with pure self-attention layers to massively increase training parallelization.
- [ ] Always apply the scaling factor 1/sqrt(d_k) to dot-product attention mechanisms to prevent gradient vanishing issues in softmax for larger key dimensions.
- [ ] Utilize multi-head projections to allow the model to jointly attend to information from different representation subspaces.

## Connected Concepts
[[Transformer]] [[Google Brain]] [[Google Research]] [[Tensor2Tensor]] [[WMT 2014 English-to-German]] [[WMT 2014 English-to-French]] [[P100 GPUs]] [[PyTorch]] [[TensorFlow]]
