# EGFL-Based Smart Contract Vulnerability Detection 🛡️⛓️

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🚀 Overview

**EGFL (Enhanced Graph Feature Learning)** is a high-performance vulnerability detection framework for smart contracts. [cite_start]By transforming Solidity bytecode into **Control Flow Graphs (CFGs)**, the model leverages a dual-branch architecture to capture both **long-range sequential dependencies** and **local structural features**[cite: 9, 135]. 

[cite_start]This implementation extends the core EGFL concept with a **Semantic Augmentation Layer**, allowing it to detect not just opcode patterns but also deeper logic-level design flaws like reentrancy and unchecked external calls[cite: 139, 246].

### Key Performance Metrics (Test Set)
* [cite_start]**Accuracy:** 99.82% [cite: 342]
* [cite_start]**Precision:** 99.87% [cite: 343]
* [cite_start]**Recall:** 99.94% [cite: 344]
* [cite_start]**F1-Score:** 0.999 [cite: 345]

---

## 🏗️ Architecture

The framework processes smart contracts through a multi-stage pipeline:

1.  [cite_start]**Bytecode Extraction:** Solidity source files are compiled using `solc-select` into EVM bytecode[cite: 145].
2.  [cite_start]**CFG Generation:** Bytecode is parsed into basic blocks and transformed into a Control Flow Graph[cite: 153, 158].
3.  [cite_start]**Word2Vec Embedding:** Instructions are converted into 256-dimensional vector representations[cite: 161, 163].
4.  **Dual-Branch Learning:**
    * [cite_start]**Sequential Branch:** Uses 1D CNNs and Multi-Head Self-Attention for long-range global dependencies[cite: 174, 175].
    * [cite_start]**Graph Branch:** Uses a 2-layer Graph Convolutional Network (GCN) for local structural context[cite: 211].
5.  [cite_start]**Attention-Based Fusion:** Integrates features using a learned attention coefficient ($\alpha$) before classification via MLP[cite: 213, 214].


---

## 🛠️ Project Structure

```text
EGFL/
├── EGFL_colab.ipynb      # Main execution notebook (PyTorch implementation)
├── design_report.pdf     # Technical documentation and methodology
├── colab_code.pdf        # Code snippets and logs
├── Poster_Format.pdf     # Visual project summary
├── ppt_design.pdf        # Presentation slides
└── README.md             # This file