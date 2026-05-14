# 🧗 Cliff Walking using SARSA & Q-Learning

## 📌 Project Overview

This project implements the famous **Cliff Walking Reinforcement Learning problem** using:

* 🟡 SARSA (On-Policy TD Learning)
* 🔵 Q-Learning (Off-Policy TD Learning)

The environment is trained using:

```python
Gymnasium - CliffWalking-v1
```

The agent learns how to:

* reach the goal
* maximize rewards
* avoid the cliff
* improve policy over episodes

---

# 🎮 Environment

## Cliff Walking Grid

The environment consists of a:

```text
4 × 12 Grid World
```

### Rewards

| Event      | Reward |
| ---------- | ------ |
| Safe Move  | -1     |
| Cliff Cell | -100   |
| Goal State | 0      |

---

# ⚠️ Cliff Rule

If the agent enters a cliff cell:

* receives `-100` reward
* returns back to the Start State

---

# 🧠 Algorithms Used

## 1️⃣ SARSA

SARSA is an:

```text
On-Policy Temporal Difference Algorithm
```

### SARSA Update Equation

```python
Q(s,a) = Q(s,a) + α [R + γQ(s',a') - Q(s,a)]
```

### Characteristics

* Learns from actual action taken
* Safer learning behavior
* Avoids risky cliff edges

---

## 2️⃣ Q-Learning

Q-Learning is an:

```text
Off-Policy Temporal Difference Algorithm
```

### Q-Learning Update Equation

```python
Q(s,a) = Q(s,a) + α [R + γ max Q(s',a) - Q(s,a)]
```

### Characteristics

* Learns optimal action values
* More aggressive behavior
* Chooses shortest path near cliff

---

# 🔍 Exploration vs Exploitation

The project uses:

```python
ε-greedy policy
```

### Strategy

| Probability | Behavior                  |
| ----------- | ------------------------- |
| ε           | Explore random actions    |
| 1-ε         | Exploit best known action |

---

# ⚙️ Technologies Used

| Technology | Purpose              |
| ---------- | -------------------- |
| Python     | Programming Language |
| NumPy      | Q-table operations   |
| Gymnasium  | RL environment       |
| Matplotlib | Visualization        |

---

# 🚀 Features

✅ Cliff Walking environment implementation
✅ SARSA training
✅ Q-Learning training
✅ Episode reward tracking
✅ Environment rendering
✅ Epsilon-greedy exploration
✅ Q-table learning

---

# 📈 Output

The agent learns over multiple episodes:

```text
Episode 1 → Random exploration
Episode 500 → Better optimal policy
```

Outputs include:

* total rewards
* episode lengths
* learned paths
* rendered environment

---

# 📚 Reinforcement Learning Concepts Used

* Agent
* Environment
* State
* Action
* Reward
* Policy
* Q-Function
* Exploration vs Exploitation
* Temporal Difference Learning

---

# 📝 Conclusion

This project demonstrates how Reinforcement Learning agents learn through interaction and rewards using SARSA and Q-Learning in the Cliff Walking environment.

It also highlights the behavioral difference between:

* safe learning (SARSA)
* aggressive optimal learning (Q-Learning)

---

# 👩‍💻 Author

Vaishnavi Rathi

AI & ML Diploma Student 
