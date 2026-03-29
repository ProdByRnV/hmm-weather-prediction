# Hidden Markov Model — From Scratch in Python

A clean, dependency-light implementation of a Hidden Markov Model (HMM) built entirely from scratch in Python. Covers all core inference algorithms and is applied to a classic Weather Prediction task.

---

## Algorithms Implemented

| Algorithm | Purpose |
|-----------|---------|
| **Forward** | Compute the probability of an observation sequence — P(O \| λ) |
| **Backward** | Cross-validate P(O \| λ) from the reverse direction |
| **Viterbi** | Decode the most probable hidden state sequence |
| **Log-Likelihood** | Score sequences using the Forward algorithm |

---

## Dataset — Weather (Option B)

| | Walk | Shop | Clean |
|---|---|---|---|
| **Sunny** | 0.60 | 0.30 | 0.10 |
| **Rainy** | 0.10 | 0.40 | 0.50 |

**Hidden States:** `Sunny`, `Rainy`  
**Observations:** `Walk`, `Shop`, `Clean`

---

## Project Structure

```
hmm-from-scratch/
│
├── hmm.py              # HMM class (Forward, Backward, Viterbi, Evaluation)
├── main.py             # Driver script — runs all parts of the assignment
├── requirements.txt
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/hmm-from-scratch.git
cd hmm-from-scratch
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run

```bash
python main.py
```

---

## Sample Output

```
Initial Probabilities (π)
  π(Sunny) = 0.6
  π(Rainy) = 0.4

Transition Matrix (A)
               Sunny     Rainy
     Sunny    0.7000    0.3000
     Rainy    0.4000    0.6000

============================================================
FORWARD ALGORITHM
============================================================

Sequence : Walk → Shop → Clean
P(O | λ) = 0.035640

Forward trellis α:
  t=0  [Walk]  Sunny: 0.360000  Rainy: 0.040000
  t=1  [Shop]  Sunny: 0.080400  Rainy: 0.052800
  t=2  [Clean]  Sunny: 0.007740  Rainy: 0.027900

============================================================
PART 4 — VITERBI ALGORITHM
============================================================

Best Path   : Sunny → Rainy → Rainy
Probability : 0.012960

============================================================
PART 5 — EVALUATION
============================================================

Task 5.1 — Prediction Accuracy: 100.00%

  Sequence                        Predicted                  True                       Match
  -------------------------------------------------------------------------------------
  Walk → Shop → Clean             Sunny → Rainy → Rainy      Sunny → Rainy → Rainy      ✔
  Walk → Walk → Shop              Sunny → Sunny → Sunny      Sunny → Sunny → Sunny      ✔
  Clean → Clean → Walk            Rainy → Rainy → Sunny      Rainy → Rainy → Sunny      ✔
  Shop → Clean → Walk             Rainy → Rainy → Sunny      Rainy → Rainy → Sunny      ✔
  Walk → Clean → Clean            Sunny → Rainy → Rainy      Sunny → Rainy → Rainy      ✔

Task 5.2 — Log-Likelihoods:
  Sequence                          Log-Likelihood
  ------------------------------------------------
  Walk → Shop → Clean                    -3.334287
  Walk → Walk → Shop                     -2.850490
  Clean → Clean → Walk                   -3.642378
  Shop → Clean → Walk                    -3.472156
  Walk → Clean → Clean                   -3.563622
```

A bar chart of log-likelihoods is also saved as `log_likelihoods.png`.

---

## Key Formulas

**Forward recursion**

$$\alpha_t(i) = \left[\sum_{j=1}^{N} \alpha_{t-1}(j) \cdot A_{ji}\right] \cdot B_i(o_t)$$

**Backward recursion**

$$\beta_t(i) = \sum_{j=1}^{N} A_{ij} \cdot B_j(o_{t+1}) \cdot \beta_{t+1}(j)$$

**Viterbi recursion**

$$\delta_t(i) = \max_j\left[\delta_{t-1}(j) \cdot A_{ji}\right] \cdot B_i(o_t)$$

---

## Notes

- No external HMM libraries are used — `numpy`, `hmmlearn`, etc. are intentionally excluded.
- The only dependency is `matplotlib` for the optional log-likelihood plot.
- All probability matrices are validated on initialization (rows sum to 1, all values ≥ 0).

---

## License

MIT
