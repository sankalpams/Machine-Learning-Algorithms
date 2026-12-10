# 🔷 Semi-Supervised Learning

Projects that learn from a **few labelled** and **many unlabelled** examples, the common real-world situation where labelling is expensive. Each project compares against a supervised-only baseline, because these methods can also make things worse.

## 📂 Projects

| Project | Algorithm | Key result |
|---|---|---|
| [SMS Spam with Few Labels](Self-Training) | Self-Training | 5% labels: spam F1 **0.64 → 0.71** with balanced self-training (naive version collapses) |
| [Handwritten Digits, Two Views](Co-Training) | Co-Training | Lifts the weak view **+13 pts**, but self-training wins (91.9% with 32 labels) |
