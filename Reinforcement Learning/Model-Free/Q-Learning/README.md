[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Reinforcement%20Learning/Model-Free/Q-Learning/Taxi_Q_Learning.ipynb)

# 🚖 Taxi Agent using Q-Learning (Reinforcement Learning)

## 📌 Project Overview
In **reinforcement learning**, an *agent* learns by trial and error: it acts in an *environment*, receives *rewards*, and gradually learns the best action in each situation.

This project trains a **Q-learning** agent to drive a taxi in a 5×5 grid world: find the passenger, pick them up, drive to the destination and drop them off, as quickly as possible. Q-learning keeps a table of how good each action is in each state, and improves it after every step.

---

## 🎯 Objective
- Understand states, actions, rewards and episodes
- Implement tabular Q-learning from scratch
- Understand the **explore vs exploit** trade-off (ε-greedy)
- Record the agent's experience as a dataset and analyse it
- Compare the learned policy against random behaviour

---

## 📊 Data: the Episode Log

RL has no dataset to start from: the agent's experience *is* the data. The notebook saves every step of training to **`taxi_qlearning_log.csv`** (181,110 steps, 5,000 episodes). The learning and behaviour charts are built from this file; the final policy test uses the trained agent from the same notebook run.

| Column | Description |
|---|---|
| episode, step | Which trip, and which step within it |
| state | One of 500 states (taxi position × passenger location × destination) |
| action | 0 south, 1 north, 2 east, 3 west, 4 pick up, 5 drop off |
| reward | +20 correct drop-off, −10 illegal pick-up/drop-off, −1 per other step |
| terminated, truncated | 1 if the trip ended with a drop-off / hit the 200-step limit |
| epsilon | Exploration rate at that time |
| episode_return, episode_length | Total reward and steps of the whole episode |

**Environment:** [Gymnasium Taxi](https://gymnasium.farama.org/environments/toy_text/taxi/) (`Taxi-v4`, or `Taxi-v3` on older Gymnasium versions). Training is seeded, so re-running reproduces the same log (on the same library versions).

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

**Part 1: Train**
1. Q-table of 500 × 6 zeros
2. 5,000 episodes of ε-greedy Q-learning (α = 0.1, γ = 0.99, ε: 1.0 → 0.05)
3. Save every step to the episode log

**Part 2: Analyse the log**
4. Learning curve (return and steps per episode)
5. How actions and illegal moves change over training
6. Test the greedy policy vs a random policy on 100 new trips
7. Watch one trip

---

## 📉 Results

| Metric | Value |
|---|---|
| Average return, first 100 episodes | −744.3 |
| Average return, last 100 episodes (5% exploration) | **+5.4** |
| Illegal moves, episodes 0-499 → 3,000-4,999 | 26.2% → 1.4% of steps |

| Policy (100 test trips) | Success rate | Avg. return | Avg. steps |
|---|---|---|---|
| **Learned (greedy)** | **100%** | **+7.6** | **13.4** |
| Random actions | 7% | −758.0 | 194.3 |

---

## 📷 Visualizations

### 📈 Learning Curve
<img src="Visuals/Learning%20Curve.png" width="800">

### 🎯 Learned Policy vs Random Actions
<img src="Visuals/Policy%20vs%20Random.png" width="500">

### 🕹️ Actions by Training Phase
<img src="Visuals/Action%20Frequencies.png" width="650">

---

## 💡 Key Insights
- The agent goes from **random driving** to delivering **every passenger in ~13 steps**, purely from rewards
- Early exploration is costly (average return −744) but fills the Q-table with experience; the decaying ε then shifts the agent towards using what it learned
- The episode log makes RL analysable like any dataset: learning curves, action frequencies and error rates all come from it
- Tabular Q-learning works because Taxi has only 3,000 state-action values. Bigger problems need function approximation (see the CartPole project)

---

## 📚 Key Concepts Learned
- Reinforcement Learning (agent, environment, reward, episode)
- Q-Learning & the Bellman Update
- ε-Greedy Exploration
- Learning Curves
- Evaluating a Policy vs a Random Baseline
- Reproducible Experiments with Seeds
