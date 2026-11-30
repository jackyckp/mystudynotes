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

### 4.1 L1–L5 Deep Foundations Check
* **Evaluative vs. Instructive Feedback (L1)**: Evaluative feedback only scores the *taken* action ($R_{t+1}$) rather than giving the ground-truth optimal action (as in Supervised Learning). Because unexplored actions might yield higher returns, trial-and-error exploration ($\epsilon$-greedy) is mandatory.
* **Bandits IIR / EWMA Filter & Robbins-Monro (L1 & L4)**:
  * Stationary average $\alpha_n = 1/n$ satisfies both Robbins-Monro conditions ($\sum \alpha_n = \infty$, $\sum \alpha_n^2 = \pi^2/6 < \infty$), guaranteeing convergence in stationary bandits—but **petrifies** in non-stationary environments as $1/n \to 0$.
  * Constant step size $\alpha \in (0, 1]$ acts as a 1st-order **IIR low-pass filter / EWMA**: $Q_{n+1} = (1-\alpha)^n Q_1 + \sum_{i=1}^n \alpha(1-\alpha)^{n-i} R_i$. It intentionally violates $\sum \alpha^2 < \infty$ so the agent tracks drifting statistics continuously.
* **Bellman Expectation vs. Optimality & Action Selection (L1)**: Expectation equations are **linear** ($\mathbf{v}_\pi = (\mathbf{I} - \gamma \mathbf{P}_\pi)^{-1}\mathbf{r}_\pi$, $O(|\mathcal{S}|^3)$ infeasible for large MDPs); Optimality equations are **non-linear** ($\max_a$) requiring DP iteration. Extracting $\pi_*$ from $v_*$ still needs model $p(s',r \mid s,a)$ for 1-step lookahead; extracting from $q_*$ is **model-free** ($\arg\max_a q_*(s,a)$).
* **DP: Policy Iteration vs. Value Iteration & GPI (L2)**:
  * **Policy Evaluation** sweeps until $\Delta = \max_s |v(s) - v_{\text{old}}(s)| < \theta$; **In-Place** (one-array) overwrites $V(s)$ immediately, cutting memory by 50% and roughly doubling convergence speed over two-array.
  * **Policy Iteration** alternates full evaluation until convergence and greedy improvement until `policy-stable = true`. **Value Iteration** truncates evaluation to a **single sweep** ($k=1$) using Bellman Optimality ($\max_a$).
  * **GPI**: Evaluation ($V \to v_\pi$) and Improvement ($\pi \to \text{greedy}(V)$) interact at any granularity; their only joint fixed point is $(v_*, \pi_*)$. DP runs in polynomial $O(mn^2)$ vs. brute force $O(m^n)$ policy search.
* **Monte Carlo Methods & Importance Sampling (L3)**:
  * **Mandatory $Q(s,a)$**: Without $p(s',r\mid s,a)$, $V(s)$ cannot support greedy action selection, so model-free control must estimate $Q(s,a)$.
  * **Exploration**: Exploring Starts (unrealistic physically) $\to$ On-Policy $\epsilon$-soft ($\pi(a\mid s) \ge \epsilon/|\mathcal{A}(s)|$) $\to$ Off-Policy Importance Sampling (Coverage: $\pi(a\mid s) > 0 \implies b(a\mid s) > 0$).
  * **Ordinary vs. Weighted IS**: Unknown $p(S_{k+1} \mid S_k, A_k)$ cancels out in $\rho_{t:T-1}$. Ordinary IS is unbiased but has potentially infinite variance; **Weighted IS** has slight finite-sample bias (zero asymptotically) and bounded low variance. In Off-Policy MC Control backward loops, if $A_t \neq \pi(S_t)$ (deterministic greedy $\pi$), $W$ becomes $0$, so you **must `break` out of the inner episode loop immediately**.
* **TD(0), Control Trio & Cliff Walking (L4)**:
  * **Four Pitfalls of Requiring Full Episodes**: (1) No real-time control, (2) arbitrary horizon truncation, (3) cannot handle continuing tasks, (4) **Mobile Robot Self-Damage Paradox** (cannot require a robot to crash into a terminal failure state before learning).
  * **Expected SARSA Equivalence**: Weighted target $\sum_a \pi(a \mid S') Q(S',a)$ removes random-$A'$ sampling variance; when $\pi$ is deterministic greedy, it collapses mathematically to Q-Learning ($\max_a$).
  * **Cliff Walking Trap ($\epsilon = 0.1$)**: **Q-Learning** learns the optimal risky cliff-edge path (poor online return $\approx -45$ due to $\epsilon$ falls); **SARSA** accounts for its own $\epsilon$-exploration and learns the safe upper detour (higher online return $\approx -20$). When $\epsilon \to 0$, both converge to the edge path.
* **Function Approximation, Semi-Gradient & Tile Coding (L5)**:
  * **VE Objective & Semi-Gradient Trap**: $\overline{\text{VE}}(\mathbf{w}) = \sum_s \mu(s)[v_\pi(s) - \hat{v}(s,\mathbf{w})]^2$. MC ($U_t = G_t$) is unbiased and **true gradient descent**; TD(0) ($U_t = R_{t+1} + \gamma \hat{v}(S_{t+1},\mathbf{w}_t)$) is **semi-gradient** because we drop $\nabla_{\mathbf{w}} U_t$ and differentiate only $\hat{v}(S_t,\mathbf{w}_t)$.
  * **Linear TD Fixed Point**: When feature matrix $\mathbf{X}$ has full column rank and $\gamma < 1$, $\mathbf{A} = \mathbf{X}^T\mathbf{D}(\mathbf{I}-\gamma\mathbf{P}_\pi)\mathbf{X}$ is positive definite, guaranteeing convergence to $\mathbf{w}_{\text{TD}} = \mathbf{A}^{-1}\mathbf{b}$ with $\overline{\text{VE}}(\mathbf{w}_{\text{TD}}) \le \frac{1}{1-\gamma}\min_{\mathbf{w}}\overline{\text{VE}}(\mathbf{w})$.
  * **Tile Coding**: $m$ offset grids give sparse binary $\mathbf{x}(s)$ with exact $m$ ones; inner product $\mathbf{w}^T\mathbf{x}(s)$ sums $m$ weights with zero matrix multiplication; step-size rule of thumb $\alpha = \frac{1}{\tau \cdot m}$.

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

---

## 7. Complete Sample Test B Long-Answer Questions & Full-Mark Model Answers

> [!TIP]
> **How to use this Question Bank (90-Min Text Box Strategy)**:
> Write complete explanations connecting **why the limitation hurts -> exact mechanism / equation -> gradient or signal flow -> trade-off / when the simpler method wins**. Never write untaught buzzwords (`DPO`, `ReAct`, `Reflexion`, `ToT`, `MCP`, `Ha & Schmidhuber`, `TD(λ)`).

---

### Sample Q1 (Last Year's Master Theme): Full L1 → L10 Progression (`i = 2 to 10`)

> **Prompt**: Explain how the reinforcement learning methods taught in Lectures 1 through 10 form a coherent, incremental progression rather than an unrelated list of algorithms. For each major transition across Lectures 1–10: (1) identify the concrete limitation of Lecture $i-1$, (2) explain the key mechanism introduced in Lecture $i$ that overcomes it, and (3) describe one realistic scenario where you would still choose Lecture $i-1$ over Lecture $i$.

**High-Mark Checklist**:
* Cover every single transition from L1/L2 through L10 without skipping intermediate steps.
* Mention `Q(s,a)` vs `V(s)` in L3, Bootstrapping in L4, Deadly Triad + DQN's 3 pillars in L5/L6, Dyna-Q vs MCTS in L7, State Aliasing / 3 Policy motivations + Actor-Critic in L8, `H/G/F` Chain Rule in L9, PPO Clipping + LLM RLHF + GRPO in L10.
* Explicitly state *when to still prefer* `i-1` at every transition.

**Full-Mark Model Answer**:
Each lecture in APS1080 introduces targeted increments to resolve a specific failure mode of the prior approach:

1. **Bandits / MDPs (L1) → Dynamic Programming (L2)**: Multi-armed bandits only model single-state, non-associative problems where actions do not trigger state transitions, and solving non-linear Bellman Optimality equations analytically is intractable. Dynamic Programming (Policy Iteration, Value Iteration, and Generalized Policy Iteration) solves multi-state finite MDPs iteratively using known dynamics $p(s',r \mid s,a)$ to sweep expectations and improve policies greedily in polynomial time. *Prefer L1 Bandits* when the problem truly has a single stationary or drifting context with no state transitions (simpler, zero dynamics modeling).
2. **DP (L2) → Monte Carlo Methods (L3)**: DP breaks completely when the full environment transition model $p(s', r \mid s, a)$ is unavailable. Monte Carlo removes the model assumption by averaging empirical returns $G_t$ from sampled full episodes. Because greedy lookahead $\arg\max_a \sum p[r + \gamma v]$ is impossible without $p$, MC estimates action values $Q(s,a)$ instead of $V(s)$, ensuring exploration via Exploring Starts, $\epsilon$-soft policies, or Off-Policy Weighted Importance Sampling (where unknown $p$ cancels in the ratio $\rho$). *Prefer L2 DP* when exact dynamics are known on a manageable state space, giving exact zero-variance solutions without trial-and-error risk.
3. **MC (L3) → Temporal-Difference Learning (L4)**: MC suffers from high variance, must wait until episode termination (violating real-time control and causing the mobile robot self-damage paradox), and fails on continuing tasks. TD(0) combines model-free sampling with DP-style bootstrapping ($R_{t+1} + \gamma V(S_{t+1})$) to update online every single step with much lower variance, producing SARSA (on-policy), Q-Learning (off-policy $\max_a$), and Expected SARSA (policy-weighted expectation cutting $A'$ variance). *Prefer L3 MC* when episodes are very short, strictly unbiased return estimates are required, or transitions significantly violate the Markov assumption.
4. **Tabular TD (L4) → Function Approximation & DQN (L5–L6)**: Lookup tables hit the Curse of Dimensionality in continuous or high-dimensional pixel spaces and provide zero generalization across neighboring states. L5 introduces parameterized $\hat{v}(s, \mathbf{w})$ and Semi-Gradient SGD (with Tile Coding); L6 adds action-value control and stabilizes the **Deadly Triad** (Function Approximation + Bootstrapping + Off-Policy) in DQN via **Frame Stacking** (mitigating non-Markovian single frames), an **Experience Replay Buffer** (sample reuse, mini-batch error averaging, and decoupling action selection from learning), and a frozen **Target Network**. *Prefer L4 Tabular RL* on small discrete spaces where exact tables guarantee convergence without approximation error or divergence risk.
5. **DQN (L6) → Model Learning & Planning: Dyna-Q & MCTS (L7)**: Pure model-free DQN wastes expensive real environment samples and is purely reactive—it cannot plan multi-step futures. L7 learns an internal sample model $(s,a) \to (r, s')$: **Dyna-Q** (and Dyna-Q+ / Prioritized Sweeping) generates simulated experience during idle planning steps to propagate values rapidly, while **MCTS with UCT** builds a lookahead search tree at decision time to select actions without learning global $Q$-values. *Prefer L6 DQN* when environment dynamics are too noisy/complex to model accurately and reactive control suffices.
6. **Value/Model Methods (L7) → Direct Policy Learning & Actor-Critic (L8)**: Deriving a policy via $\arg\max_a Q(s,a)$ fails on continuous action spaces, $Q(s,a)$ over $(N+K)$ dimensions can be far harder to fit than $\pi(a \mid s)$, and under **State Aliasing** (Non-Markovian observations), value averaging traps the agent in a suboptimal 50/50 tie. Policy Gradient directly trains $\pi(a \mid s, \boldsymbol{\theta})$ via performance Gradient Ascent on return $J(\boldsymbol{\theta})$. Adding a learned Critic baseline $V(s,\boldsymbol{\phi})$ eliminates REINFORCE's unrestrained variance via $\delta_t = G_t - V(S_t)$, and TD bootstrapping removes episode-end latency (TD Actor-Critic). *Prefer L6/L7 value or MCTS methods* on discrete problems where $Q$-fitting is straightforward and off-policy Replay Buffer sample reuse is critical.
7. **Reactive RL / Raw Observation Space (L8) → Learned Latent Dynamics `H/G/F` (L9)**: Raw observation space suffers from trajectory self-intersection (aliasing), true physics $P$ is hard to specify, and DQN lacks multi-step strategic planning. L9 unifies Value, Model, and Policy via an encoder $H$ that separates aliased trajectories in an abstract latent state $s$, a latent dynamics/reward model $G$, and heads $F$—trained end-to-end via the **calculus chain rule** anchored on real rewards $R$ (MuZero, Dreamer, TD-MPC2). *Prefer L6/L8 model-free methods* on simple reactive tasks where planning tree/imagination overhead is unnecessary.
8. **Standard PG / Actor-Critic (L9) → PPO, LLMs as Policy Networks, RLHF & GRPO (L10)**: Unconstrained policy gradient steps can abruptly collapse trained policies or LLMs; supervised fine-tuning (SFT) requires costly human-written demonstrations; and standard Actor-Critic PPO on billion-parameter LLMs requires an equally huge Critic network. **PPO** constrains step size via the clipped probability ratio $r_t \in [1-\epsilon, 1+\epsilon]$ in a 3-process buffered architecture. Modeling an LLM as a discrete token policy network allows **RLHF + PPO** against a human-trained Reward NN $R_\psi$. Finally, DeepSeek replaces $R_\psi$ with a deterministic **mechanical verifier** on verifiable domains and eliminates the Critic entirely via **GRPO**, computing group-normalized advantages $\hat{A}_i = (R_i - \mu)/(\sigma + \epsilon_{\text{small}})$ across $M$ sampled responses. *Prefer SFT* when cheap ideal `(prompt, response)` pairs are plentiful, or standard Actor-Critic PPO when the Critic is small enough to afford.

---

### Sample Q2 (L1–L4 Core Foundations): IIR Filtering, Model-Free $Q(s,a)$, Weighted IS & Cliff Walking

> **Prompt**: Answer the following foundational questions connecting Lectures 1–4:
> (a) Explain why constant step-size $\alpha$ succeeds in non-stationary problems where sample averaging ($\alpha_n = 1/n$) fails, framing your answer in terms of the IIR / EWMA view and Robbins-Monro conditions.
> (b) Why must Model-Free Monte Carlo control learn action-values $Q(s,a)$ rather than $V(s)$, and how does Off-Policy Importance Sampling remain model-free despite unknown transition probabilities $p(S_{k+1} \mid S_k, A_k)$? Why is Weighted IS preferred over Ordinary IS, and why must the backward update loop exit (`break`) once $A_t \neq \pi(S_t)$?
> (c) Contrast SARSA, Q-Learning, and Expected SARSA in the Cliff Walking environment under $\epsilon = 0.1$, and state the exact condition under which Expected SARSA becomes mathematically identical to Q-Learning.

**Full-Mark Model Answer**:
* **(a) Constant $\alpha$ vs. $1/n$**: Sample averaging weights every historical reward equally ($1/n$) and satisfies both Robbins-Monro convergence criteria ($\sum \alpha_n = \infty$, $\sum \alpha_n^2 < \infty$), guaranteeing convergence to a fixed stationary mean. However, if reward distributions drift over time, $\alpha_n = 1/n \to 0$ makes new observations negligible, causing the estimator to "petrify" on outdated history. Constant step-size $Q_{n+1} = Q_n + \alpha[R_n - Q_n]$ expands into an exponentially weighted moving average (a 1st-order **IIR low-pass filter**): $Q_{n+1} = (1-\alpha)^n Q_1 + \sum_{i=1}^n \alpha(1-\alpha)^{n-i} R_i$. By intentionally violating $\sum \alpha^2 < \infty$, recent rewards always carry weight $\alpha$ while old rewards decay as $(1-\alpha)^{n-i}$, enabling continuous adaptation to drift while smoothing high-frequency noise.
* **(b) Mandatory $Q(s,a)$ & Importance Sampling**: Evaluating greedy control from $V(s)$ requires computing $\arg\max_a \sum_{s',r} p(s',r \mid s,a)[r + \gamma V(s')]$, which is impossible when $p$ is unknown; estimating $Q(s,a)$ lets the agent select $\arg\max_a Q(s,a)$ directly without a model. In Off-Policy Importance Sampling (using soft behavior policy $b$ to evaluate target policy $\pi$), the trajectory probability ratio is $\frac{\prod_k \pi(A_k \mid S_k) p(S_{k+1} \mid S_k, A_k)}{\prod_k b(A_k \mid S_k) p(S_{k+1} \mid S_k, A_k)}$. The unknown environment factors $p(S_{k+1} \mid S_k, A_k)$ cancel cleanly, leaving $\rho_{t:T-1} = \prod_{k=t}^{T-1} \frac{\pi(A_k \mid S_k)}{b(A_k \mid S_k)}$ completely model-free. **Weighted IS** divides by the cumulative weight $\sum \rho_i$ rather than count $n$, trading tiny vanishing finite-sample bias for bounded, dramatically lower variance (whereas Ordinary IS variance can blow up to infinity). In backward Off-Policy MC Control, target $\pi(S_t)$ is deterministic greedy, so if behavior action $A_t \neq \pi(S_t)$, then $\pi(A_t \mid S_t) = 0$, zeroing out the cumulative weight $W$ for all earlier timesteps $k < t$—making further backward updates zero and mandating an immediate `break`.
* **(c) TD Control Comparison**: In Cliff Walking with $\epsilon = 0.1$, **Q-Learning** updates off-policy toward $\max_a Q(S_{t+1}, a)$ (the greedy optimal edge path), ignoring occasional $\epsilon$ slips and therefore suffering poor online performance ($\approx -45$) as random moves drop it off the cliff. **SARSA** updates on-policy using the actual sampled $A_{t+1}$ under $\epsilon$-greedy behavior, explicitly pricing in exploration risk and learning a safer upper detour with superior online reward ($\approx -20$). **Expected SARSA** removes single-sample variance of $A_{t+1}$ by taking the policy-weighted expectation $\sum_a \pi(a \mid S_{t+1}) Q(S_{t+1}, a)$ and outperforms SARSA. Whenever target policy $\pi$ is deterministic greedy ($\pi(a^* \mid S_{t+1}) = 1$, $0$ elsewhere), $\sum_a \pi(a \mid S_{t+1}) Q(S_{t+1}, a) = \max_a Q(S_{t+1}, a)$, making Expected SARSA mathematically identical to Q-Learning.

> 💡 **粵語應試貼士**：遇到 Ch 5/6 題目一定要同時寫出 **p 喺分子分母約簡**、**Ordinary vs Weighted IS 方差對比**、同埋 **`A_t ≠ π(S_t)` 即 `break`** 三個得分關鍵詞。

---

### Sample Q3 (L5–L6 Core): Semi-Gradient TD, Tile Coding, Deadly Triad & DQN Decoupling

> **Prompt**: (a) Why is Monte Carlo Function Approximation classified as *true gradient descent* on $\overline{\text{VE}}(\mathbf{w})$, whereas TD(0) Function Approximation is called a *semi-gradient* method?
> (b) Define the **Deadly Triad** and state why any two of its components remain safe while all three combined can diverge.
> (c) Explain the three core mechanisms of DQN—specifically emphasizing the **Replay Buffer decoupling** and **Frame Stacking** highlighted in L9's review—and identify DQN's major limitation on planning tasks.

**Full-Mark Model Answer**:
* **(a) True Gradient vs. Semi-Gradient**: Parameterized MSE minimizes $\overline{\text{VE}}(\mathbf{w}) = \sum_s \mu(s)[v_\pi(s) - \hat{v}(s,\mathbf{w})]^2$, giving ideal update $\mathbf{w} \leftarrow \mathbf{w} + \alpha[v_\pi(S_t) - \hat{v}(S_t,\mathbf{w})]\nabla_{\mathbf{w}}\hat{v}(S_t,\mathbf{w})$. When replacing true $v_\pi(S_t)$ with sample return $G_t$ in MC, $G_t$ is unbiased ($\mathbb{E}[G_t \mid S_t] = v_\pi(S_t)$) and does **not** depend on $\mathbf{w}$, so MC performs genuine SGD and converges to a local optimum. In TD(0), however, the bootstrapped target $U_t = R_{t+1} + \gamma \hat{v}(S_{t+1}, \mathbf{w}_t)$ depends explicitly on $\mathbf{w}_t$. A full gradient of $[U_t - \hat{v}(S_t, \mathbf{w})]^2$ would differentiate both $\hat{v}(S_{t+1}, \mathbf{w})$ and $\hat{v}(S_t, \mathbf{w})$, yet TD(0) drops $\nabla_{\mathbf{w}} U_t$ and differentiates only the current prediction $\hat{v}(S_t,\mathbf{w})$—hence *semi-gradient*.
* **(b) The Deadly Triad**: Instability/divergence arises whenever all three elements combine: (1) **Function Approximation** (generalizing shared weights $\mathbf{w}$ across states), (2) **Bootstrapping** (updating toward successor estimates), and (3) **Off-Policy Learning** (behavior distribution differs from target stationary distribution). Any two alone remain stable: DP has Bootstrapping + Off-Policy on an exact table (no FA generalization leakage); Linear MC has FA + Off-Policy without Bootstrapping (targets grounded by real $G_t$); Linear Sarsa has FA + Bootstrapping on-policy (errors corrected along visited distribution). Combining all three forms a positive-feedback spiral where overestimation at state $A$ leaks to $B$ via FA, and $B$'s inflated value bootstraps back into $A$.
* **(c) DQN Mechanisms & Planning Limitation**: Deep Q-Networks tame the Deadly Triad on raw Atari pixels using three mechanisms:
  1. **Frame Stacking**: Stacks $k$ consecutive image frames (e.g., 4 frames) so motion velocity and trajectory direction are observable, mitigating the **Non-Markovian** ambiguity of a single static screen.
  2. **Experience Replay Buffer ($\mathcal{D}$)**: Stores transitions $(s_t, a_t, r_{t+1}, s_{t+1})$ and samples uniform random mini-batches during training. This breaks strong temporal correlation between consecutive frames (restoring SGD i.i.d. assumptions), reuses costly transitions, averages TD errors over mini-batches to stabilize deep network gradients, and **decouples Action Selection (Actor) from Learning (Learner)** so the learner fits objective dynamics rather than chasing recent behavior correlation.
  3. **Target Network ($\mathbf{w}^-$)**: Freezes target weights for $C$ steps while computing $r + \gamma \max_{a'} Q(s',a';\mathbf{w}^-)$, eliminating moving-target oscillation.
  *Limitation*: DQN learns strictly reactive state-action values and cannot explicitly look ahead or plan multi-step action sequences on strategic domains.

---

### Sample Q4 (L7 Core): Dyna-Q, Dyna-Q+, Prioritized Sweeping & MCTS with UCT

> **Prompt**: (a) Explain how the Dyna-Q architecture unifies model-free learning and model-based planning, and explain why uniform random planning in Dyna-Q degrades both in computational efficiency and in non-stationary environments (and how Prioritized Sweeping and Dyna-Q+ respectively fix these issues).
> (b) Walk through the four phases of Monte Carlo Tree Search (MCTS), state the UCT selection formula, and explain how MCTS differs fundamentally from Q-Learning and Dyna-Q.

**Full-Mark Model Answer**:
* **(a) Dyna-Q, Prioritized Sweeping & Dyna-Q+**:
  * **Dyna-Q Loop**: Each real transition $(S_t, A_t, R_{t+1}, S_{t+1})$ triggers three updates: (1) Direct RL Q-update from real experience, (2) Model learning $\text{Model}(S_t, A_t) \leftarrow (R_{t+1}, S_{t+1})$ (a sample model), and (3) $n$ Planning steps sampling visited $(S,A)$ pairs from memory, querying $(R, S') = \text{Model}(S,A)$, and executing simulated Q-updates. Even moderate $n$ ($n=5, 50$) spreads terminal rewards backward rapidly across orders of magnitude fewer real environment interactions.
  * **Efficiency Fix (Prioritized Sweeping)**: Uniformly sampling visited memory wastes compute on transitions where $\delta = 0$. Prioritized Sweeping ranks transitions in a priority queue by $|\delta| = |R + \gamma \max_a Q(S',a) - Q(S,A)| > \theta$. After popping and updating the highest-priority $(S,A)$, it queries the model backward for predecessor pairs $(\bar{S}, \bar{A})$ leading into $S$ and enqueues them if their new priority exceeds $\theta$, focusing backups along causal chains.
  * **Non-Stationary Fix (Dyna-Q+)**: If a sudden shortcut opens in the environment, old high $Q$-values steer the agent away from previously blocked paths, leaving the learned model stale. Dyna-Q+ augments planning rewards with $R_{\text{bonus}} = R + \kappa \sqrt{\tau}$, where $\tau$ is steps elapsed since $(s,a)$ was last tried in real interaction. Rising $\sqrt{\tau}$ inflates simulated returns of neglected states until greedy action selection revisits and updates stale paths.
* **(b) MCTS Phases & Architectural Difference**: MCTS performs **decision-time planning** at root state $s$ over four repeating phases until compute budget expires:
  1. **Selection**: Descend from root via **UCT**: $a^* = \arg\max_a \left[Q(s,a) + c\sqrt{\frac{\ln N(s)}{N(s,a)}}\right]$, balancing high mean rollout return $Q(s,a)$ against less-visited branches (high $\sqrt{\ln N(s)/N(s,a)}$).
  2. **Expansion**: Create one or more child nodes from an unexpanded leaf state.
  3. **Simulation (Rollout)**: Run a fast default/random rollout policy from the new node to a terminal return $R$.
  4. **Backpropagation**: Propagate $R$ back up the selected path, incrementing $N(s,a)$ and updating average $Q(s,a)$.
  *Fundamental Difference*: Unlike Tabular Q-Learning, DQN, or Dyna-Q, MCTS does **not** maintain or learn a global $Q$-table across the entire state space (impossible in Go with $\sim 10^{170}$ states) and needs no explicit policy network—it computes action values locally on the fly at decision time and discards/shifts the tree afterward.

---

### Sample Q5 (L8 Core): Policy Gradients, State Aliasing & TD Actor-Critic Sign Derivation

> **Prompt**: (a) Give the three reasons from Lecture 8 why learning a policy neural network $\pi(a \mid s, \boldsymbol{\theta})$ directly can outperform value-based $\arg\max_a Q(s,a)$. Explain the Non-Markovian **State Aliasing** example concretely.
> (b) Contrast Imitation Learning with Policy Gradient RL in terms of data labels, optimization objective, and update sign.
> (c) Identify the two flaws of pure Monte Carlo REINFORCE, explain how Learned Baseline and TD Actor-Critic fix them, and prove why **both** the Actor and Critic updates carry a `+` sign.

**Full-Mark Model Answer**:
* **(a) Three Reasons for Direct Policy Learning**:
  1. **Continuous Action Spaces**: Finding $\arg\max_a Q(s,a)$ requires solving a continuous optimization problem at every timestep, whereas a parameterized policy outputs actions/distributions directly.
  2. **Representation Complexity**: $Q(s,a)$ takes concatenated state and action $(N+K)$ dimensions and estimates long-horizon returns, which can be far more complex than representing the optimal decision boundary $\pi(a \mid s)$ directly.
  3. **Non-Markovian / State Aliasing**: In partially observable settings (e.g., card games vs. full-board chess, or `short_corridor.py`), two distinct hidden states $X_1$ (where $A_2$ is optimal) and $X_2$ (where $A_1$ is optimal) produce identical observations $X$. Value-based methods average returns across $X$, forcing $Q(X, A_1) \approx Q(X, A_2)$ and trapping the agent in a suboptimal **50/50** policy. Direct policy optimization tunes continuous stochastic probabilities (e.g., ~59%/41%) to achieve strictly higher expected return.
* **(b) Imitation Learning vs. Policy Gradient RL**: Imitation Learning (rooted in Claude Shannon's next-symbol prediction and used in robotics/LLM pretraining) learns from paired `(state, expert_action)` supervision, minimizing prediction error via **Error-Based Gradient Descent** ($\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} - \alpha \nabla \text{Error}$). RL lacks ground-truth action labels and cannot optimize immediate reward alone (like capturing pieces in chess only to get checkmated); instead it maximizes expected cumulative return $J(\boldsymbol{\theta}) = v_\pi(s_0)$ via **Performance-Based Gradient Ascent** ($\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \alpha \nabla_{\boldsymbol{\theta}} J(\boldsymbol{\theta})$).
* **(c) REINFORCE Flaws, Fixes & `+` Sign Proof**:
  * *Flaw 1 (High Variance / Unrestrained Updates)*: Pure REINFORCE updates $\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \alpha G_t \nabla_{\boldsymbol{\theta}} \ln \pi(A_t \mid S_t, \boldsymbol{\theta})$. Even after converging, large $G_t$ from naturally favorable states triggers huge destabilizing parameter shifts. **Fix (Learned Baseline)**: Introduce Critic $V(s,\boldsymbol{\phi})$ and scale by Advantage $\delta_t = G_t - V(S_t,\boldsymbol{\phi})$, so updates brake to zero whenever returns match expectations ($\delta_t \approx 0$).
  * *Flaw 2 (High Latency)*: Full MC return $G_t$ forces waiting until episode termination. **Fix (TD Actor-Critic)**: Substitute 1-step bootstrapped target $G_{\text{est}} = R_{t+1} + \gamma V(S_{t+1},\boldsymbol{\phi})$ (with $V=0$ at terminal states), making $\delta_t$ the per-step TD error for immediate online updates.
  * *Why Both Updates Have `+`*: The **Actor** maximizes $J(\boldsymbol{\theta})$ via Gradient Ascent, giving $+$. The **Critic** performs Gradient Descent (`-`) on squared error $L(\boldsymbol{\phi}) = \frac{1}{2}(G_{\text{est}} - V(S_t,\boldsymbol{\phi}))^2$; differentiating $-V$ introduces a negative factor: $\nabla_{\boldsymbol{\phi}} L = -(G_{\text{est}} - V(S_t,\boldsymbol{\phi}))\nabla_{\boldsymbol{\phi}} V = -\delta_t \nabla_{\boldsymbol{\phi}} V$. Subtracting a negative gradient yields `+`: $\boldsymbol{\phi} \leftarrow \boldsymbol{\phi} + \alpha_v \delta_t \nabla_{\boldsymbol{\phi}} V(S_t,\boldsymbol{\phi})$.

---

### Sample Q6 (L9 Core): Unified Latent `H / G / F`, Chain Rule & MuZero vs. Dreamer vs. TD-MPC2

> **Prompt**: In Lecture 9's unified `H / G / F` latent-dynamics architecture:
> (a) Why is raw observation space insufficient for dynamics modeling, what is the role of encoder `H` beyond DQN's Frame Stacking, and how are `H` and `G` trained despite abstract latent state `s` having no ground-truth label?
> (b) Compare **MuZero**, **Dreamer**, and **TD-MPC2** on (i) Actor action selection, (ii) presence of an observation decoder, and (iii) how the Learner updates policy $F_\pi$.

**Full-Mark Model Answer**:
* **(a) Encoder `H` & Chain Rule Training**: Raw observation space (`O`-space) exhibits **trajectory self-intersection / state aliasing** (e.g., identical static pixels can correspond to opposite motion histories). While Frame Stacking acts as an identity special case of `H`, in general `H(c)` learns a non-linear neural transformation that untangles colliding trajectories inside an abstract latent space $s$. Although no physical ground-truth label exists for $s$, the environment furnishes real rewards $R$ (and next observations $o'$). Because $o \xrightarrow{H(c)} s \xrightarrow{G(\phi)} (\hat{r}, s') \xrightarrow{F(\theta)} (V, \pi)$ is an end-to-end differentiable pipeline, prediction errors measured against real rewards $R$ (plus multi-step unroll losses or an observation decoder) backpropagate gradients through $F$ and $G$ all the way into $H$ via the **calculus chain rule**: $\nabla J = \frac{\partial J}{\partial F}\frac{\partial F}{\partial G}\frac{\partial G}{\partial H}\frac{\partial H}{\partial c}$.
* **(b) MuZero vs. Dreamer vs. TD-MPC2**:
  * **Actor Action Selection**:
    * **MuZero** runs full **MCTS** inside latent space (`H, G, F`), storing $(o, a, \pi_{\text{MCTS}}, V_{\text{MCTS}}, r)$ in the Replay Buffer.
    * **Dreamer** uses no MCTS at decision time—it simply encodes $o$ via `H` and samples directly from policy head $F_\pi(s)$ (lightest Actor).
    * **TD-MPC2** uses guided random action-sequence MPC: generates candidate sequences $(a_1, a_2, a_3)$, scores rollouts via $G_{\text{score}} = r_1 + \gamma r_2 + \gamma^2 r_3 + \gamma^3 F_V(s_3)$, iteratively refines top sequences, and executes only the first action.
  * **Observation Decoder**: **Dreamer** includes a decoder reconstructing $\hat{o}$ from $s$ to sharpen `H` and `G`; **MuZero** and **TD-MPC2** have **no decoder**.
  * **Learner Policy Update**:
    * **MuZero** unrolls contiguous buffer sequences through `G` and trains $\hat{r}$ against real $r$, $F_\pi$ against $\pi_{\text{MCTS}}$, and $F_V$ against $V_{\text{MCTS}}$.
    * **Dreamer** trains `H, G` first (reward error + decoder reconstruction), then generates imagined latent rollouts inside `G` and trains $F_\pi, F_V$ using **Policy Gradient / Actor-Critic**.
    * **TD-MPC2** uses **no Policy Gradient**; it substitutes $a = F_\pi(s)$ into $F_Q(s, F_\pi(s))$ and updates $F_\pi$ directly via the chain rule to maximize predicted $Q$-value.

---

### Sample Q7 (L10 Core): PPO Clipping, 3-Process Pipeline, LLMs as Policy NNs & DeepSeek GRPO

> **Prompt**: (a) Why was PPO introduced over unconstrained Policy Gradients, how does its clipped objective work, and how do the three asynchronous processes and two replay buffers interact?
> (b) Map a Large Language Model onto the RL Policy Network formulation, contrast Pre-training, SFT, and RLHF, and explain why PPO is especially critical during RLHF.
> (c) Explain DeepSeek's two algorithmic breakthroughs (Mechanical Checker and GRPO), showing the exact GRPO advantage formula and why it eliminates the Critic network.

**Full-Mark Model Answer**:
* **(a) PPO & 3-Process Architecture**: Engineered controllers and pre-trained models must evolve smoothly—large unconstrained policy gradient steps can abruptly ruin working behavior. PPO defines probability ratio $r_t(\boldsymbol{\theta}) = \frac{\pi_{\boldsymbol{\theta}}(A_t \mid S_t)}{\pi_{\boldsymbol{\theta}_{\text{old}}}(A_t \mid S_t)}$ and maximizes $J^{\text{CLIP}}(\boldsymbol{\theta}) = \mathbb{E}[\min(r_t \cdot \text{Adv}_t,\; \text{clip}(r_t, 1-\epsilon, 1+\epsilon)\cdot \text{Adv}_t)]$. Clipping flattens the gradient whenever $r_t$ leaves $[1-\epsilon, 1+\epsilon]$ against the sign of $\text{Adv}_t$, preventing destructive updates regardless of whether $\text{Adv}_t$ comes from MC $G_t$ or a TD Critic $\delta_t$. Practically, three processes run at different timescales across two buffers: (1) **Experiencer (fast)** interacts with the environment and writes $(S, A, R, S', p_{\text{old}})$ to **Buffer B1**; (2) **Evaluator / Critic (medium)** reads B1, computes episode returns $G$ or TD errors $\delta$ (updating Critic $\boldsymbol{\phi}$), and stores $(S, A, \text{Adv}, p_{\text{old}})$ in **Buffer B2**; (3) **PPO Learner (slow, batch)** waits for diverse trajectories in B2, samples $N$ transitions, runs $K$ epochs of clipped gradient ascent, and pushes updated $\boldsymbol{\theta}$ back to Process 1.
* **(b) LLMs as RL Policy Networks**: An LLM maps directly onto a discrete RL policy: the user prompt is initial state $S_0$; the LLM is policy $\pi_{\boldsymbol{\theta}}$; the finite token vocabulary is the discrete action space, where stochastic sampling of token $A_t \sim \pi_{\boldsymbol{\theta}}(\cdot \mid S_t)$ explains non-deterministic replies; and string concatenation $S_{t+1} = \text{concat}(S_t, A_t)$ defines state transitions until an End-of-Response token. LLM training proceeds through three stages: (1) **Pre-training** (large-scale next-token imitation learning rooted in Claude Shannon's n-grams — risks reproducing unsafe web text), (2) **Supervised Fine-Tuning (SFT)** (error-based gradient descent on curated prompt-response pairs — severely bottlenecked by human authoring cost), and (3) **RLHF + PPO** (humans cheaply compare candidate answers to train a **Reward Neural Network $R_\psi(\text{prompt}, \text{response})$**, which then scores full responses inside the 3-process PPO loop). PPO's clipping is essential here because it aligns preferences gently without overwriting pre-trained linguistic and factual knowledge.
* **(c) DeepSeek Mechanical Verifier & GRPO**:
  1. **Mechanical / Algorithmic Verifier**: In formally verifiable tasks (mathematics proofs, axioms, symbolic equivalence), DeepSeek replaces the learned Reward NN $R_\psi$ with a deterministic programmatic checker that assigns exact objective scores, eliminating reward-model error and human preference labeling.
  2. **GRPO (Group Relative Policy Optimization)**: Running standard Actor-Critic PPO on an LLM requires maintaining a Critic NN roughly equal in size (billions of parameters) to the LLM itself, doubling compute and memory. GRPO removes the Critic completely: for each prompt, it samples $M$ complete responses $(A_1, \dots, A_M)$ from the same LLM, scores all $M$ via the verifier to obtain $(R_1, \dots, R_M)$, computes group mean $\mu$ and standard deviation $\sigma$, and assigns group-relative advantage $\hat{A}_i = \frac{R_i - \mu}{\sigma + \epsilon_{\text{small}}}$ (with small $\epsilon_{\text{small}}$ guarding against $\sigma = 0$), plugging $\hat{A}_i$ directly into PPO's clipped objective.

> 💡 **粵語應試貼士**：Test B 寫 L10 題目最容易攞高分兼唔踩雷嘅關鍵：(1) 清楚畫出 **Prompt=$S_0$、Token=Action、Concat=$S'$** 映射；(2) 解釋清楚 **Pre-train (太雜) -> SFT (寫答案太貴) -> RLHF (比較打分 + PPO Clip 保護舊知識)** 嘅因果關係；(3) GRPO 點樣用同題抽樣 $M$ 個回答計 $(R_i - \mu)/(\sigma + \varepsilon_{\text{small}})$ **砍走同 LLM 一樣大嘅 Critic 網絡**；(4) 絕對唔好提及 DPO / ReAct / ToT / MCP 等未教概念！

