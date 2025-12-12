# SciML_Final_PJT: DeepONet for Timoshenko Beam Equations

**Course:** Scientific Machine Learning (CE397)  
**Author:** Do Namgoong  
**Date:** December 2025

This repository contains the final project code for the Scientific Machine Learning course. The project focuses on solving the **Timoshenko Beam forward problem** using **DeepONet** (Deep Operator Network), expanding upon previous research on PINNs.

## 📌 Project Overview

The objective of this project is to learn the solution operator mapping an external forcing term $g(x,t)$ to the beam's rotation $\theta(x,t)$ and transverse displacement $w(x,t)$.

We conducted a comparative study to analyze the impact of **Physics-Informed Loss** and **Input/Output Normalization** on model performance and generalization.

### Governing Equations
The motion of the Timoshenko beam is governed by the following coupled PDEs:

$$
\alpha \theta_{tt} - \theta_{xx} + (\theta - w_x) = 0
$$

$$
w_{tt} + (\theta_x - w_{xx}) = g(x,t)
$$

Where:
* $\theta(x,t)$: Rotation angle
* $w(x,t)$: Transverse displacement
* $g(x,t)$: External forcing term
* Domain: $L=\pi$, $T=1.0$, $\alpha=1.0$

---

## 🧪 Experimental Design

We designed four different model configurations to evaluate the trade-offs between data-driven learning vs. physics-informed learning, and the effect of normalization.

### 1. Data Generation
* **Input Load ($g$):** Generated using **Gaussian Random Fields (GRF)** by superposing 10 sine waves with random spatiotemporal frequencies and phases.
* **Ground Truth:** Solved using the **Finite Difference Method (FDM)**.
* **Dataset Size:** 2,000 samples (Train: 1,600 / Val: 200 / Test: 200).
* **Resolution:** $25 \times 25$ grid ($N_x=25, N_t=25$).

### 2. Model Configurations

| Variant | Normalization | Physics Loss | Description |
| :--- | :---: | :---: | :--- |
| **Standard (Norm)** | ✅ | ❌ | Data-driven only with normalized inputs/outputs (0-1). |
| **Standard (No Norm)**| ❌ | ❌ | Data-driven only with raw physical scales. |
| **PI (Norm)** | ✅ | ✅ | Hybrid learning (Data + PDE) with normalized inputs. |
| **PI (No Norm)** | ❌ | ✅ | Hybrid learning (Data + PDE) with raw physical scales. |

---

## 📊 Key Results & Analysis

| Model Variant | Test MSE (Generalization) | Analytical MSE ($w$) |
| :--- | :--- | :--- |
| **Standard (Norm)** | $5.28 \times 10^{-4}$ | **$1.98 \times 10^{-3}$ (Best)** |
| **Standard (No Norm)**| $9.59 \times 10^{-4}$ | $1.09 \times 10^{-2}$ |
| **PI (Norm)** | $1.26 \times 10^{-3}$ | $4.97 \times 10^{-3}$ |
| **PI (No Norm)** | **$3.76 \times 10^{-4}$ (Best)**| $9.45 \times 10^{-3}$ |

### 💡 Key Findings
1.  **Generalization:** The **PI-DeepONet (No Norm)** achieved the best performance on the random test set, demonstrating that physics constraints help generalize to unseen load patterns.
2.  **Normalization Effect:** For purely data-driven models (Standard), **normalization is essential**. The `Standard (Norm)` model significantly outperformed its unnormalized counterpart by creating a smoother optimization landscape.
3.  **Optimization Trade-offs:** The `PI (Norm)` model showed degraded performance. This suggests that applying the chain rule to rescale derivatives from a normalized space to the physical domain may introduce numerical instability or gradient balancing issues between data and physics losses.
4.  **Exact Solution:** In the data-rich regime (2,000 samples), the `Standard (Norm)` model approximated the smooth analytical solution most precisely, as it was free from the optimization constraints imposed by the PDE residuals.

---

## 📂 Repository Structure

* `Standard_DeepONet_NormO_25by25_final.ipynb`: Standard DeepONet with Normalization.
* `Standard_DeepONet_NormX_25by25_final.ipynb`: Standard DeepONet without Normalization.
* `PI_DeepONet_NormO_25by25_final.ipynb`: Physics-Informed DeepONet with Normalization.
* `PI_DeepONet_NormX_25by25_final.ipynb`: Physics-Informed DeepONet without Normalization.
* `Final_Report_DN.pdf`: Detailed project report and analysis.

---

## 📚 References
* Kapoor, T., et al. (2023). "Physics-Informed Neural Networks for Solving Forward and Inverse Problems in Complex Beam Systems." *IEEE Transactions on Neural Networks and Learning Systems*.
* Lu, L., et al. (2021). "Learning nonlinear operators via DeepONet based on the universal approximation theorem of operators." *Nature Machine Intelligence*.
