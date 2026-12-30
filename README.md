<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Adnan Arif. I study how meaning survives a noisy channel.">
</picture>

**Assistant Professor**, Department of Engineering and Technology (AI), University of Science and Technology Meghalaya<br>
**PhD Scholar**, Department of Computer Science and Engineering, DUIET, Dibrugarh University<br>
**MTech Student**, Robotics and AI, Indian Institute of Technology Guwahati

[Google Scholar](https://scholar.google.com/citations?user=IwFO42UAAAAJ) · [LinkedIn](https://www.linkedin.com/in/adnan-arif-9475bb66)

My PhD research is in **semantic communication**: sending the meaning of a message rather than its exact bits. Alongside it, I am studying **robotics and AI** at IIT Guwahati.

One idea connects the two: let a neural network learn the hard part, and use a classical method to keep it reliable. In communication, that means protecting learned sentence embeddings with channel coding. In robotics, it means refining a network's answer with a numerical solver.

## Semantic communication

I combine sentence embeddings, unequal error protection, reinforcement learning and network simulation to keep meaning intact over noisy, shared and insecure channels.

- **[SemCom-RL](https://github.com/adnanarif99/semcom-rl-uep)**: reinforcement learning decides how strongly to protect each part of a sentence embedding (*Array*, 2026)
- **[Shapley prioritization](https://github.com/adnanarif99/shapley-semantic-communication)**: game theory decides which users get which channels (*IEEE Access*, 2025)

**Current work:** bit-plane protection, security and ns-3 LTE simulation. The code will be released as the papers are published.

## Publications

1. M. T. Singh, A. Arif, R. K. Prasad, B. Choudhury, C. Kalita and S. M. S. Askari, "Optimizing Fairness and Spectral Efficiency With Shapley-Based User Prioritization in Semantic Communication," *IEEE Access*, vol. 13, 2025. [doi](https://doi.org/10.1109/ACCESS.2025.3558107)
2. M. T. Singh and A. Arif, "Reinforcement-learned unequal error protection for quantized semantic embeddings," *Array*, vol. 29, 2026. [doi](https://doi.org/10.1016/j.array.2026.100727)
3. M. T. Singh and A. Arif, "Cooperative game theory-based resource allocation in text-based semantic communication," in *Proc. ICACCP 2025*, Springer LNNS vol. 1760, 2026. [doi](https://doi.org/10.1007/978-3-032-13544-5_31)

## Robotics and AI

**[NeuroIK](https://github.com/adnanarif99/neuroik-puma560)**, from my MTech, brings the same idea to a six-joint PUMA 560 robot arm. A neural network predicts the joint angles, and two steps of a numerical solver take the average error on this path from about 13 mm to below 0.001 mm.

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/neuroik-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/neuroik-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/neuroik-dark.webp">
  <img src="assets/neuroik-light.webp" width="100%" alt="Two robot arms tracing a figure-eight. The network alone drifts off the dashed path; the network plus solver stays on it.">
</picture>

Tested in Python, cross-checked in MATLAB, and run in ROS 2 and Gazebo.

## Tools

Python, PyTorch, C++, ns-3, MATLAB, ROS 2, Gazebo
