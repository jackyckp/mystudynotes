# APS1080: Intro to Reinforcement Learning
# Lecture 9 Study Notes: Model-Based RL with Learned Latent Dynamics

**Lecture Source**: `L9 Nov 18.txt`  
**Algorithms Covered (Simplified)**: **MuZero**, **Dreamer**, and **TD-MPC2**  
**Core Theme**: Unifying the three primary RL objects (**Model + Value Function + Policy**) in a learned **Latent State Space**

---

## 1. Opening Review (Flagged for Upcoming Test)

The professor opened L9 by connecting the previous lectures into a single pipeline:

1. **DQN (Atari 2014 — TD Q-Learning + Neural Networks)**:
   * **Non-Markovian Mitigation (Frame Stacking)**: A single video frame (`observation`) cannot show velocity or direction of travel, so multiple states alias onto one observation. Stacking prior frames together forms a usable `state`.
   * **Replay Buffer**:
     1. **Information reuse** (environment interaction is expensive).
     2. **Mini-batch error averaging** across samples to stabilize neural network training.
     3. **Decoupling Action Selection from Learning**: Two parallel processes — the **Actor** interacts with the environment and pushes `(s, a, r, s')` transitions into the Replay Buffer; the **Learner** samples random transitions from the buffer so correlated trajectories do not bias training.
   * **Limitation of DQN**: Works well on reactive video games, but fails on games requiring **multi-step sequential planning**.

2. **Model Learning (L7)**:
   * **Dyna-Q**: Uses a learned model to simulate trajectories during idle time between real steps, feeding simulated experience into TD/Q-learning.
   * **Monte Carlo Tree Search (MCTS)**: Plans actions on the fly via a simulator using **UCT** (Upper Confidence Bound for Trees), balancing observed simulated returns against visit counts. Does not require an explicit policy network.

3. **Policy Gradient & Actor-Critic (L8)**:
   * Because RL has no ground-truth action labels, we maximize performance `J` via **Gradient Ascent**.
   * High trajectory variance causes wild swings in the policy network. **Actor-Critic** adds a Critic `V(s)` to compute the **Advantage / TD error `delta`**, updating the Actor conditionally only when an action performs better or worse than expected.

---

## 2. Core Framework: Learned Latent Dynamics (`H`, `G`, `F`)

Instead of learning a model over the true physical environment state `P`, L9 introduces **Model-Based RL with Learned Latent Dynamics**: the agent invents its own abstract **Latent State `s`** (called *"fake knowledge"* in class—its only purpose is to help maximize expected return).

### 2.1 Why `H` Instead of Just Frame Stacking?
* In raw observation space (`O`-space), trajectories **self-intersect** (State Aliasing): three completely different velocity/chasing scenarios can produce the exact same snapshot.
* Frame stacking is just the simplest identity case of `H`. In general, `H` applies a **non-linear neural transformation** to untangle and separate aliased trajectories in a new latent space.

### 2.2 The Three Unified Neural Network Modules
All three algorithms in L9 share the same three modules inside a parallel **Actor <-> Replay Buffer <-> Learner** architecture:

```
Real Environment ---> Observation o_i (and prior frames)
                            |
                            v
                     [ H (Encoder) ]  --->  Latent State s_i
                                                  |
                        +-------------------------+-------------------------+
                        v                                                   v
               [ G (Latent Model) ]                                [ F (Value & Policy) ]
               Input: (s_i, a_i)                                   • F_V(s) or F_Q(s, a)
               Output: r_hat (G_R), s_{i+1} (G_S)                  • F_pi(s) -> Policy
```

1. **`H` (Encoder, params `c`)**: Maps observation sequence `(o_{i-K}, ..., o_i)` to an abstract latent state `s`.
2. **`G` (Dynamics & Reward Model, params `phi`)**: Replaces true `P`. Takes `(s, a)` and outputs predicted reward `r_hat` (`G_R`) and predicted next latent state `s'` (`G_S`).
3. **`F` (Value & Policy Head, params `theta`)**: Contains Value/Q prediction (`F_V` or `F_Q`) and Policy (`F_pi`).

> 💡 **粵語解構 (點解要學虛構嘅 Latent State？)**:
> 喺原始畫面空間（O-space），唔同情況成日「撞畫面」（Self-intersection / State Aliasing）：同一張截圖可能係 A 追緊 B，亦可能係 B 追緊 A。
> **神經網絡 `H`** 嘅作用就係做非線性變換，將原本糾纏埋一齊嘅軌跡喺新空間入面**拉開分清楚**。至於呢個潛在狀態 `s` 喺物理上代表咩？RL 唔需要理（教授稱之為 "fake knowledge"）——**只要呢套抽象空間幫我哋最大化 Return，佢就係一個好模型！**

---

## 3. How to Train `H` and `G` Without Labels? (The Chain Rule)

Because the abstract latent state `s` is invented by the network, **there is no ground-truth label for `s`** in the environment.

**Solution: Derived Reference Data + Calculus Chain Rule**
* The **Environment Reward `R`** is the one true ground truth coming directly from the real environment.
* Because `H -> G -> F` is a differentiable chain of neural networks (`o -> H -> s -> G -> (r_hat, s') -> F -> (V, pi)`), any error computed at the downstream outputs produces gradients w.r.t. **all upstream parameters (`theta`, `phi`, `c`)** via the chain rule:

$$\nabla_{\text{params}} J = \frac{\partial J}{\partial F} \cdot \frac{\partial F}{\partial G} \cdot \frac{\partial G}{\partial H} \cdot \frac{\partial H}{\partial c}$$

Three concrete training signals used across L9 algorithms:
1. **Reward Prediction Error**: Compare `r_hat = G_R(s, a)` with real reward `R` -> gradient flows back through `G` and `H`.
2. **Observation Decoder (used in Dreamer)**: Add a decoder network mapping `s_{i+1} -> o_hat_{i+1}` and compare with real `o_{i+1}` -> trains Decoder, `G_S`, and `H`.
3. **Multi-step Sequence Unrolling**: Unroll `H -> G -> G -> ... -> F` across contiguous trajectories -> compare predicted rewards, values, and policies at every step against targets -> creates rich gradients through the entire chain.

> 💡 **粵語解構 (無標準答案點樣訓練 `H` 同 `G`？)**:
> 我哋冇 `s` 嘅標準答案，但環境會畀真實嘅 **Reward `R`**（同埋下一張畫面 `o_{i+1}`）。
> 只要將 `H -> G -> F` 串成一條可微分神經網絡鏈，喺末端計出 Reward 誤差（或者 Value/Policy 誤差、Decoder 重建畫面誤差），靠微積分嘅 **Chain Rule（鏈式法則）** 就可以將梯度一路倒流返去更新 `G` 同 `H`！

---

## 4. The Three SOTA Algorithms (Simplified in L9)

All three run **Actor** (action selection -> Replay Buffer) in parallel with **Learner** (sample Replay Buffer -> update `H, G, F`), but differ in **how actions are chosen** and **how the policy is trained**.

### 4.1 MuZero (MCTS + Multi-Step Sequence Unrolling)
* **Actor (Action Selection)**: Runs **MCTS** inside the latent model using `H, G, F`. Outputs search policy `pi_MCTS` and search value `V_MCTS`, selects an action, and stores `(o, a, pi_MCTS, V_MCTS, r)` into the Replay Buffer.
* **Learner (Training)**:
  * Samples **contiguous sequences** (not single isolated steps) from the Replay Buffer.
  * Encodes the initial observation with `H`, then unrolls `G` for multiple steps using the stored actions.
  * At every unrolled step, compares:
    * `r_hat` vs. real `r`
    * `F_pi` vs. `pi_MCTS`
    * `F_V` vs. `V_MCTS`
  * Backpropagates all errors through the unrolled `H -> G -> G -> F` chain. **(No observation decoder!)**
* **Complexity**: **Complex Actor** (MCTS) + **Complex Learner** (multi-step sequence unrolling).
* *Professor's note*: Recommended starting point when multi-step sequential planning is needed; later succeeded by **EfficientZero**.

### 4.2 Dreamer (Direct Policy Actor + Imagination Learner)
* **Actor (Action Selection)**: **Very simple — NO MCTS**. Encodes `o` through `H` to get `s`, then directly samples an action from `F_pi(s)`. Stores `(o, a, s, r)` in the Replay Buffer.
* **Learner (Training — Two Stages)**:
  1. **Model Learning**: Samples Replay Buffer to train `H` and `G` using reward prediction error + a **Decoder** reconstructing `o` from `s`.
  2. **Imagination**: Uses `G` to generate simulated trajectories (*"dreaming"*). Runs **Policy Gradient with Actor-Critic** on those imagined trajectories to train `F_pi` and `F_V`.
* **Complexity**: **Simple Actor** (`F_pi` only) + **Complex Learner** (model reconstruction + imagination rollouts).
* *Professor's note*: Evolved into **DreamerV3**. Originally used RNN/GRU models, though modern practice increasingly favors **Transformers / Attention layers** due to RNN instability.

### 4.3 TD-MPC2 (Random Sequence Sampling MPC + Direct `F_Q` Optimization)
* **Actor (Action Selection)**: **Guided Random Action-Sequence Sampling (MPC)** — encodes `o` via `H`, generates multiple random candidate action sequences `(a_1, a_2, a_3)`, unrolls `G` and `F_V` to score each sequence:

$$G_{\text{score}} = r_1 + \gamma r_2 + \gamma^2 r_3 + \gamma^3 F_V(s_3)$$

  Iteratively refines/resamples around the highest-scoring sequences until convergence, then executes only the **first action** of the best sequence.
* **Learner (Training)**:
  * Samples sequences from the Replay Buffer and unrolls `H, G` over multiple steps to train the model on reward/value errors.
  * **Key difference in Policy Training**: Does **NOT** use Policy Gradient! Instead, substitutes `a = F_pi(s)` into `F_Q(s, a)` and differentiates `F_Q(s, F_pi(s))` w.r.t. `F_pi` via the chain rule — **training the policy directly through the Q-network** to maximize `F_Q`.
* **Complexity**: **Medium Actor** (MPC random sampling/scoring; lighter than MCTS, heavier than Dreamer) + **Multi-step Learner**.
* *Professor's note*: Comes from Control Theory (**Model Predictive Control**).

### 4.4 Side-by-Side Comparison

| Feature | MuZero | Dreamer | TD-MPC2 |
| :--- | :--- | :--- | :--- |
| **Actor Action Selection** | **MCTS** over `H, G, F` | Direct call to **`F_pi(H(o))`** (no search) | **Random action-sequence sampling (MPC)** + scoring with `G, F_V` |
| **Observation Decoder?** | No | **Yes** (`s -> o_hat`) | No |
| **How Policy `F_pi` Trains** | Supervised alignment to **`pi_MCTS`** | **Policy Gradient (Actor-Critic)** on imagined rollouts | **Chain rule directly through `F_Q(s, F_pi(s))`** (no PG) |
| **Actor Complexity** | High | Low | Medium |
| **Learner Complexity** | High (contiguous sequence unrolling) | High (decoder + imagination rollouts) | High (multi-step sequence unrolling) |

> 💡 **粵語解構 (三巨頭一句記晒)**:
> * **MuZero**：Actor 靠 **MCTS 慢工出細貨**；Learner 將 Replay 連續片段展開多步，同時追齊真實 `r`、MCTS 嘅 `pi` 同 `V`。
> * **Dreamer**：Actor **最懶最輕**（直接 `H -> F_pi` 出招）；Learner 靠 **Decoder 重建畫面**學好個 Model，再喺夢境入面跑 **Actor-Critic** 練 `F_pi`。
> * **TD-MPC2**：Actor 靠 **隨機抽多條動作序列做 MPC 評分**揀第一步；Learner **唔用 Policy Gradient**，而係直接透過鏈式法則求導去最大化 `F_Q(s, F_pi(s))`。

---

## 5. Exam Tips & Sample Long-Answer Questions

### Exam Tips (Based on L8 & L9)
* **Format**: Final Test (Test B) is **Long Answer**. Focus on explaining *why* architectures are designed this way and *how* signals flow—not memorizing paper-specific hyperparameters.
* **High-Yield Review Material**: The professor spent the first 15 minutes of L9 reviewing **DQN (Frame Stacking + Replay Buffer decoupling)**, **Dyna vs. MCTS/UCT**, and **Actor-Critic Advantage** specifically because Test B is coming up. Make sure you can connect those to L9.
* **Core L9 Focus**:
  1. The unified **`H / G / F`** + **Replay Buffer** architecture.
  2. Why `H` is needed (trajectory self-intersection / state aliasing in `O`-space) and how `H, G` are trained without labels via the **Chain Rule**.
  3. Exact differences among **MuZero**, **Dreamer**, and **TD-MPC2** (especially Actor selection vs. Learner policy update).

---

### Sample Exam Questions (Long Answer Practice)

#### Question 1: Training Abstract Latent Models Without Ground-Truth State Labels
> **Prompt**: In modern model-based RL (`H`, `G`, `F`), the encoder `H` maps observations `o` to an abstract latent state `s` that does not correspond to any physical state label from the environment.
> (a) Why is raw observation space often insufficient for learning dynamics, and what is the geometric role of `H`?
> (b) Since there is no ground-truth label for `s`, explain how the agent can still train `H` and the latent dynamics model `G`.

**Model Answer**:
* **(a)** Raw observation space is often non-Markovian and suffers from **state aliasing / trajectory self-intersection** (e.g., a single static image cannot distinguish object velocity or direction, so distinct situations collide onto the same observation). `H` applies a learned non-linear transformation that untangles and separates these trajectories in a new latent space so dynamics become predictable and useful for maximizing return.
* **(b)** Even though `s` has no direct ground-truth label, the environment provides **derived reference data**—primarily the **real reward `R`** (and optionally next observations `o'` via a decoder, or value/policy targets). Because `H -> G -> F` forms a differentiable chain of neural networks, comparing predicted rewards `r_hat = G_R(s, a)` (or value/policy/decoder outputs) against real environment targets produces an error whose gradients flow backward through `F` and `G` into `H` via the **chain rule of calculus**.

---

#### Question 2: Comparing MuZero, Dreamer, and TD-MPC2
> **Prompt**: MuZero, Dreamer, and TD-MPC2 all share the same `H / G / F` latent model structure and parallel Actor–Replay Buffer–Learner architecture. Compare these three algorithms along:
> (a) How the **Actor** selects an action at decision time.
> (b) How the **Learner** updates the policy network `F_pi`.
> (c) The trade-off in computational complexity between Actor and Learner.

**Model Answer**:
* **(a) Actor Action Selection**:
  * **MuZero** runs **MCTS** using `H, G, F` to search future trajectories and selects an action from the resulting `pi_MCTS`.
  * **Dreamer** performs no tree search; it directly encodes `o` with `H` and calls `F_pi(s)` to pick an action.
  * **TD-MPC2** uses **Model Predictive Control (MPC)** with guided random action-sequence sampling: it generates candidate sequences, scores them using `G` and `F_V` (`r_1 + gamma*r_2 + ... + F_V(s_k)`), iteratively refines the top candidates, and executes the first action of the best sequence.
* **(b) Learner Policy Update**:
  * **MuZero** samples contiguous sequences from the Replay Buffer, unrolls `G` over multiple steps, and trains `F_pi` to match the stored `pi_MCTS` targets.
  * **Dreamer** first trains `H` and `G` (using reward error + an observation decoder), then generates **imagined trajectories** inside `G` and trains `F_pi` via **Policy Gradient / Actor-Critic**.
  * **TD-MPC2** does not use Policy Gradient; it substitutes `F_pi(s)` into `F_Q(s, F_pi(s))` and updates `F_pi` directly through `F_Q` via the chain rule to maximize predicted Q-value.
* **(c) Complexity Trade-off**:
  * **MuZero** is heavy on both Actor (MCTS) and Learner (multi-step sequence unrolling).
  * **Dreamer** has a very lightweight Actor (`F_pi` forward pass only) and a heavy Learner (decoder reconstruction + imagination rollouts).
  * **TD-MPC2** sits in between on the Actor side (MPC sequence sampling is lighter than full MCTS, heavier than Dreamer's direct policy call) with a multi-step unrolling Learner.

---

#### Question 3: DQN Decoupling and Why Planning Algorithms Became Necessary
> **Prompt**: Explain how the Replay Buffer in DQN decouples action selection from learning, and why this decoupling is important. Then explain the fundamental limitation of DQN on strategic tasks that motivated planning-based methods like MuZero and TD-MPC2.

**Model Answer**:
* **Decoupling via Replay Buffer**: In DQN, action selection (interacting with the environment and storing `(s, a, r, s')` tuples) runs separately from learning (sampling random mini-batches from the Replay Buffer). This allows experience reuse, stabilizes neural network training by averaging errors across mini-batches, and prevents the learner from overfitting to sequential, correlated trajectories—instead learning objective environment transitions.
* **Limitation Leading to L9**: While DQN excels at reactive tasks (many 2014 Atari games), it only learns reactive state-action values and cannot explicitly look ahead or plan multi-step action sequences. Strategic tasks requiring multi-step lookahead motivate combining a learned latent dynamics model (`H, G`) with decision-time planning—such as MCTS in **MuZero** or action-sequence MPC in **TD-MPC2**.
