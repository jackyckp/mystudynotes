# APS1080: Intro to Reinforcement Learning
# Lecture 8 Study Notes: Policy Learning, Policy Gradients & Actor-Critic

**Textbook Reading (Confirmed in L8)**: Sutton & Barto (2020), **Chapter 13, Sections 13.1 – 13.5**  
**Lecture Source**: `L8 Transcription.gdoc`  
**Code Reference**: [`code/chapter13/short_corridor.py`](file:///c:/Users/hklov/Local/UToronto/aps1080/code/chapter13/short_corridor.py)

---

## 1. Course Big Picture: The Three Primary Objects of RL

According to the lecture framing, all Reinforcement Learning algorithms operate in service of **three primary objects**:
1. **Value Function** (V or Q — learned in Lectures 1–6)
2. **Model** (Environment transition & reward dynamics — learned in Lecture 7)
3. **Policy** (Direct action-selection mapping `pi(a | s, theta)` — **Lecture 8**)

### Transition from Lecture 7:
* In L7, a learned Model could be used in two ways:
  * **Dyna path**: Simulate experience to help train a Value Function.
  * **MCTS path**: Run simulated rollouts to pick actions **without learning Q-values** at all.
* **L8 takes the next step**: Instead of deriving a policy implicitly from a Value Function (via `argmax`), we learn the **Policy directly as a neural network**.

---

## 2. Why Learn a Policy Directly? (3 Reasons Covered in L8)

In value-based methods, the policy comes from taking `argmax_a Q(s, a)` (with epsilon-soft exploration). Learning the policy directly avoids three major limitations:

1. **Continuous Action Spaces**:
   * `argmax` only works cleanly for discrete actions.
   * If the action vector `a` is continuous, finding `argmax_a Q(s, a)` requires running an expensive optimization (e.g., gradient ascent on Q) at every single time step.
2. **Value Function Complexity Exceeds Policy Complexity**:
   * `Q(s, a)` takes both State (`R^N`) and Action (`R^K`) as an `(N + K)`-dimensional input, which can produce a massive, complicated function.
   * In many tasks, the optimal policy is much simpler to represent directly than the value function (the professor noted modern LLM research, such as DeepSeek, also reflects how difficult Value Functions are to represent).
3. **Non-Markovian / Partially Observable Environments (State Aliasing)**:
   * **Chess vs. Cards**: In chess, the board observation *is* the full state (Markovian). In card games, your observation is only a tiny subset of the true state (hidden cards, opponent state).
   * When multiple true hidden states (`X1`, `X2`) alias onto a single observation (`X`), a value function averages their returns together: `Q(X, A1) ≈ Q(X, A2)`.
   * Because both actions appear to have equal value in observation `X`, value-based `argmax` gets forced into a **50/50** policy.
   * **Direct Policy Optimization** solves this by adjusting action probabilities directly (e.g., approx. 59% / 41% in the aliased short-corridor example in [`code/chapter13/short_corridor.py`](file:///c:/Users/hklov/Local/UToronto/aps1080/code/chapter13/short_corridor.py)), achieving a strictly higher expected return.

```
True Hidden States (Invisible)          Aliased Observation (Visible)
  [X1] --(A2 good, A1 bad) --\
                              --->  Agent only sees [X]  --->  Q(X, A1) ≈ Q(X, A2) -> Value method stuck at 50/50
  [X2] --(A1 good, A2 bad) --/                                 Direct Policy learns ~59% / 41% -> Higher Return
```

> 💡 **粵語解構 (點解唔再靠 Q-value + argmax？三大理由)**:
> 1. **連續動作搵唔到 argmax**：如果動作係連續浮點數，每行一步都要做一次優化先搵到最大 Q，太慢太貴。
> 2. **Q 函數有時複雜過 Policy 本身**：Q 要同時食 State 同 Action（N + K 維），有時個策略本身其實好簡單，唔使兜個大圈先學 Q 再推 Policy（教授提到 DeepSeek 都發現 Value Function 好難表示）。
> 3. **Non-Markovian 狀態混淆（State Aliasing）**：好似打啤牌咁，你睇唔晒真實 State。如果兩個唔同嘅真狀態 `X1`、`X2` 喺你眼中都係同一個畫面 `X`，計 Value Function 會將兩個狀態嘅價值溝埋一齊，搞到兩個動作嘅 Q 值差唔多，逼你 50/50 亂揀；但直接學 Policy 就可以自由微調概率比例（例如 59% / 41%），攞到更高回報。

---

## 3. Policy Neural Network Architecture (Discrete Actions)

For discrete action spaces with `K` possible actions:
* **Input**: State vector `s` (`R^N`)
* **Hidden Layers**: Non-linear neural network layers
* **Output Layer**: Linear layer outputting `K` logits `z_1, z_2, ..., z_K` (`R^K`)
* **Softmax Layer**: Converts logits into valid action probabilities:

$$\pi(a_i \mid s, \boldsymbol{\theta}) = \frac{e^{z_i}}{\sum_j e^{z_j}}$$

Each output lies in `[0, 1]` and sums to 1 across all actions. *(Note: Continuous action policy networks were explicitly skipped in L8 and are **not** on the exam.)*

---

## 4. Training a Policy: Imitation Learning vs. Reinforcement Learning

| Dimension | Imitation Learning (Robotics / LLM Pretraining) | Reinforcement Learning (Policy Gradient) |
| :--- | :--- | :--- |
| **Training Data** | Paired `(state, expert_action)` demonstrations or next-token text pairs (originating from **Claude Shannon**'s sequence prediction / information theory) | Environment trajectories `(S_t, A_t, R_{t+1}, ...)` with **no expert action label** |
| **Objective** | Minimize prediction error against target action | Maximize **Performance `J(theta)`** (expected cumulative **Return**) |
| **Update Direction** | **Error-Based Gradient Descent** (`theta <- theta - alpha * grad(Error)`) | **Performance-Based Gradient Ascent** (`theta <- theta + alpha * grad(J)`) |

### Why Return, Not Immediate Reward?
* Immediate rewards only signal what happened on the very next step.
* **Chess analogy from L8**: You could capture 8 pawns, 2 rooks, 2 knights, and 2 bishops (huge intermediate rewards), and still get checkmated at the end. Only the **Return `G_t`** (cumulative future rewards) defines performance `J(theta) = v_pi(s_0)`.

$$\boldsymbol{\theta}_{t+1} = \boldsymbol{\theta}_t + \alpha \nabla_{\boldsymbol{\theta}} J(\boldsymbol{\theta}_t)$$

> 💡 **粵語解構 (Error-based vs Performance-based)**:
> 機械人跟人類示範做嘢、或者 LLM 預訓練預測下一個字，都有「標準答案」做對照，所以可以用 **Error-based Gradient Descent（減號）** 壓低誤差。
> 但 RL 冇人話你知邊個動作先啱，只有分數回報（Return）。所以唔係減誤差，而係定義表現指標 `J(theta)`，向住令表現變好嘅方向做 **Gradient Ascent（加號）**！

---

## 5. The Policy Gradient Theorem (Section 13.2)

We cannot differentiate `J(theta)` directly because changing `theta` alters which states the agent visits, and state transitions depend on unknown environment dynamics `p(s', r | s, a)`.

The **Policy Gradient Theorem** resolves this by proving that the gradient of `J(theta)` can be estimated from samples without knowing environment dynamics:

$$\nabla_{\boldsymbol{\theta}} J(\boldsymbol{\theta}) \propto \mathbb{E}_\pi \left[ G_t \frac{\nabla_{\boldsymbol{\theta}} \pi(A_t \mid S_t, \boldsymbol{\theta})}{\pi(A_t \mid S_t, \boldsymbol{\theta})} \right] = \mathbb{E}_\pi \left[ G_t \nabla_{\boldsymbol{\theta}} \ln \pi(A_t \mid S_t, \boldsymbol{\theta}) \right]$$

* `pi(A_t | S_t, theta)` and `grad_theta pi(A_t | S_t, theta)` come directly from our neural network library (e.g., `tf.GradientTape`).
* `G_t` (or a bootstrapped estimate) comes from sampled experience.
* *(Exam note: The mathematical proof is in Ch 13.2, but the professor skipped it in class and confirmed the proof is **not** tested.)*

---

## 6. Core Policy Gradient Algorithms (L8 Progression)

```
REINFORCE (Pure MC)
   |  Problem 1: High Latency (must wait for full episode for G_t)
   |  Problem 2: Unrestrained large updates whenever G_t is big
   v
REINFORCE with Learned Baseline (MC Actor-Critic)
   |  Fix Problem 2: Subtract Critic baseline V(S_t, phi) -> delta = G_t - V(S_t, phi)
   |  Remaining issue: Still Monte Carlo (must wait for full episode)
   v
TD Actor-Critic (True Online Actor-Critic)
   |  Fix Problem 1: Replace G_t with 1-step bootstrapped estimate R + gamma * V(S_{t+1}, phi)
   |  Updates per timestep!
```

### 6.1 REINFORCE (Monte Carlo Policy Gradient)
1. Initialize policy network `pi(a | s, theta)` and step size `alpha > 0`.
2. **Loop for each episode**: Generate a full episode `S_0, A_0, R_1, ..., S_{T-1}, A_{T-1}, R_T`.
3. **Loop for each step `t` in episode**:
   * Compute full return `G_t` from step `t` to `T`.
   * Update Actor:
     $$\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \alpha G_t \nabla_{\boldsymbol{\theta}} \ln \pi(A_t \mid S_t, \boldsymbol{\theta})$$

**Two Flaws of Pure REINFORCE (Highlighted in L8)**:
1. **High Latency**: Must wait until the entire episode ends before any update can happen.
2. **Unrestrained / Destabilizing Updates**: Even after the policy has converged to a good region, any trajectory with a large `G_t` still forces a large parameter change—even if the agent was *already* in a high-value state and the action added no extra advantage.

### 6.2 REINFORCE with Learned Baseline (Monte Carlo Actor-Critic)
Introduce a second neural network—the **Critic** `V(s, phi)`—to estimate the expected return from state `s` as a baseline:
* **Actor** (`pi` with weights `theta`): Selects actions and updates via policy gradient.
* **Critic** (`V` with weights `phi`): Predicts baseline state value `V(S_t, phi)`.

For each step `t` in the episode:
1. Compute actual return `G_t` (still Monte Carlo).
2. Compute advantage / error:
   $$\delta_t = G_t - V(S_t, \boldsymbol{\phi})$$
3. **Critic Update (Error-Based)** — Note the `+` sign derivation emphasized in L8:
   * Minimizing squared error `(delta_t)^2 = (G_t - V(S_t, phi))^2` gives gradient `-2 * delta_t * grad_phi V(S_t, phi)`.
   * Subtracting a negative gradient in Gradient Descent (`phi <- phi - alpha_v * (-delta_t * grad_V)`) turns into a **plus (`+`)** (absorbing `2` into `alpha_v`):
     $$\boldsymbol{\phi} \leftarrow \boldsymbol{\phi} + \alpha_v \delta_t \nabla_{\boldsymbol{\phi}} V(S_t, \boldsymbol{\phi})$$
4. **Actor Update (Attenuated by Baseline)**:
   $$\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \alpha_\theta \delta_t \nabla_{\boldsymbol{\theta}} \ln \pi(A_t \mid S_t, \boldsymbol{\theta})$$

> 💡 **粵語解構 (點解 Critic Baseline 可以幫 Actor 煞車？)**:
> 純 REINFORCE 只要見到總分 `G_t` 高就會大幅郁動神經網絡，但好多時「高分」只係因為你本身已經處於好有利嘅位置，並唔係個動作特別叻。
> 加咗 **Critic `V(S_t, phi)`** 做基準線之後，我哋睇 `delta = G_t - V(S_t, phi)`：
> * 如果實際結果同 Critic 預期一樣（`delta ≈ 0`），即係冇新資訊，**Actor 就唔會無謂改動參數**，策略得以穩定收斂！
> * 只有好過預期（`delta > 0`）先增加動作概率，差過預期（`delta < 0`）先減少。
> * 同時呢個 `delta` 正正就係 Critic 自己嘅誤差，用嚟訓練 `phi`（注意因為平方誤差求導出嚟有個負號，Gradient Descent 減負得正，所以 Critic 更新式都係加號！）。

### 6.3 TD Actor-Critic (One-Step Online Actor-Critic)
To fix REINFORCE's **high latency**, replace the full-episode return `G_t` with a **one-step TD bootstrapped estimate**:

$$G_{\text{est}} = R_{t+1} + \gamma V(S_{t+1}, \boldsymbol{\phi})$$
$$\delta_t = R_{t+1} + \gamma V(S_{t+1}, \boldsymbol{\phi}) - V(S_t, \boldsymbol{\phi})$$

**Algorithm Loop (Per Timestep)**:
1. Initialize Actor weights `theta`, Critic weights `phi`, learning rates `alpha_theta, alpha_phi > 0`.
2. Initialize starting state `S`.
3. **Loop for each timestep**:
   * Sample action `A ~ pi(. | S, theta)`, observe reward `R` and next state `S'`.
   * Compute `delta = R + gamma * V(S', phi) - V(S, phi)` (if `S'` is terminal, `V(S', phi) = 0`).
   * Update Critic: `phi <- phi + alpha_phi * delta * grad_phi V(S, phi)`
   * Update Actor: `theta <- theta + alpha_theta * delta * grad_theta ln pi(A | S, theta)`
   * Move `S <- S'`.

---

## 7. Exam Tips & Scope Guide (Directly from L8)

### Confirmed Reading & Scope
* **Textbook Reading**: **Chapter 13, Sections 13.1 – 13.5** (Professor updated this during L8 Q&A).
* **Explicitly NOT on the Exam (Confirmed in L8)**:
  * Mathematical derivation / proof of the Policy Gradient Theorem.
  * Continuous action policy neural networks (Ch 13.7 / Gaussian outputs).
  * *(Note: PPO, RLHF, and DPO were **not** taught in L8; the professor noted LLMs will be covered in the final lecture, while L9 will show 3 SOTA algorithms combining Value Function + Model + Policy.)*

### High-Yield Long Answer Exam Questions
The professor explicitly reminded the class that the **Final Exam is Long Answer**—you must be able to explain *why* each algorithmic change happens in plain words and equations:

1. **Why use Policy Gradients instead of Q-learning / DQN?**
   * Hit all 3 L8 reasons: (a) continuous action `argmax` is expensive, (b) `Q(s, a)` can be harder/more complex to represent than `pi(a | s)`, and (c) **State Aliasing / Non-Markovian observations** force value methods into 50/50 ties whereas policy methods learn optimal stochastic probabilities.
2. **Why does RL use Gradient Ascent on `J(theta)` instead of Gradient Descent on an error?**
   * Contrast with Imitation Learning: in RL there is no ground-truth action label to measure action error against, so we maximize performance (expected **Return**, not single-step reward).
3. **Explain the two weaknesses of REINFORCE and how Actor-Critic fixes both:**
   * **Weakness 1 (Unrestrained updates / high variance)** -> Fixed by subtracting **Learned Baseline `V(S_t, phi)`** (`delta = G_t - V(S_t)`), so updates attenuate to zero when returns match expectations.
   * **Weakness 2 (High latency / must wait for episode end)** -> Fixed by replacing Monte Carlo `G_t` with **TD Bootstrapping** (`R + gamma * V(S')`), enabling per-timestep updates.
4. **Why is there a `+` sign in both the Actor update AND the Critic update?**
   * **Actor** uses `+` because it performs **Gradient Ascent** on performance `J(theta)`.
   * **Critic** uses `+` because it performs **Gradient Descent** (`-`) on squared error `(G - V)^2`, and differentiating `-V` brings out a minus sign (`-` times `-` = `+`).
