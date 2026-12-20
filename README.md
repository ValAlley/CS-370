# CS-370
pirate intelligent agent

# Pirate Intelligent Agent (Deep Q-Learning)

This repository contains the Jupyter Notebook (`Alley_Valari_ProjectTwo.ipynb`) and supporting environment files for the Pirate Intelligent Agent project, demonstrating how deep reinforcement learning and neural networks can be applied to autonomous navigation and sequential decision-making[cite: 1].

## Project Overview & Code Attribution

* **Provided Scaffolding:** The course package (`pirate-intelligent-agent.zip`) supplied the environment and replay infrastructure—specifically `TreasureMaze.py` (maze state, actions, rewards, and `completion_check` validation), `GameExperience.py` (experience replay buffer), `requirements.txt`, and the Codio notebook workspace (`TreasureHuntGame.ipynb` / `Alley_Valari_ProjectTwo.ipynb`)[cite: 1]. Those underlying `.py` modules were left unmodified so evaluation remained reproducible against the reference environment.
* **Authored Code & Experiments:** Inside `Alley_Valari_ProjectTwo.ipynb`, I implemented and tuned the Deep Q-Network (DQN) training workflow—including the `qtrain` loop, `target_model` synchronization (`target_update_freq`), replay sampling (`max_memory`, `data_size`), epsilon-greedy exploration (`epsilon`), and convergence tracking (`win_rate`)—alongside model evaluation, training diagnostics, and notebook export artifacts[cite: 1].

## Reflection

### What do computer scientists do and why does it matter?
Computer scientists design, analyze, and verify computational models that turn ambiguous real-world constraints into reliable systems. In reinforcement learning, that work goes beyond fitting weights to static datasets: it requires framing state representations, reward functions, stability mechanisms (such as target networks and replay buffers), and failure modes. This matters because organizations increasingly rely on autonomous agents for routing, resource allocation, and decision support, where subtle reward hacking or instability can cause silent operational failures.

### How do I approach a problem as a computer scientist?
I start from specification and reproducibility—isolating interfaces, keeping baseline dependencies intact, and establishing clear validation checks before changing hyperparameters. When training fails or behaves unexpectedly, I troubleshoot empirically from the lowest viable layer up: verifying tensor shapes and environment transitions first, then examining exploration schedules, target-update cadence, and hardware/runtime constraints. Documenting assumptions, metrics, and trade-offs makes results auditable for teammates and future portfolio reviews.

### What are my ethical responsibilities to the end user and the organization?
To the end user, my responsibility is to build transparent, bounded systems with clear safety guardrails, accurate reporting of limitations (especially out-of-distribution behavior), and respect for privacy and human oversight. To the organization, it means protecting data and model integrity, auditing third-party dependencies, avoiding overclaiming prototype win rates as production readiness, and aligning automation with accountability so humans retain control over high-consequence actions.
