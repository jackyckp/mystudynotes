# APS1080: Intro to Reinforcement Learning
# Lecture 10 Study Notes: PPO, LLMs as Policy Networks, RLHF & GRPO

**Lecture Source**: [L10 transcript.gdoc](https://docs.google.com/document/d/1-KspCilBxxf7uU50E0zSN1OvOvh6ibp16FnasuJ85OI/edit) *(Note: First ~10 minutes missed in recording; transcript starts at the end of Policy Gradient / REINFORCE recap)*  
**Textbook Reading**: None assigned (material is beyond Sutton & Barto — **strictly based on lecture content**)  
**Core Topics**: Actor-Critic Recap -> **Proximal Policy Optimization (PPO)** -> **LLMs as Policy Networks** -> **Imitation / SFT / RLHF** -> **DeepSeek Algorithmic Verifier & GRPO**

---

## 1. Opening Recap: Qualifying Policy Learning via Advantage (First ~30 min)

* **Problem with Pure REINFORCE**: Learning directly from raw Monte Carlo return `G_t` is unstable in practice — it overfits to specific trajectories, suffers from high variance, and learns indiscriminately regardless of whether an action actually improved performance.
* **Qualifying Learning with Advantage**:
  * At state `S_t`, the expected return over all future trajectories is `V(S_t)` (approximated by Critic network `V_phi(S_t)`).
  * Taking action `A_t` yields expected return `Q(S_t, A_t)` (approximated by `G_t` in MC, or `R_{t+1} + gamma * V_phi(S_{t+1})` in TD).
  * **Advantage `delta_t`**: Measures whether `A_t` performed better or worse than the baseline `V_phi(S_t)`.
    * If `delta_t ≈ 0` -> policy already matches expectation, no need to update `theta`.
    * If `delta_t > 0` -> nudge action probability up; if `delta_t < 0` -> nudge down.
* **Two Variants Reviewed Side-by-Side**:
  1. **REINFORCE with Learned Baseline (MC)**: Loops over full episodes, computes `G_t`, `delta_t = G_t - V_phi(S_t)`. Critic minimizes `1/2 * (delta_t)^2` via `phi <- phi + alpha_phi * delta_t * grad_V(S_t)`. Actor updates using `delta_t`.
  2. **TD Actor-Critic**: Loops over individual timesteps (no waiting for episode end), bootstraps `delta_t = R_{t+1} + gamma * V_phi(S_{t+1}) - V_phi(S_t)`, updates Critic `phi` and Actor `theta` every step.

---

## 2. Proximal Policy Optimization (PPO)

### 2.1 Motivation: Smooth Policy Evolution
* Good engineering systems evolve **smoothly** — updating a policy should nudge behavior slightly, **never** radically warp a working robot or model in one step.
* **PPO** stabilizes the **rate of policy change** by keeping the updated policy `pi_theta` close to the previous policy `pi_{theta_old}`.

### 2.2 The Probability Ratio & Clipped Objective
Define the probability ratio between the current policy and the old policy that generated the data:

$$r_t(\boldsymbol{\theta}) = \frac{\pi_{\boldsymbol{\theta}}(A_t \mid S_t)}{\pi_{\boldsymbol{\theta}_{\text{old}}}(A_t \mid S_t)}$$

* If the policy has not changed, `r_t = 1`.
* PPO clips `r_t` to stay inside `[1 - epsilon, 1 + epsilon]` and takes the minimum (pessimistic bound):

$$J^{\text{CLIP}}(\boldsymbol{\theta}) = \mathbb{E} \left[ \min\Big( r_t(\boldsymbol{\theta}) \cdot \text{Adv}_t, \; \text{clip}(r_t(\boldsymbol{\theta}), 1 - \epsilon, 1 + \epsilon) \cdot \text{Adv}_t \Big) \right]$$

* **Orthogonality**: PPO works with **either** Actor-Critic Advantage (`delta_t`) **or** Monte Carlo return (`G_t`) — you can hybridize PPO with either approach.

### 2.3 Practical 3-Process Multi-Timescale PPO Architecture
In practice, PPO separates data collection, advantage evaluation, and policy optimization across **three processes and two buffers** running at different timescales (fast at top -> slow at bottom):

```
[Process 1: Experiencer (Fast, every timestep)]
   Runs pi_theta in env -> publishes (S, A, R, S', p_old / theta_old)
          |
          v
    ( Buffer B1 )
          |
          v
[Process 2: Evaluator / Critic (Fast/Medium)]
   • MC mode: reads full episode from B1 -> computes G -> stores (S, A, G, theta_old)
   • TD Critic mode: reads (S, A, R, S') -> computes delta = R + gamma*V(S') - V(S),
     updates Critic phi -> stores (S, A, delta, theta_old)
          |
          v
    ( Buffer B2 )
          |
          v
[Process 3: PPO Learner (Slow, batch)]
   Waits for B2 to fill with diverse trajectories -> samples N memories ->
   Loops k = 1 ... K epochs:
     Computes r_i = pi_theta(A_i | S_i) / p_old for i = 1...N
     Computes mean clipped objective J
     Updates theta <- theta + alpha_theta * grad_theta J
   Publishes updated theta back to Process 1!
```

> 💡 **粵語解構 (PPO 點解要 Clip 同埋分 3 個 Process？)**:
> 想像你架機械人已經識行迷宮，只係間中撞下牆。你微調佢嗰陣，當然想佢「微調改善」，而唔係一次更新就徹底大變身亂行一通！
> **PPO** 嘅做法好直接：計新舊策略概率比率 `r_t = pi_new / pi_old`，用 `clip(r_t, 1 - epsilon, 1 + epsilon)` 鎖死每步改動幅度唔好離 `1` 太遠。
> 實作上分三個不同節奏嘅迴圈：Process 1 負責快速落場收集資料入 **B1** -> Process 2 計好回報/Advantage 存入 **B2** -> Process 3 等 **B2** 儲夠多樣化數據先一次過抽 `N` 條出嚟跑 `K` 輪溫和更新，確保穩定唔走火入魔。

---

## 3. LLMs Mapped Directly to RL Policy Networks

### 3.1 An LLM IS a Policy Neural Network
* **Initial State `S_0`**: The user's input prompt.
* **Policy Network `pi_theta`**: The LLM itself.
* **Action Space (Finite & Discrete)**: The vocabulary of output **tokens** (simplified in class as letters/subwords). The LLM outputs a probability distribution over tokens and **samples** token `A_t` (which is why the same prompt twice gives slightly different answers).
* **State Transition (Concatenation)**:
  * `S_1 = concat(S_0, A_0)`
  * `S_2 = concat(S_1, A_1)`
  * Continues until the model outputs an **End of Response** token or hits maximum context length.

### 3.2 Three Stages of LLM Training
1. **Pre-Training (Imitation Learning / Supervised)**:
   * Evolution of **Claude Shannon's n-grams** (conditional probabilities of next characters/tokens) scaled up via deep neural networks.
   * Trained on massive text corpora (encyclopedias, IEEE papers, Reddit, etc.) where the **next token in the sequence is the ground-truth label** — identical in principle to robotics imitation learning (recording a human operator's arm motions).
   * *Limitation*: Learns language fluently, but may also imitate legally or ethically undesirable content from raw web data.
2. **Supervised Fine-Tuning (SFT)**:
   * Fine-tunes on curated `(prompt, ideal_response)` pairs using error-based gradient descent.
   * *Limitation*: Very **expensive** because humans must write complete reference responses.
3. **RLHF (Reinforcement Learning from Human Feedback) + PPO**:
   * **Key Idea**: Instead of asking humans to *write* ideal answers, ask humans to **score or compare** LLM outputs (e.g., "Output A vs. Output B — which is better?").
   * Train a **Reward Neural Network `R_psi(prompt, response)`** to predict human preference scores.
   * Once you have a Reward Model, you have `(State, Action, Reward)` -> a full RL setup!
   * **LLM + PPO Pipeline** (exact same 3-process architecture as Section 2.3):
     * **Step A**: Run prompt `S_0` through LLM until End of Response -> store trajectory `(S_t, A_t, p_old)` in **B1**.
     * **Step B**: Pass `(prompt, full_response)` into Reward Network `R_psi` -> get scalar reward `R` -> compute discounted returns `gamma^(T - 1 - t) * R` -> publish `(S_t, A_t, return, p_old)` into **B2**.
     * **Step C (PPO)**: Sample `N` points from B2, run `K` steps of clipped PPO to gently align `theta`.
   * **Why PPO is critical for LLMs**: The LLM already spent massive compute learning general knowledge during pre-training; PPO's clipping ensures fine-tuning aligns the model mildly **without blowing up / destroying** its existing capabilities.

---

## 4. DeepSeek R1: Algorithmic Verifier & GRPO

The professor highlighted **two major breakthroughs** from DeepSeek:

### 4.1 Mechanical / Algorithmic Checker (Replacing the Reward Neural Network)
* For verifiable domains like **mathematical proofs** (axioms, logical steps, verifying LHS = RHS), you can replace the expensive human-trained Reward Neural Network with a deterministic **algorithmic checker** that mechanically verifies correctness.

### 4.2 GRPO (Group Relative Policy Optimization) — Eliminating the Critic Network
* **The Bottleneck of Actor-Critic PPO on LLMs**:
  * Standard Actor-Critic PPO requires a separate **Value Function (Critic) neural network**.
  * DeepSeek observed that to evaluate an LLM properly, the Critic network must be roughly the **same massive size (billions of parameters)** as the LLM policy network itself — doubling compute and memory costs!
* **How GRPO Solves It**:
  1. Given one prompt, sample **multiple responses** (`A_1, A_2, ..., A_M`) from the *same* LLM.
  2. Score all `M` responses with the reward checker/model to get `R_1, R_2, ..., R_M`.
  3. Compute the group mean `mu` and standard deviation `sigma` of those scores.
  4. Compute each response's **Group Relative Advantage**:

$$\hat{A}_i = \frac{R_i - \mu}{\sigma + \epsilon_{\text{small}}}$$

  *(A small constant is added to the denominator to prevent division by zero if `sigma = 0`.)*
  5. Plug `A_hat_i` directly into the **PPO clipped objective**!

* **Result**: Achieves Advantage-qualified PPO training **without needing any Critic / Value neural network at all**, making RL fine-tuning dramatically cheaper and more efficient.

> 💡 **粵語解構 (DeepSeek 點解咁省錢？兩個神來之筆)**:
> 1. **用程式自動批改代替人類獎勵模型**：數學證明啱定錯可以用程式機械驗證（Mechanical Checker），唔使請人打分練 Reward Model。
> 2. **GRPO 砍走龐大嘅 Critic 網絡**：以前做 LLM + PPO 要養多一個同 LLM 一樣咁巨型嘅 Critic（幾十億參數）嚟算 Baseline。DeepSeek 諗出一招：**同一條題目叫個 LLM 答 `M` 次**，攞晒 `M` 個分數計平均值 `mu` 同標準差 `sigma`，直接用 `(R_i - mu) / sigma` 做 Advantage——高過呢組平均分就加分、低過就扣分！**完全唔使另起 Critic 網絡！**

---

## 5. Final Exam (Test B) Official Details & Preparation Guide

### 5.1 Confirmed Logistics & Rules (Directly from L10 Q&A)
* **Format**: **90 minutes**, online **text box** (no handwritten paper scan needed).
* **Question Structure**: **NO Multiple Choice** — strictly **1 or 2 Long Answer questions** (professor will confirm exact count/mark split on the forum if asked).
* **Weighting**: Test A (45%) and Test B (45%) split evenly. Professor may scale *up* one test to help the class average, and promised **never to attenuate** (never reduce your Test A score).
* **Attendance & Assignments (10%)**:
  * **Stop doing exercises/assignments this week — focus 100% on Test B first**, finish remaining exercises *after* the test.
  * Everyone gets **1 attendance freebie**: attending **9 out of 10 lectures** + completing exercises/assignments = full 10/10.

### 5.2 CRITICAL EXAM WARNINGS FROM THE PROFESSOR
1. **NEVER Mention Material Not Covered in This Course**:
   * The professor explicitly warned that mentioning outside concepts not taught in APS1080 (e.g., **do NOT write about DPO, ReAct, Reflexion, Tree of Thoughts, MCP, or Ha & Schmidhuber**!) is his #1 indicator of external/unauthorized answers. **Stick strictly to L1–L10 course content!**
2. **Write EVERYTHING You Know in Full**:
   * Last year, a few students lost huge marks by writing only a few sentences for an 80+ point question. Scale your time by mark weight (e.g., 45 min each for 2 questions) and explain concepts thoroughly — leaving out what you know costs unrecoverable marks.

### 5.3 The Ultimate Clue: Last Year's Exam Question
The professor revealed last year's exact long-answer theme:
> *"Going from Lecture 1 to Lecture 10 (for `i = 2 to 10`): Explain why each lecture's technique was introduced over Lecture `i-1`. What could `i-1` NOT do that `i` CAN do? What new capability came from `i`? And in what situations would you still choose `i-1` over `i`?"*

He emphasized that this course is **not a random jumble of techniques** — every lecture makes 1–2 principled increments on the previous lecture for a specific reason.

### 5.4 Master L1 → L10 Evolution Chain (Your #1 Study Skeleton for Test B)

| Step | Transition (`i-1` → `i`) | What `i-1` Could NOT Do / Limitation | What `i` Adds (Key Increment) | When to Still Use `i-1` Over `i` |
| :--- | :--- | :--- | :--- | :--- |
| **L1 → L2** | Bandits / MDP Intro → **Dynamic Programming (PI / VI)** | Bandits had no state transitions; need systematic way to solve Bellman equations over full MDPs | Iterative Policy Evaluation, Policy Improvement, GPI, Value Iteration using exact transition model `p(s', r \| s, a)` | Bandits when there is only a single state / no state dynamics |
| **L2 → L3** | **DP → Monte Carlo (MC)** | DP requires full environment transition model `p(s', r \| s, a)` (model-based) | Model-free learning from sampled episodes; learns `Q(s, a)` (since `V` can't do lookahead without `p`), Exploring Starts -> epsilon-soft -> Off-Policy Importance Sampling | Use DP when exact `p(s', r \| s, a)` is known and state space is small (exact, no sampling variance) |
| **L3 → L4** | **MC → TD(0) (SARSA, Q-Learning, Expected SARSA)** | MC has high latency (must wait for episode end), high variance, fails on continuing (non-episodic) tasks | **Bootstrapping** (`R + gamma * V(S')`): updates every single step online, lower variance, handles continuing tasks | Use MC when unbiased returns are needed, episodes are short, or environment is non-Markovian (MC doesn't rely as heavily on Markov bootstrapping) |
| **L4 → L5/L6** | **Tabular TD → Function Approximation & DQN** | Tabular Q-tables suffer Curse of Dimensionality on continuous/huge state spaces and cannot generalize between nearby states | Parameterized neural networks `v_hat(s, w)` / `q_hat(s, a, w)` with Semi-Gradient SGD; DQN adds **Frame Stacking** (non-Markovian), **Replay Buffer** (reuse, batch averaging, decoupling action from learning), **Target Network** | Use Tabular methods when state/action space is small & discrete (guaranteed convergence, no Deadly Triad instability) |
| **L6 → L7** | **Model-Free DQN → Model Learning & Planning (Dyna-Q, MCTS)** | Pure model-free RL is sample-inefficient (expensive real interaction) and reactive (cannot plan ahead) | Learns internal model `(s, a) -> (r, s')`: **Dyna-Q** simulates experience to speed up value learning; **MCTS + UCT** plans actions via simulation without learning Q-values | Use pure model-free DQN when learning an accurate environment model is too hard or fast reactive control is enough |
| **L7 → L8** | **Value/Model → Direct Policy Learning (REINFORCE, Baseline, TD Actor-Critic)** | Value-based `argmax` fails on continuous actions, `Q(s, a)` can be more complex than `pi`, and **State Aliasing (Non-Markovian)** traps value methods in 50/50 ties | Direct Policy NN `pi(a \| s, theta)` trained by performance **Gradient Ascent** (Policy Gradient Theorem); **Learned Baseline / TD Actor-Critic** qualifies updates with Advantage `delta` to cut variance & latency | Use value-based methods / MCTS when discrete action values are easy to represent and off-policy sample efficiency is prioritized |
| **L8 → L9** | **True-State Model / Reactive RL → Learned Latent Dynamics (MuZero, Dreamer, TD-MPC2)** | Raw observation space has trajectory self-intersection/aliasing; true physics `P` is hard to model; DQN cannot do multi-step strategic planning | Unified **`H / G / F`** latent model trained end-to-end via **Chain Rule** from real reward `R`: **MuZero** (MCTS + unroll), **Dreamer** (Decoder + imagination Actor-Critic), **TD-MPC2** (MPC random sequence sampling + direct `F_Q` chain-rule policy training) | Use simpler DQN or model-free Actor-Critic when tasks are reactive and don't need multi-step planning (much simpler & cheaper to implement) |
| **L9 → L10** | **Standard Policy Gradient / Actor-Critic → PPO, RLHF & GRPO (LLMs)** | Unconstrained policy gradient updates can radically destabilize a trained policy; SFT needs expensive human-written labels; Actor-Critic PPO on LLMs needs a billion-parameter Critic | **PPO** clips ratio `r_t` within `[1 - epsilon, 1 + epsilon]` across 3-process buffers for smooth updates; **RLHF** trains a Reward Model from human preference scores; **GRPO (DeepSeek)** replaces Critic with group-normalized relative rewards `(R_i - mu) / sigma` + mechanical verifier | Use standard SFT / Imitation Learning when cheap paired labels exist; use standard Actor-Critic PPO when Critic network size is small/affordable |
