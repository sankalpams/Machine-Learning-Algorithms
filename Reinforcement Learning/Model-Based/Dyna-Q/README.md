[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Reinforcement%20Learning/Model-Based/Dyna-Q/FrozenLake_Dyna_Q.ipynb)

# 🧊 FrozenLake Agent using Dyna-Q (Model-Based Reinforcement Learning)

## 📌 Project Overview
**Model-free** agents learn only from real experience, and every lesson costs a real step. **Model-based** agents also learn a **model of the environment** (*"if I do this here, what tends to happen?"*) and can **practise in their head** with imagined steps.

This project compares plain **Q-learning** with **Dyna-Q**, which adds 20 imagined planning steps after every real step, on a slippery frozen lake. It also shows what happens when the agent's model of the world is **wrong**.

---

## 🎯 Objective
- Understand model-free vs model-based reinforcement learning
- Implement Dyna-Q from scratch (direct RL + model learning + planning)
- Measure learning speed in **real environment steps**
- Show why the model must match the environment (deterministic vs stochastic)

---

## 📊 Data: the Episode Log

The notebook saves every training step of all three agents to **`frozenlake_dynaq_log.csv.gz`** (530,873 rows), together with a test score every 250 episodes. All charts are built from this file.

| Column | Description |
|---|---|
| method | `q_learning`, `dyna_q_last` or `dyna_q` |
| episode, step | Which game, and which step within it |
| state | One of 64 squares (row × 8 + column) |
| action | 0 left, 1 down, 2 right, 3 up |
| reward | 1 on reaching the goal, else 0 |
| done | 1 on the episode's last step |
| greedy_success | Test success rate (200 games) of the greedy policy, every 250 episodes |

**Environment:** [Gymnasium FrozenLake-v1](https://gymnasium.farama.org/environments/toy_text/frozen_lake/), 8×8 map, **slippery**: a move goes the intended way only 1/3 of the time. Training is seeded and reproducible.

---

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Gymnasium
- Google Colab

---

## 📈 Project Workflow

**Part 1: Train three agents** (3,000 episodes each, same settings and seeds)
1. `q_learning`: real steps only
2. `dyna_q_last`: + 20 planning steps; model remembers the **last** outcome per (state, action)
3. `dyna_q`: + 20 planning steps; model samples from **all** outcomes seen
4. Test the greedy policy every 250 episodes; save the log

**Part 2: Analyse the log**
5. Success rate vs real environment steps
6. Real steps needed to reach 50% success, and mean test scores
7. Exact optimal policy with value iteration (the ceiling)
8. Map of the learned route, compared with the optimal policy

---

## 📉 Results

| Agent | First crossed 50% test score | Mean of 12 checkpoints | Best test score |
|---|---|---|---|
| Q-learning | after 150,862 real steps (episode 2,750) | 0.30 | 0.52 |
| Dyna-Q, "last outcome" model | not within 3,000 episodes (peak 0.48) | 0.20 | 0.48 |
| **Dyna-Q, sampling model** | **after 58,866 real steps** (episode 1,250) | **0.41** | **0.56** |

These come from **one training run per agent**, with 200 test games per checkpoint (about ±3.5 points of noise), so the step counts are rough. Read them as *roughly 2-3× fewer real steps*, not an exact ratio.

**How good could it get?** Solving the map exactly with value iteration shows the optimal policy (discount 0.99) reaches the goal **86.3%** of the time. The learners' best (0.56) is far below that: 3,000 episodes was not enough to converge.

---

## 📷 Visualizations

### 📈 Learning Speed vs Real Steps
<img src="Visuals/Success%20vs%20Real%20Steps.png" width="700">

### 🗺️ The Learned Route
<img src="Visuals/Policy%20Map.png" width="400">

### 🎯 Training Success Rate
<img src="Visuals/Training%20Success.png" width="700">

---

## 💡 Key Insights
- **Planning with a good model saved real experience:** in this run Dyna-Q reached 50% success with **roughly 2-3× fewer real steps** than Q-learning, and scored higher on average (0.41 vs 0.30)
- **A wrong model makes learning unstable:** the textbook "last outcome" model assumes moves are deterministic, so on slippery ice it keeps overwriting its knowledge. Its score swings between 0.07 and 0.49 and averages below plain Q-learning
- The agent learned a **safe detour** along the top and right edges, pushing into walls so that slips carry it along the edge. 87% of the squares it visits match the optimal policy; a few rarely visited squares next to holes are still wrong
- **The agents are far from optimal** (0.56 vs 86.3% for the exact solution), and the results come from a single seed: more episodes and several seeds are the obvious next steps
- Model-based RL trades **computation** for **real experience**, which is worth it when real steps are expensive

---

## 📚 Key Concepts Learned
- Model-Based vs Model-Free Reinforcement Learning
- Dyna-Q: Learning, Modelling and Planning
- Deterministic vs Stochastic Environment Models
- Sample Efficiency
- Q-Learning in a Stochastic Environment
