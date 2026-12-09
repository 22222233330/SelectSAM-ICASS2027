# Sensitivity Analysis on EMA Decay Coefficient ($\gamma$)

To evaluate the robustness of **SelectSAM** with respect to the smoothing timescale of the alignment baseline, we conduct a sensitivity analysis on **CIFAR-100 (ResNet-18)** across four values of the EMA decay coefficient $\gamma \in \{0.5, 0.9, 0.99, 0.999\}$.

## 1. Quantitative Results

| EMA Decay Coefficient ($\gamma$) | 0.5 | 0.9 | 0.99 (Default) | 0.999 |
| :--- | :---: | :---: | :---: | :---: |
| **SAM Trigger Rate (%)** | 49.45 | 49.83 | 50.00 | 49.77 |
| **Highest Test Top-1 Accuracy (%)** | 79.98 | 79.75 | 80.26 | 79.96 |

## 2. Visualization

<p align="center">
  <img src="./figure/ema_sam_trigger_rate.png" width="48%" alt="SAM Trigger Rate vs. EMA Decay Coefficient" />
  <img src="./figure/ema_peak_accuracy.png" width="48%" alt="Highest Test Top-1 Accuracy vs. EMA Decay Coefficient" />
</p>

## 3. Key Observations

* **Stable Triggering Behavior:** Across nearly three orders of magnitude in $\gamma$ (from $0.5$ to $0.999$), the overall SAM trigger rate remains tightly bounded within a narrow range of **49.45%–50.00%** (peaking at **50.00%** when $\gamma = 0.99$), demonstrating that the adaptive selection mechanism reliably maintains its target computational budget (~50% SAM updates) regardless of the smoothing horizon[cite: 2].
* **Consistent Generalization Performance:** The highest test Top-1 accuracy exhibits minimal variance across all settings (**79.75%–80.26%**, within a $0.51\%$ spread), reaching **80.26%** at $\gamma = 0.99$[cite: 1]. These findings confirm that SelectSAM is insensitive to the choice of $\gamma$ and requires no delicate hyperparameter tuning.
