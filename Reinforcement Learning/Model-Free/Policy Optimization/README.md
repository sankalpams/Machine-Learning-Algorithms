[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sankalpams/Machine-Learning-Algorithms/blob/main/Reinforcement%20Learning/Model-Free/Policy%20Optimization/CartPole_REINFORCE.ipynb)

# 🎯 CartPole Agent using REINFORCE (Policy Gradient)

## 📌 Project Overview
This project trains an agent to **balance a pole on a moving cart** using **REINFORCE**, the simplest **policy-gradient** method.

CartPole's state is **4 continuous numbers**, so a lookup table like Q-learning's is impossible. Instead, a small **neural network** outputs the probability of pushing left or right. After each episode, actions followed by high returns are made **more likely**.

---

## 🎯 Objective
- Understand policy optimization and the policy-gradient idea
- Implement REINFORCE from scratch with PyTorch
- Handle a continuous state space with a neural-network policy
- Record and analyse the agent's experience
- Compare the trained policy with random actions

---

## 📊 Data: the Episode Log

The notebook saves every training step to **`cartpole_reinforce_log.csv.gz`** (170,236 steps, 515 episodes, gzip-compressed). The learning and behaviour charts are built from this file; the final policy test uses the trained agent from the same notebook run.

| Column | Description |
|---|---|
| episode, step | Which episode, and which step within it |
| cart_position, cart_velocity | Where the cart is and how fast it moves |
| pole_angle, pole_angular_velocity | How far the pole leans and how fast it is falling |
| action | 0 = push left, 1 = push right |
| prob_right | The policy's probability of pushing right at that moment |
| episode_return | Steps balanced in that episode (+1 per step, max 500) |

**Environment:** [Gymnasium CartPole-v1](https://gymnasium.farama.org/environments/classic_control/cart_pole/) · solved when the 100-episode average reaches **475**. Training is seeded and reproducible on the same library versions.

---

## 🛠️ Technologies Used
- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Gymnasium
- Google Colab

---

## 📈 Project Workflow

**Part 1: Train**
1. Policy network: 4 → 128 (ReLU) → 2 (softmax)
2. Play an episode, compute discounted returns (γ = 0.99), normalise them
3. Policy-gradient update with Adam (learning rate 0.005)
4. Stop when the 100-episode average reaches 475; save the log

**Part 2: Analyse the log**
5. Learning curve vs the "solved" line
6. How decisive the policy becomes, and what rule it learned
7. Test the trained policy vs random pushes on 100 new episodes

---

## 📉 Results

| Metric | Value |
|---|---|
| Episodes to solve (100-episode avg ≥ 475) | **515** |
| Average return, first → last 100 episodes | 74.0 → **476.4** |
| Training episodes reaching the 500-step maximum | 230 |

| Policy (100 test episodes) | Average steps balanced |
|---|---|
| **Trained network** | **500.0** (500 in all 100 episodes) |
| Random pushes | 20.7 |

---

## 📷 Visualizations

### 📈 Learning Curve
<img src="Visuals/Learning%20Curve.png" width="700">

### 🧠 What the Policy Learned
<img src="Visuals/Policy%20Behaviour.png" width="800">

### 🎯 Trained Policy vs Random Pushes
<img src="Visuals/Policy%20vs%20Random.png" width="500">

---

## 💡 Key Insights
- A neural-network policy handles **continuous states** that a Q-table never could
- The trained agent balances the pole **for the full 500 steps every time**, 24× longer than random pushes
- The learned rule: **push in the direction the pole is falling**. Its angular velocity matters more than the current angle
- REINFORCE is **noisy**: the average dips (to 366 around episode 413) before recovering, and the learning rate must be chosen carefully. Actor-critic methods reduce this variance

---

## 📚 Key Concepts Learned
- Policy Optimization & Policy Gradients
- REINFORCE Algorithm
- Discounted Returns & Normalisation
- Neural-Network Policies (PyTorch)
- Continuous State Spaces
- Variance in Reinforcement Learning
