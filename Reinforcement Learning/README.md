# 🔷 Reinforcement Learning

Projects where an **agent learns by trial and error**, acting in an environment and learning from rewards. There is no dataset to start from, so every notebook saves the agent's experience as an **episode log** (a CSV file, gzip-compressed where large) and builds its analysis from that file.

| Folder | Idea |
|---|---|
| [Model-Free](Model-Free) | learn values or a policy directly from experience |
| [Model-Based](Model-Based) | also learn a model of the environment and plan with it |

## 📂 Projects

| Project | Algorithm | Key result |
|---|---|---|
| [Taxi Agent](Model-Free/Q-Learning) | Q-Learning | **100%** of test trips delivered in 13.4 steps (random: 7%) |
| [CartPole Agent](Model-Free/Policy%20Optimization) | REINFORCE (Policy Gradient) | Solved in 515 episodes; balances **500/500** steps |
| [FrozenLake Agent](Model-Based/Dyna-Q) | Dyna-Q | Reaches 50% success with roughly **2-3× fewer** real steps than Q-learning (single run) |
