# Occupational Automation Index (OAI)

[![arXiv](https://img.shields.io/badge/arXiv-2604.04464-B31B1B.svg)](https://arxiv.org/abs/2604.04464)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Official code repository for the paper: **"Bounded by Risk, Not Capability: Quantifying AI Occupational Substitution Rates via a Tech-Risk Dual-Factor Model"**.

This repository contains the complete analytical pipeline—from O*NET database relational mapping and LLM multi-agent scoring, to our expert-validated `Tech-Risk Dual-Factor Matrix`—allowing researchers to seamlessly reproduce the **Occupational Automation Index (OAI)** for all 923 U.S. occupations.

---

## 📌 Core Methodology

Existing task-based evaluations predominantly measure theoretical "exposure" to AI capabilities, ignoring critical real-world frictions. This project introduces a **Tech-Risk Dual-Factor Model** by:
1. Deconstructing 923 global occupations into **2,087 Detailed Work Activities (DWAs)**.
2. Utilizing an LLM Ensemble to assess technical constraints alongside a rigorous physical/compliance **Risk Penalty**.
3. Applying a Human-in-the-Loop (HITL) expert validation process to surface the profound "Cognitive Gap" between machine algorithms and human professional liability.
4. Aggregating indices bottom-up to calculate macro-economic automation probability scores ($OAI$).

---

## 🛠️ Repository Structure

- `OAI_Reproduction.ipynb` : **The Master Notebook**. All code has been refactored into this single sequential Jupyter Notebook for absolute transparency and one-click reproducibility.
- `data/` : Contains the raw structural SQL mappings, extracted O*NET hierarchical forests, the pre-computed AI aggregated scores, and the anonymized Human Expert validation matrix.
- `data/output_11_Occupation_Automation_Index.csv` : **(Final Result)** The final calculated $OAI$ macro scores for all 923 occupations.

---

## 🚀 Quick Start / Reproducibility Guide

We have optimized the codebase so you do not need to deal with multi-day web scraper infrastructure or LLM API rate limits. 

1. **Clone the repository** and ensure you have `pandas`, `numpy`, `scipy`, `matplotlib`, and `seaborn` installed.
2. **Open `OAI_Reproduction.ipynb`** in Jupyter Notebook or VS Code.

> [!TIP]
> **To Save Time:** Rebuilding the entire relational SQLite database from raw txt dumps (Phase 1) is time-consuming. Because this repository already bundles the fully populated `data/` framework, **you can safely skip Phase 1 and Phase 2**. 
> 
> Simply scroll down to **Phase 3: Step 04 (Merge Individual LLM Scores)** and run all cells sequentially from there to instantly reproduce our calculations, statistical tests, and PDF academic charts. 

If you wish to audit the structural foundation or run your own LLM inferences, simply delete the files in `data/` and uncomment the bypass checks in the Phase 1 and 2 cells. The code is structured to handle everything automatically.

---

## 📊 Outputs & Figures

Upon running the notebook, the repository will automatically generate the exact data matrices and figures used in the manuscript, including:
- **Fig 1** (`fig1_tech_risk_heatmap.pdf`): Tech-Risk Dual-Factor Topology Matrix.
- **Fig 2** (`fig2_oai_distribution.pdf`): Macroeconomic Distribution Kernel Density Map.
- **Fig 3** (`fig3_dwa_bubble_plot.pdf`): Distribution of 2,087 DWAs across dimensions.
- **Fig 4** (`fig4_cognitive_gap.pdf`): The Cognitive Gap (Human validation vs Machine baseline).
- **Output 11/13**: The baseline $OAI$ results and regulatory robustness checks.

---

## 📝 Citation

If you use our dataset or code, please cite the paper:

```bibtex
@misc{OAI2026,
      title={Bounded by Risk, Not Capability: Quantifying AI Occupational Substitution Rates via a Tech-Risk Dual-Factor Model}, 
      author={Author Names},
      year={2026},
      eprint={2604.04464},
      archivePrefix={arXiv},
      primaryClass={econ.GN}
}
```
