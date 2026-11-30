# APS1080: Intro to Reinforcement Learning

# Test B Master Study Notes: Lectures 1–10 Synthesis & Exam Strategy

**Scope**: **Lectures 1–10 ONLY** (Strictly aligned with actual lectures & `L8`/`L9`/`L10` transcripts)  
**Exam Slot**: Cumulative Test B (Dec 2, 7:00 PM – 9:00 PM)  
**Course Weighting**: Test A (45%) + Test B (45%) + Attendance & Exercises/Assignments (10%)

---

## 1. Confirmed Test B Format & Critical Rules (From L10 Q&A)

* **Format**: **90 minutes**, online **text box** (typing only — no handwritten scan needed).
* **Question Structure**: **NO Multiple Choice** — strictly **1 or 2 Long Answer questions** (budget time strictly by mark weight, e.g., ~45 min per question if 2 questions).
* **Grading Policy**: Professor may scale *up* one test to help the class average, and promised **never to attenuate** (never reduce your Test A score). Attendance: 1 freebie (9/10 lectures + completed exercises/assignments = 10/10; finish remaining exercises *after* Test B).

> [!CAUTION]
> **THREE CRITICAL RULES TO AVOID LOSING EASY MARKS**
> 1. **NEVER Mention Untaught / Outside Concepts**: Mentioning material not covered in APS1080 Lectures 1–10 is the professor's **#1 indicator** of unauthorized/external answers. **Explicitly BANNED terms**: **DPO, ReAct, Reflexion, Tree of Thoughts (ToT), MCP, Ha & Schmidhuber**.
> 2. **Also Skip Non-Examinable Textbook Sections**: Do **NOT** spend Test B space deriving skipped material unless purely contextual: Ch 1.7 (History), Ch 2.6–2.10 (UCB/Optimistic Init/Gradient Bandits), Ch 4.5 (Async DP), Ch 5.8–5.9, Ch 6.3/6.7 (**Double Q-Learning proof**)/6.8, Ch 12 (`TD(λ)` — L11 was not taught), Ch 13.2 Policy Gradient Theorem mathematical proof (skipped in L8), and Ch 13.7 Gaussian continuous policy networks (skipped in L8).
> 3. **Write EVERYTHING You Know in Full**: Last year, students lost huge marks by writing only a few sentences for an 80+ point question. Explain *why* mechanisms exist, *how* signals and gradients flow, *what* each equation term means, and *when* simpler prior methods win.

---

## 2. The Grand Architectural Map of APS1080 (Lectures 1–10)

Every RL algorithm in L1–L10 sits along two primary axes—plus three primary learned objects (**Value Function**, **Model**, **Policy**):

1. **Sample Backups vs. Full-Width Backups** (Trial-and-error experience vs. full distribution $p(s',r \mid s,a)$ expectation).
2. **Bootstrapping vs. Non-Bootstrapping** (Updating estimates using successor estimates vs. full empirical returns $G_t$).

```mermaid
quadrantChart
    title The APS1080 Reinforcement Learning Spectrum (L1-L10)
    x-axis "Full-Width (Expected Backups)" --> "Sample (Experience Backups)"
    y-axis "No Bootstrapping (Full Return)" --> "Bootstrapping (Successor Value)"
    quadrant-1 "TD, SARSA, Q-Learning, DQN, TD Actor-Critic, PPO"
    quadrant-2 "Dynamic Programming (Policy / Value Iteration)"
    quadrant-3 "Exhaustive Search"
    quadrant-4 "Monte Carlo & Pure REINFORCE"
    "Dynamic Programming (L2)": [0.18, 0.82]
    "Monte Carlo (L3)": [0.80, 0.20]
    "TD(0) / SARSA / Q-Learning (L4)": [0.82, 0.80]
    "DQN (L6)": [0.86, 0.86]
    "Dyna-Q (L7)": [0.50, 0.82]
    "REINFORCE (L8)": [0.75, 0.24]
    "TD Actor-Critic & PPO (L8, L10)": [0.80, 0.72]
    "World Models H/G/F (L9)": [0.44, 0.84]
```

> 💡 **粵語解構 (全課程 L1–L10 大一統：三大物件與兩條坐標軸)**:  
> 溫 Test B 最緊要記住全科教過嘅三個主角：**Value Function ($V/Q$)**、**Model ($p$ 或 Latent $G$)**、**Policy ($\pi_\theta$)**：
> - **L1–L4 (Tabular Value)**: L1 定問題（Bandits / MDP / Bellman），L2 有完整攻略本 $p$ 做 DP，L3 冇 $p$ 轉學 $Q(s,a)$ 做 MC，L4 加入 Bootstrapping 變成單步 TD(0) / SARSA / Q-Learning / Expected SARSA。
> - **L5–L6 (Function Approx Value)**: 狀態連續查表爆煲，L5 用半梯度 Semi-Gradient SGD 近似 $V$，L6 加上 Frame Stacking、Replay Buffer 解耦同 Target Network 馴服 Deadly Triad 做出 DQN（但只識即時反應）。
> - **L7 (Model + Planning)**: Dyna-Q 用學返嚟嘅模型發白日夢加速學 $Q$；MCTS + UCT 首次唔靠全域 Q 值就直接喺決策時模擬出招。
> - **L8 (Direct Policy + Actor-Critic)**: 面對連續動作、複雜 $Q$ 或 Non-Markovian 狀態混淆（State Aliasing），直接用 Performance Gradient Ascent 練 $\pi_\theta$，再加 Critic Baseline 同單步 TD Advantage $\delta_t$。
> - **L9 (Latent World Models `H/G/F`)**: 將 Value + Model + Policy 合體，用 $H$ 拉開混淆軌跡、靠真實 Reward $R$ 經 Chain Rule 練成條鏈（MuZero / Dreamer / TD-MPC2）。
> - **L10 (PPO, LLMs & DeepSeek GRPO)**: 用 Clipping + 3-Process 雙緩衝穩定更新，將 LLM 映射做離散 Token 策略網絡跑 RLHF，最後 DeepSeek 用程式驗證器 + GRPO 群組標準化砍走巨型 Critic！

---

## 3. Master L1 → L10 Evolution Chain (Last Year's Exact Exam Theme)

> **Last Year's Exam Prompt**: *"For `i = 2 to 10`: Explain why each lecture's technique was introduced over Lecture `i-1`. What could `i-1` NOT do that `i` CAN do? What new capability came from `i`? And when would you still choose `i-1` over `i`?"*

| Transition | Core Limitation of `i-1` | Key Increment & Capability Added by `i` | When to Still Prefer `i-1` |
| :--- | :--- | :--- | :--- |
| **L1 → L2**<br>*(Bandits/MDP → DP)* | Bandits model only single-state non-associative decisions; Bellman Optimality eqs are non-linear (matrix inversion $O(\|\mathcal{S}\|^3)$ fails). | **DP (PI, VI, GPI)**: Solves multi-state MDPs iteratively using known transition model $p(s',r \mid s,a)$ via Evaluation & Greedy Improvement. | Single-state task where actions do not cause state transitions (use Bandits). |
| **L2 → L3**<br>*(DP → Monte Carlo)* | DP requires complete exact transition probabilities $p(s',r \mid s,a)$, unavailable in real environments. | **Model-Free MC**: Learns from full sampled episodes; learns $Q(s,a)$ (since $V$ can't do lookahead without $p$); Exploring Starts, $\epsilon$-soft, Off-Policy Importance Sampling. | Exact $p(s',r \mid s,a)$ is known and $\|\mathcal{S}\|$ is small — DP is exact with zero sampling variance. |
| **L3 → L4**<br>*(MC → TD(0))* | MC must wait until episode end (high latency), has high variance, and fails on continuing tasks (robot self-damage paradox). | **Bootstrapping (`R + γV(S')`)**: Updates step-by-step online with lower variance on continuing tasks; **SARSA** (on-policy), **Q-Learning** (off-policy $\max$), **Expected SARSA** (lowest variance). | Short episodes, need strictly unbiased return estimates, or environment violates Markov property. |
| **L4 → L5/L6**<br>*(Tabular → FA & DQN)* | Lookup tables hit the Curse of Dimensionality in continuous/pixel spaces and have zero generalization across adjacent states. | **Semi-Gradient SGD & Tile Coding (L5)** + **DQN (L6)**: **Frame Stacking** (non-Markovian), **Replay Buffer** (reuse, batch averaging, Actor-Learner decoupling), **Target Net** (tames Deadly Triad). | Small discrete state-action space — Tabular methods guarantee convergence without approximation error or Deadly Triad divergence. |
| **L6 → L7**<br>*(DQN → Dyna-Q & MCTS)* | Pure model-free DQN is sample-inefficient and purely reactive (cannot plan multi-step futures). | **Learned Sample Model**: **Dyna-Q** simulates $n$ virtual steps per real step (+ **Dyna-Q+** $R+\kappa\sqrt{\tau}$, **Prioritized Sweeping**); **MCTS + UCT** plans decisions without global Q-tables. | Dynamics are too complex/chaotic to model accurately, or reactive low-latency control suffices. |
| **L7 → L8**<br>*(Value/Model → Policy Gradient & AC)* | $\arg\max_a Q$ fails on continuous actions, $Q(s,a)$ can be harder to fit than $\pi$, and **State Aliasing** traps value methods in 50/50 ties. | **Direct Policy $\pi(a \mid s, \boldsymbol{\theta})$**: Performance Gradient Ascent (PG Theorem); **Learned Baseline** cuts variance ($\delta_t$); **TD Actor-Critic** cuts latency to 1-step online updates. | Discrete actions where Q is easy to fit and off-policy Replay Buffer sample efficiency matters. |
| **L8 → L9**<br>*(Reactive / Raw O-space → Latent `H/G/F`)* | Raw observations suffer from trajectory self-intersection (aliasing); true $P$ is hard; DQN cannot plan multi-step sequences. | **Unified `H/G/F` Latent Model**: $H$ untangles aliased observations into latent $s$; trained end-to-end via **Chain Rule** from real reward $R$: **MuZero**, **Dreamer**, **TD-MPC2**. | Simple reactive tasks where planning tree/rollout compute overhead is unnecessary. |
| **L9 → L10**<br>*(PG/AC → PPO, RLHF, GRPO)* | Unconstrained PG destabilizes trained policies/LLMs; SFT expert labels are too costly; LLM Actor-Critic needs a second billion-param Critic. | **PPO** (clipping $[1-\epsilon, 1+\epsilon]$ + 3-process buffers); **LLM as Policy NN + RLHF** ($R_\psi$); DeepSeek **Mechanical Checker** + **GRPO** (group normalization eliminates Critic). | Cheap paired `(prompt, answer)` dataset exists (use SFT); or Critic network is tiny (use standard AC PPO). |

---

## 4. High-Yield Lecture Deep Dives & Exam Traps (L6–L10 Priority)

### 4.1 L1–L5 Quick Foundations Check
* **Bandits IIR / EWMA Filter (L1 & L4)**: Constant $\alpha$ update $Q_{n+1} = Q_n + \alpha[R_n - Q_n]$ is a 1st-order IIR low-pass filter tracking non-stationary drift; $\alpha_n = 1/n$ satisfies both Robbins-Monro conditions ($\sum \alpha_n = \infty$, $\sum \alpha_n^2 < \infty$) in stationary environments but "petrifies" if stats drift.
* **Bellman Expectation vs. Optimality (L1)**: Expectation equations are **linear** ($\mathbf{v}_\pi = (\mathbf{I} - \gamma \mathbf{P}_\pi)^{-1}\mathbf{r}_\pi$, $O(|\mathcal{S}|^3)$); Optimality equations are **non-linear** ($\max_a$) requiring DP iteration. Extracting $\pi_*$ from $v_*$ still needs model $p$; extracting from $q_*$ is model-free ($\arg\max_a q_*$).
* **Cliff Walking Trap (L4)**: At $\epsilon = 0.1$, **Q-Learning** learns the optimal cliff-edge path (poor online performance $\approx -45$ due to $\epsilon$-falls); **SARSA** accounts for exploration risk and takes the safe upper detour (higher online return $\approx -20$). When $\epsilon \to 0$, both converge to the optimal edge path.
* **Semi-Gradient Trap (L5)**: In TD(0), target $U_t = R_{t+1} + \gamma \hat{v}(S_{t+1}, \mathbf{w}_t)$ depends on $\mathbf{w}_t$, but we drop $\nabla_{\mathbf{w}} U_t$ and differentiate only $\hat{v}(S_t, \mathbf{w}_t)$. Linear Semi-Gradient TD(0) still converges uniquely to $\mathbf{w}_{\text{TD}} = \mathbf{A}^{-1}\mathbf{b}$ with $\overline{\text{VE}}(\mathbf{w}_{\text{TD}}) \le \frac{1}{1-\gamma}\min_{\mathbf{w}}\overline{\text{VE}}(\mathbf{w})$.

### 4.2 DQN, Deadly Triad & L9 Opening Review Highlights (L6)
* **The Deadly Triad (Ch 11.3)**: **Function Approximation + Bootstrapping + Off-Policy Learning**. Any **two** together are stable (DP = Bootstrap + Off-Policy tabular; Linear MC = FA + Off-Policy no bootstrap; Linear Sarsa = FA + Bootstrap on-policy). Combining **all three** creates an unstable positive-feedback divergence loop.
* **DQN's Three Innovations (Explicitly Reviewed in L9 for Test B)**:
  1. **Frame Stacking**: Combines consecutive frames to restore velocity/direction (mitigates **Non-Markovian** single frames).
  2. **Experience Replay Buffer $\mathcal{D}$**: (a) Breaks temporal correlation & reuses expensive data, (b) averages error over mini-batches to stabilize NN training, (c) **decouples Action Selection (Actor) from Learning (Learner)**.
  3. **Target Network ($\mathbf{w}^-$)**: Frozen weights synced every $C$ steps so $Q$ stops chasing a moving target.
* **Major DQN Extensions**: Double DQN (Online selects $\arg\max$, Target evaluates), Prioritized Experience Replay ($P(i) \propto |\delta_i|^\alpha$), Dueling DQN ($V(s) + \text{centered } A(s,a)$), Rainbow. **DQN Limitation**: Purely reactive — cannot perform multi-step lookahead planning.

### 4.3 Model Learning, Dyna-Q & MCTS (L7)
* **Dyna-Q vs. Dyna-Q+ vs. Prioritized Sweeping**:
  * **Dyna-Q**: 1 real step $\to$ Direct Q-update + Model update $(S,A) \to (R,S')$ + $n$ simulated planning Q-updates from memory.
  * **Dyna-Q+**: Adds exploration bonus $R + \kappa\sqrt{\tau}$ ($\tau$ = steps since last real visit) during planning so changing environments/shortcuts are rediscovered.
  * **Prioritized Sweeping**: Uses priority queue ($|\delta| > \theta$) and backward predecessor lookup instead of wasteful uniform random planning.
* **MCTS Four Phases**: Selection (**UCT** $= Q(s,a) + c\sqrt{\ln N(s) / N(s,a)}$) $\to$ Expansion $\to$ Rollout Simulation $\to$ Backpropagation. **First method in course that selects actions without storing global Q-values or an explicit policy network.**

### 4.4 Policy Gradients & Actor-Critic (L8)
* **Three Reasons to Learn $\pi(a \mid s, \boldsymbol{\theta})$ Directly**:
  1. **Continuous Actions**: $\arg\max_a Q(s,a)$ is computationally intractable per step (note: L8 covered concept, skipped Ch 13.7 Gaussian nets).
  2. **Complexity**: $Q(s,a)$ takes $(N+K)$ inputs and can be far harder to represent than $\pi$.
  3. **Non-Markovian State Aliasing** (`short_corridor.py`): When distinct states $X_1, X_2$ alias onto observation $X$, value averaging yields $Q(X, A_1) \approx Q(X, A_2)$ (**50/50** trap), whereas direct policy optimization learns unequal probabilities (~59%/41%) for higher return.
* **Imitation Learning vs. RL**: Imitation (Claude Shannon heritage, paired `(state, expert_action)`) uses **Error-Based Gradient Descent** ($\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} - \alpha \nabla \text{Error}$); RL maximizes cumulative return $J(\boldsymbol{\theta})$ via **Performance-Based Gradient Ascent** ($\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \alpha \nabla_{\boldsymbol{\theta}} J(\boldsymbol{\theta})$).
* **REINFORCE $\to$ Learned Baseline $\to$ TD Actor-Critic**:
  * Pure REINFORCE flaws: (1) **High Latency** (wait until episode end $G_t$), (2) **Unrestrained Updates** (large $G_t$ shifts $\boldsymbol{\theta}$ even when already converged).
  * **Learned Baseline**: $\delta_t = G_t - V(S_t, \boldsymbol{\phi})$ acts as a brake when $\delta_t \approx 0$.
  * **TD Actor-Critic**: Replaces $G_t$ with 1-step target $R_{t+1} + \gamma V(S_{t+1}, \boldsymbol{\phi})$ ($V=0$ at terminal) for immediate online updates.
  * **Exam Sign Trap**: Both Actor ($\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \alpha_\theta \delta_t \nabla \ln \pi$) and Critic ($\boldsymbol{\phi} \leftarrow \boldsymbol{\phi} + \alpha_v \delta_t \nabla V$) use a **`+` sign** because differentiating MSE $\frac{1}{2}(G - V)^2$ w.r.t. $V$ brings out a `-` sign that cancels Gradient Descent's `-` sign!

### 4.5 Unified Latent World Models `H / G / F` (L9)
* **Why Encoder `H`**: Raw observations suffer from **trajectory self-intersection (State Aliasing)**. Frame Stacking is only the identity special case of `H`; in general, `H` applies a non-linear neural mapping to untangle trajectories in abstract latent state $s$ (*"fake knowledge"*).
* **Training `H` and `G` Without Latent Labels**: Environment **Reward `R`** (and optionally a Decoder reconstructing $o$) anchors the differentiable chain $o \to H(c) \to s \to G(\phi) \to (\hat{r}, s') \to F(\theta) \to (V, \pi)$ via the **Calculus Chain Rule**: $\nabla J = \frac{\partial J}{\partial F}\frac{\partial F}{\partial G}\frac{\partial G}{\partial H}\frac{\partial H}{\partial c}$.

| Feature | MuZero | Dreamer | TD-MPC2 |
| :--- | :--- | :--- | :--- |
| **Actor Action Selection** | Runs **MCTS** inside `H, G, F`; stores $(o, a, \pi_{\text{MCTS}}, V_{\text{MCTS}}, r)$ | **Simplest — NO MCTS**: encodes $o$ with `H`, samples directly from $F_\pi(s)$ | **Guided Random MPC**: scores $(a_1, a_2, a_3)$ via $r_1 + \gamma r_2 + \gamma^2 r_3 + \gamma^3 F_V(s_3)$, refines, executes **first action only** |
| **Observation Decoder?** | **No** | **Yes** ($s \to \hat{o}$) | **No** |
| **Policy Training (Learner)** | Unrolls contiguous sequences in `G`; matches $F_\pi$ to $\pi_{\text{MCTS}}$ & $F_V$ to $V_{\text{MCTS}}$ | Trains `H, G` with reward error + **Decoder**; runs **Imagination Actor-Critic / PG** inside `G` | **NO Policy Gradient**: differentiates $F_Q(s, F_\pi(s))$ w.r.t. $F_\pi$ directly via **Chain Rule** |

### 4.6 PPO, LLMs as Policy Networks, RLHF & DeepSeek GRPO (L10)
* **PPO Clipped Objective & 3-Process Architecture**:
  * $r_t(\boldsymbol{\theta}) = \frac{\pi_{\boldsymbol{\theta}}(A_t \mid S_t)}{\pi_{\boldsymbol{\theta}_{\text{old}}}(A_t \mid S_t)}$, $J^{\text{CLIP}} = \mathbb{E}[\min(r_t \cdot \text{Adv}_t, \text{clip}(r_t, 1-\epsilon, 1+\epsilon)\cdot \text{Adv}_t)]$. Compatible with either MC $G_t$ or TD Critic $\delta_t$.
  * **3 Multi-Timescale Processes**: (1) **Experiencer** (fast) $\to$ **Buffer B1** $\to$ (2) **Evaluator / Critic** (medium) computes $G$ or $\delta$ $\to$ **Buffer B2** $\to$ (3) **PPO Learner** (slow, batch) runs $K$ epochs on $N$ diverse samples and pushes $\boldsymbol{\theta}$ back to Process 1.
* **LLMs Mapped to RL Policy Networks**: Prompt $= S_0$; LLM $= \pi_{\boldsymbol{\theta}}$; token vocabulary $=$ discrete action space (stochastic sampling explains non-deterministic replies); concatenation $S_{t+1} = \text{concat}(S_t, A_t)$ until End-of-Response.
* **Three LLM Stages**: Imitation Pre-training (scaled Claude Shannon n-grams) $\to$ SFT (expensive human ideal answers) $\to$ **RLHF + PPO** (human comparisons train Reward NN $R_\psi$; PPO's clip keeps fine-tuning gentle so pre-trained knowledge isn't destroyed).
* **DeepSeek Innovations**: (1) **Mechanical / Algorithmic Checker** verifies formal math/logic steps deterministically instead of a human-trained Reward NN; (2) **GRPO** samples $M$ outputs per prompt, scores $(R_1, \dots, R_M)$, computes $\hat{A}_i = \frac{R_i - \mu}{\sigma + \epsilon_{\text{small}}}$, and feeds $\hat{A}_i$ into clipped PPO — **eliminating the billion-parameter Critic network**.

---

## 5. Master Mathematical Equation & Derivation Cheatsheet (Strictly Examinable)

### 5.1 Core Bellman & Update Equations

| Concept | Mathematical Formula |
| :--- | :--- |
| **Bellman Expectation ($v_\pi, q_\pi$)** | $v_\pi(s) = \sum_a \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)[r + \gamma v_\pi(s')]$, &nbsp; $q_\pi(s,a) = \sum_{s',r} p(s',r \mid s,a)[r + \gamma \sum_{a'} \pi(a'\mid s') q_\pi(s',a')]$ |
| **Bellman Optimality ($v_*, q_*$)** | $v_*(s) = \max_a \sum_{s',r} p(s',r \mid s,a)[r + \gamma v_*(s')]$, &nbsp; $q_*(s,a) = \sum_{s',r} p(s',r \mid s,a)[r + \gamma \max_{a'} q_*(s',a')]$ |
| **IIR / EWMA Non-Stationary Update** | $Q_{n+1} = Q_n + \alpha [R_n - Q_n] = (1-\alpha)^n Q_1 + \sum_{i=1}^n \alpha(1-\alpha)^{n-i} R_i$ |
| **Weighted Importance Sampling** | $\rho_{t:T-1} = \prod_{k=t}^{T-1} \frac{\pi(A_k \mid S_k)}{b(A_k \mid S_k)}$, &nbsp; $V(s) = \frac{\sum_i \rho_i G_i}{\sum_i \rho_i}$ |
| **TD Control Trio** | SARSA: $R + \gamma Q(S',A')$ &nbsp;\|&nbsp; Q-Learning: $R + \gamma \max_a Q(S',a)$ &nbsp;\|&nbsp; Expected SARSA: $R + \gamma \sum_a \pi(a\mid S')Q(S',a)$ |
| **Semi-Gradient TD(0)** | $\mathbf{w}_{t+1} = \mathbf{w}_t + \alpha [R_{t+1} + \gamma \hat{v}(S_{t+1},\mathbf{w}_t) - \hat{v}(S_t,\mathbf{w}_t)] \nabla_{\mathbf{w}} \hat{v}(S_t,\mathbf{w}_t)$ |
| **DQN Loss** | $L_i(\mathbf{w}_i) = \mathbb{E}_{(s,a,r,s')\sim\mathcal{D}}\big[(r + \gamma \max_{a'} Q(s',a';\mathbf{w}_i^-) - Q(s,a;\mathbf{w}_i))^2\big]$ |
| **MCTS UCT Selection** | $a^* = \arg\max_a \left[ Q(s,a) + c\sqrt{\frac{\ln N(s)}{N(s,a)}} \right]$ |
| **TD Actor-Critic** | $\delta_t = R_{t+1} + \gamma V(S_{t+1},\boldsymbol{\phi}) - V(S_t,\boldsymbol{\phi})$; &nbsp; $\boldsymbol{\phi} \leftarrow \boldsymbol{\phi} + \alpha_v \delta_t \nabla_{\boldsymbol{\phi}} V$; &nbsp; $\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \alpha_\theta \delta_t \nabla_{\boldsymbol{\theta}} \ln \pi(A_t\mid S_t,\boldsymbol{\theta})$ |
| **PPO & GRPO** | $J^{\text{CLIP}} = \mathbb{E}[\min(r_t \text{Adv}_t, \text{clip}(r_t, 1-\epsilon, 1+\epsilon)\text{Adv}_t)]$; &nbsp; $\hat{A}_i = \frac{R_i - \mu}{\sigma + \epsilon_{\text{small}}}$ |

### 5.2 Key Examinable Proofs & Derivations

1. **Policy Improvement Theorem (Ch 4.2)** — *Goal: show $q_\pi(s, \pi'(s)) \ge v_\pi(s) \ \forall s \implies v_{\pi'}(s) \ge v_\pi(s)$*:
   $$v_\pi(s) \le q_\pi(s, \pi'(s)) = \mathbb{E}_{\pi'}[R_{t+1} + \gamma v_\pi(S_{t+1}) \mid S_t=s] \le \mathbb{E}_{\pi'}[R_{t+1} + \gamma q_\pi(S_{t+1}, \pi'(S_{t+1})) \mid S_t=s] \le \dots \le v_{\pi'}(s)$$
   *(Cantonese trick: 骨牌式一路將最尾個 $v_\pi$ 用不等式換成 $q_\pi$ 再展開，推到無限步即變成 $v_{\pi'}$！)*

2. **Why Importance Sampling Stays Model-Free (Ch 5.5)**:
   $$\rho_{t:T-1} = \frac{\prod_{k=t}^{T-1} \pi(A_k \mid S_k) \, p(S_{k+1} \mid S_k, A_k)}{\prod_{k=t}^{T-1} b(A_k \mid S_k) \, p(S_{k+1} \mid S_k, A_k)} = \prod_{k=t}^{T-1} \frac{\pi(A_k \mid S_k)}{b(A_k \mid S_k)}$$
   Unknown transition dynamics $p(S_{k+1} \mid S_k, A_k)$ appear identically in numerator and denominator and cancel completely.

3. **Why Both Actor & Critic Use `+` Signs (L8)**:
   * Critic minimizes $L(\boldsymbol{\phi}) = \frac{1}{2}(G_{\text{est}} - V(S_t, \boldsymbol{\phi}))^2$. Taking Gradient Descent $\boldsymbol{\phi} \leftarrow \boldsymbol{\phi} - \alpha_v \nabla_{\boldsymbol{\phi}} L$ yields $-\big(-(G_{\text{est}} - V)\nabla_{\boldsymbol{\phi}} V\big) = +\alpha_v \delta_t \nabla_{\boldsymbol{\phi}} V(S_t, \boldsymbol{\phi})$.
   * Actor performs Gradient Ascent on performance $J(\boldsymbol{\theta})$, so $\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \alpha_\theta \delta_t \nabla_{\boldsymbol{\theta}} \ln \pi(A_t \mid S_t, \boldsymbol{\theta})$ also uses `+`.

---

## 6. Test B Algorithm Diagnostic Tree (L1–L10 Scope)

```mermaid
flowchart TD
    Start["RL Problem in APS1080 (L1-L10)"] --> KnownModel{"Exact model p(s',r | s,a) known?"}
    KnownModel -- "Yes" --> DP["DP: Policy Iteration / Value Iteration (L2)"]
    KnownModel -- "No (Model-Free / Learned Model)" --> StateSize{"Small discrete states?"}
    StateSize -- "Yes (Tabular)" --> WaitEnd{"Full episodes only or online step-by-step?"}
    WaitEnd -- "Full episode unbiased" --> MC["Monte Carlo + Q(s,a) / Weighted IS (L3)"]
    WaitEnd -- "Step-by-step / continuing" --> TD["SARSA / Q-Learning / Expected SARSA (L4)"]
    StateSize -- "No (Continuous / Pixels)" --> MultiStep{"Need multi-step planning or aliased/continuous actions?"}
    MultiStep -- "Reactive discrete actions" --> DQN["DQN: Frame Stack + Replay Buffer + Target Net (L6)"]
    MultiStep -- "Sample efficiency / tree lookahead" --> L7["Dyna-Q(+)/Prioritized Sweeping or MCTS+UCT (L7)"]
    MultiStep -- "Continuous actions / State Aliasing" --> L8["Policy Gradient / TD Actor-Critic (L8)"]
    MultiStep -- "Aliased trajectories + strategic planning" --> L9["Latent H/G/F: MuZero / Dreamer / TD-MPC2 (L9)"]
    MultiStep -- "Smooth fine-tuning / LLMs / No Critic" --> L10["PPO Clipping (RLHF) or DeepSeek GRPO (L10)"]
```
