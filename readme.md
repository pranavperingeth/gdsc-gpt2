# Advanced Task – Transformer Architecture (GPT-2)

This repository demonstrates an in-depth understanding of the Transformer architecture as introduced in the paper **“Attention Is All You Need”**, with a focus on **GPT-2**, a decoder-only Transformer model.

The work emphasizes conceptual clarity, control flow understanding, and modular implementation of key Transformer components.

---

## 📌 Task Overview

The objectives of this task were to:
1. Understand how Transformers work internally.
2. Analyze the control flow of **GPT-2 (decoder-only Transformer)**.
3. Implement key Transformer components as independent functional modules.

---

## 📊 GPT-2 Control Flow Diagram

A hand-drawn control flow diagram of GPT-2 is provided, illustrating:
- Input token processing
- Token embeddings and positional encodings
- Stacked decoder blocks
- Masked self-attention mechanism
- Feed-forward networks
- Autoregressive text generation loop

The diagram clearly highlights that GPT-2 does **not** use an encoder and relies entirely on masked self-attention for causal text generation.

---

## 🧠 Implemented Modules

### 1. Positional Encoding
- Implemented sinusoidal positional encoding as described in the Transformer paper.
- Injects sequence order information into token embeddings.
- Implemented as an independent PyTorch module.

### 2. Multi-Head Attention
- Implemented scaled dot-product multi-head self-attention.
- Includes Query, Key, and Value projections.
- Supports parallel attention over multiple representation subspaces.
- Implemented as an independent PyTorch module.

---

## 🛠 Technologies Used
- Python
- PyTorch
- Mathematical operations based on the original Transformer paper

---

## 📁 Repository Structure