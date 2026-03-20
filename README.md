# EGFL-Based Smart Contract Vulnerability Detection 🛡️⛓️

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🚀 Overview

**EGFL (Enhanced Graph Feature Learning)** is an advanced vulnerability detection framework designed for the Ethereum ecosystem. Unlike traditional tools that rely on manual pattern matching, this project utilizes a dual-branch deep learning architecture to analyze **EVM Bytecode**.

By transforming bytecode into **Control Flow Graphs (CFGs)**, the model captures both the linear execution flow (sequential) and the complex branching logic (structural). This implementation further integrates a **Semantic Augmentation Layer** to identify high-level design flaws that evade standard opcode-based detection.

### 📊 Performance Highlights (Held-out Test Set)
Our model achieves state-of-the-art results through fused representation learning:
| Metric | Value |
| :--- | :--- |
| **Accuracy** | **99.82%** |
| **Precision** | **99.87%** |
| **Recall** | **99.94%** |
| **F1-Score** | **0.999** |
| **AUC** | **1.0** |

---

## 🏗️ Technical Architecture

The framework utilizes a multi-stage pipeline to transform raw Solidity code into a security classification:

### 1. Preprocessing & CFG Generation
* **Compilation:** Solidity files (.sol) are compiled via `solc-select` to generate uniform EVM bytecode.
* **Graph Construction:** A custom parser converts bytecode into basic blocks. Edges are established via control-flow analysis, and the graph is ordered using **Breadth-First Search (BFS)** to align with semantic execution.

### 2. Dual-Branch Feature Extraction
* **Global Sequential Branch:** Employs a **1D Convolutional Layer** (feature-aware module) to filter noise, followed by **Multi-Head Self-Attention** (8 heads) to capture long-range dependencies across distant code regions.
* **Local Structural Branch:** Utilizes a **2-layer Graph Convolutional Network (GCN)** with ReLU activation and batch normalization to propagate context through connected blocks.

### 3. Semantic Augmentation & Fusion
* **Semantic Layer:** Analyzes variable dependencies and invariant deviations (e.g., oracle-reliance or storage access patterns).
* **Attention-Based Fusion:** Merges global ($F_{global}$) and local ($F_{local}$) features using a learned attention coefficient ($\alpha$):
    $$F_{enh} = \alpha \cdot F_{global} + (1 - \alpha) \cdot F_{local}$$
* **Classifier:** A Multi-Layer Perceptron (MLP) with Sigmoid activation for final vulnerability classification.

---

## 🔍 Vulnerabilities Covered

The model is highly effective against the "Big Six" smart contract exploits:
1.  **Reentrancy:** Detecting recursive call patterns before balance updates.
2.  **Integer Overflow/Underflow:** Identifying arithmetic operations lacking proper range checks.
3.  **Timestamp/Block Dependence:** Spotting logic that relies on manipulatable on-chain values.
4.  **Delegatecall:** Flagging dangerous context-sharing between contracts.
5.  **Unchecked External Calls:** Highlighting failed call returns that aren't handled.
6.  **Logic-Level Design Flaws:** Identifying unreachable states or missing guard conditions.

---

## 🛠️ Project Structure

```text
EGFL/
├── EGFL_colab.ipynb      # Core Implementation (PyTorch & Word2Vec)
├── design_report.pdf     # Full Research Report & Methodology
├── colab_code.pdf        # Detailed code logs and execution traces
├── Poster_Format.pdf     # Project Visualization
├── ppt_design.pdf        # Technical Presentation
└── README.md             # Project Documentation
