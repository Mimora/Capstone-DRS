# 📄 Dynamic Reward Shaping Mechanism for Pythia Prefetcher

## 📌 Project Overview
This repository contains the **Capstone Project Final Report** and **Presentation Slides** for the research **"Dynamic Reward Shaping Mechanism"**, conducted at Fairleigh Dickinson University, Vancouver, Canada.

Our work builds upon the state-of-the-art **Pythia** hardware prefetcher, which leverages online reinforcement learning to improve cache efficiency. While Pythia achieves competitive performance, its **static reward mechanism** and **coarse-grained bandwidth segmentation** can cause instability under fluctuating bandwidth conditions.

We propose a **Dynamic Reward Shaping (DRS)** mechanism to enhance Pythia's adaptability by:
- Dividing bandwidth into **Low, Medium, and High** regions.
- Applying **linear interpolation** in the Medium region for smoother reward transitions.
- Increasing segmentation granularity from **4 levels to 149 levels** for finer bandwidth awareness.

---

## 📑 Files in This Repository
- **[`Dynamic Reward Shaping Mechanism.pdf`](Dynamic%20Reward%20Shaping%20Mechanism.pdf)**  
  Full Capstone Project paper, including background, design, methodology, evaluation, and conclusions.
- **[`Presentation.pdf`](Presentation.pdf)**  
  Final project presentation slides summarizing the research.

---

## 🧠 Abstract
Pythia is a reinforcement learning-based hardware prefetcher that generates prefetches based on program features and system feedback such as bandwidth usage. However, it relies on a static reward mechanism with coarse bandwidth segmentation, which may lead to abrupt reward changes and unstable performance when bandwidth fluctuates.

Our Dynamic Reward Shaping (DRS) mechanism:
- Replaces static reward assignment with **configurable, bandwidth-aware rewards**.
- Uses **linear interpolation** in the medium-bandwidth range for smooth transitions.
- Expands bandwidth segmentation to **149 fine-grained levels**.
- Maintains minimal hardware overhead (~1% increase in storage).

Experiments show improvements in **IPC** and **system stability** in some workloads, while also revealing scenarios where DRS offers limited benefit — providing valuable insights for future prefetcher design.

---

## ⚙️ Methodology
- **Platform:** Intel Core i5-1135G7, 16GB DDR4-3200, Ubuntu 24.04.1 LTS  
- **Simulator:** ChampSim (Out-of-order CPU + cache hierarchy)  
- **Workloads:** SPEC CPU2017 (8 benchmarks) + Cloudsuite (4 benchmarks)  
- **Baseline Comparison:** SPP, Bingo, MLOP, PPF, DSPatch, and Original Pythia.

---

## 📊 Key Results
- **+2.4%** IPC improvement on `607.cactuBSSN_s` benchmark.
- **+24%** IPC improvement on `Streaming` workload.
- **Negative impact** on structured workloads like `619.lbm_s`.
- Overall effect varies by workload; parameter sensitivity is low.

---

## 📥 Download the Paper & Slides
- 📄 [Final Paper PDF](Dynamic%20Reward%20Shaping%20Mechanism.pdf)  
- 📊 [Presentation Slides](Presentation.pdf)  

---

## 🏫 Authors
Chao Zhang, Ying Pan, Renfei Li, Lihua Yang, Jinxin Yin  
Fairleigh Dickinson University – Vancouver, Canada  
Contact: `{c.zhang2, y.pan, r.li3, l.yang2, j.yin}@student.fdu.edu`

---

## 📌 Citation
If you use or reference this work, please cite as:

@report{drs_pythia_2025,
title={Dynamic Reward Shaping Mechanism for Pythia Prefetcher},
author={Zhang, Chao and Pan, Ying and Li, Renfei and Yang, Lihua and Yin, Jinxin},
institution={Fairleigh Dickinson University},
year={2025}
}
