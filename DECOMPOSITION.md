# DECOMPOSITION — the task in named parts, before any code

**The task:** given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop changes, and recommend one route in writing.

## 1. The subproblems

| # | Subproblem | What it does |
|---|-----------|--------------|
| P0 | **Fix the shop and the measurement** | Fixes the shop (`ShopParams`, fee `order_fixed_cost`), γ = 0.95, the scoring rule (`score_policy` = exact expected discounted return from stock 5, endless shop) and the ten seeds. Everything else uses these unchanged. |
| P1 | **Order-up-to sweep** | Simulates the shop for each level S, and keeps the level with the best simulated return. Needs a simulator only. |
| P2 | **Value iteration** | Turns the table P, R into the optimal policy. My part: the Bellman backup (V -> Q(s, a)). The driver repeats it until V settles. Needs the model. |
| P3 | **Q-learning** | Learns Q(s, a) from sampled days with no model. My part: ε-greedy choice and the Q update. The driver runs the days. Needs experience only. |
| P4 | **Compare under one rule** | Scores the three policies with P0's rule, reports regret (optimum minus score) and cost (env steps, backups, sec/run) and the spread over seeds. |
| P5 | **Change one condition** | 4a: how far the best order-up-to rule is from the optimum over a range of fees. 4b: pick one fee K > 0 and rerun P1-P4. 4c: give Q-learning and the sweep the same number of days (1,000 to 100,000). |
| P6 | **Record and argue** | Writes `results.json` from the notebook's numbers. Writes `JUSTIFICATION.md`: the choice, the reasons, what would reverse it, what cannot be settled. |

*Completeness and no overlap.* Every deliverable in the README (3 routes, the common rule, the changed condition, the written choice) belongs to exactly one subproblem. A reader can check this by going through the README's Parts 1-5: Part 1 = P0 + P1, Part 2a = P2, Part 2b = P3, Part 3 = P4, Part 4 = P5, Part 5 = P6. P1, P2 and P3 do not share code: each gets a policy table, and only P4 looks at the results.

*Smaller set?* P0 could be merged into P4, but I keep it separate. The shop, γ, the rule and the seeds are what make the comparison fair, so they must be fixed once, before any route runs, and not be redefined inside a route.

## 2. Inputs, outputs and data flow

| Subproblem | Input | Output |
|-----------|-------|--------|
| P0 | `ShopParams` (prices, demand distribution, fee K), γ, start stock 5, seed list (10 ints) | the scoring function `policy -> float` (tenge), the optimum value for regret |
| P1 | shop simulator, γ, levels S = 0..S_max, n_episodes, seeds | `TablePolicy` (stock -> order) for the best S, its simulated score, env steps used |
| P2 | model arrays P `(S, A, S')`, R `(S, A)`, γ, current V `(S,)` | `Q (S, A)` from my backup; the driver then gives the converged V and the greedy `TablePolicy`, backups used |
| P3 | shop as a sampler (one day at a time), γ, n_steps, α schedule, ε, seed | `Q (S, A)` (from my `epsilon_greedy` and `q_update`), greedy `TablePolicy`, env steps |
| P4 | three `TablePolicy` objects per seed, P0's scorer | table: score, regret, sd/min/max over seeds, env steps, backups, sec/run |
| P5 | P4's pipeline, a list of fees, one chosen K, budgets in days | regret versus fee (4a), the P4 table at K (4b), regret versus days for Q-learning and the sweep (4c) |
| P6 | all tables above | `results.json`, `JUSTIFICATION.md` |

**Data flow.** P0 -> P1, P2, P3 (shop, γ, seeds) -> three policies -> P4 (scores with P0's rule) -> P5 reruns P1-P4 with K changed and with budgets changed -> P6.

**Wrong or unusable input.** P2 stops at a maximum number of sweeps and reports "did not converge" rather than a policy. A policy from any route must give a legal order (0 <= order <= capacity minus stock) at every stock; the legal mask is applied in the choice and in the greedy extraction. The checks `check_bellman_backup` and `check_q_learning` must pass before P4 runs. A route that crashes or returns an illegal policy is reported as missing, not filled in with another route's number. If the sweep or Q-learning is given too few days, the result is flagged (the sweep needs at least 2,200).

## 3. Constraints, assumptions and the reason for the split

**Constraints.**
- P0: one scoring rule, one γ, the same ten seeds for every route that uses randomness.
- P1: may simulate, may not read P or R.
- P2: may use P and R, uses no days.
- P3: may use sampled days only, never P or R.
- P4, P5: the same shop, γ, rule and seeds for all three routes, and only one condition changes at a time (the fee).
- P6: every quoted number comes from my own notebook run.

**Assumptions.**
- The shop is stationary (demand and prices do not change), so a table policy is enough. This matters for P1, P2 and P3.
- Lead time is zero and unmet demand is lost, so the shelf stock is a Markov state. This matters for P2 and P3.
- The endless shop with γ = 0.95 is a fair stand-in for a manager's real horizon. This matters for P0, and so for everything that is compared.
- Ten seeds are enough to see the spread (not enough to prove a ranking). This matters for P4 and P6.

**Why this split.** I split by the information each route needs (simulator, model, experience only), because the question of the lab is "which way of finding a policy to trust", and the routes differ exactly in what they need and what one day costs. Measurement is a separate subproblem, so that no route can score itself in a different way.

**Alternative I rejected.** One end-to-end pipeline per route (route + its own evaluation + its own report), merged at the end. I rejected it because each pipeline would be free to choose its own evaluation (simulated return for the sweep, V from the table for value iteration, a running average for Q-learning), and the numbers could not be compared. A common scorer (P0) and a common comparison (P4) are what make "regret" mean the same thing for the three routes.

**Assumption that would hurt most.** That P and R, as given to value iteration, are the true shop. If they were wrong, value iteration would be exactly optimal for a shop that does not exist, and my "regret" scored against it would be too, while Q-learning and the sweep, which learn from real days, would be the ones to follow.
