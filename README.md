# RF-Based Navigation

**RF-Based Digital Twins for Safe Robot Navigation with Reinforcement Learning**

Afnan Algharbi, Jay Mittal — Computer Science Department, San Diego State University (2/27/2026)

## Overview

Autonomous robots typically rely on visual sensors and LiDAR for navigation, which raises privacy concerns and is computationally expensive. This project explores an alternative: using ray-traced **radio frequency (RF) signals** as the sole input for goal-directed robot navigation, learned via deep reinforcement learning.

Two deep RL algorithms are trained and compared in a 2D gridworld built from ray-tracing data of a real lab environment:

- **Deep Q-Network (DQN)** — off-policy
- **Proximal Policy Optimization (PPO)** — on-policy

### Environment setup

- **State representation:** the agent's relative position to the goal, plus RF features (signal magnitude, propagation delay, and angles of departure/arrival)
- **Action space:** 4 discrete movements (N/S/E/W)
- **Reward function:** a large reward for reaching the goal, a penalty for collisions, and shaped reward/step-penalty terms otherwise, encouraging progress toward the goal while avoiding obstacles

### Results

| Metric | DQN (Deterministic) | DQN (Stochastic) | PPO (Deterministic) | PPO (Stochastic) |
|---|---|---|---|---|
| Mean Reward | 3360.10 | 5552.52 | 3054.82 | 5273.42 |
| Success Rate | 68.0% | 96.0% | 78.0% | 100.0% |
| Mean Collision Counts | 199.80 | 5.37 | 221.10 | 6.02 |
| Mean Episode Length | 355.0 | 61.3 | 258.2 | 53.2 |

- RF-based digital twin representations are sufficient for goal-directed navigation without any visual input.
- Both DQN and PPO successfully learned stochastic navigation policies using RF-only state features.
- PPO outperformed DQN overall, suggesting on-policy learning produces slightly more robust navigation policies.
- Both algorithms exhibited similar patterns, suggesting the bottleneck is reward design rather than algorithm choice, and both struggled with confident greedy action selection.

## Future Work

This area of research is still underexplored. Potential directions for extending this work include:

- Extending the datasets to include real-world cities (such as the Dallas and Houston digital twins used in the original study)
- Benchmarking against additional pathfinding algorithms and RL-based approaches
- Optimizing reward functions and hyperparameters for improved efficiency

## Repository Contents

- [`DT_RADAR_PPO_Lab_Setting_with_Obstacles.ipynb`](DT_RADAR_PPO_Lab_Setting_with_Obstacles.ipynb) — Colab notebook implementing the PPO agent (via [Gymnasium](https://gymnasium.farama.org/) and [Stable-Baselines3](https://stable-baselines3.readthedocs.io/)) trained on ray-traced RF data from a lab-setting digital twin with obstacles.

## Original Paper

This work is an extension of:

> Amatare, S., Singh, G., Shakya, R., Kharel, A., Alkhateeb, A., & Roy, D. (2024, November 19). *DT-Radar: Digital Twin Assisted Robot Navigation using Differential Ray-Tracing.* arXiv. https://arxiv.org/abs/2411.12284

## Poster

This project was presented at the SDSU S3 Research Symposium in Feburary 2026.

The full research poster is available here → [poster link](https://docs.google.com/presentation/d/e/2PACX-1vS-3zv27Lx_TBioZ4W3qpyoATi_48LEuRX1CYALAuG3oAoKf_FbBDUKz4N3ue3aZQ/pub?start=false&loop=false&delayms=3000&slide=id.g3c9b3c9c219_3_0)

## Acknowledgements

- Professor Bryan Donyanavard
- SDSU Research Foundation
- [Stable-Baselines3](https://github.com/DLR-RM/stable-baselines3) — RL algorithm implementations used for DQN and PPO training
