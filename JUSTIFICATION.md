# JUSTIFICATION — which route, and why
**My recommendation.** If the manager knows the transition table (how demand works and the prices), use **value iteration**. If the manager only knows the days that have passed, use **Q-learning with about 30,000 days or more**. Do not use the order-up-to sweep when the shop pays a delivery fee.

All numbers below come from my notebook. I used γ = 0.95. The score is the exact expected discounted return from starting stock 5 in an endless shop. I used seeds 0–9.

## 1. What was held identical

I wrote three functions: `bellman_backup` (value iteration), `epsilon_greedy` and `q_update` (Q-learning). The shop, the drivers, the scoring and `compare_strategies` were given.

My checks passed: `check_bellman_backup` said "all three tests passed" and `check_q_learning` said "all tests passed". The last cell said "nothing missing in the notebook itself". The checks test the shapes and values of the backup on three small cases, and they test that the update changes only Q(state, action). They do not test that Q-learning really learns a good policy.

The same for all three routes: the shop (capacity 10, price 500, unit cost 300, holding cost 40, shortage cost 100), γ = 0.95, the scoring rule and the ten seeds (`SEEDS = range(10)` in the Part 1 cell). Q-learning used the given settings: α = 0.5 (it gets smaller with the number of visits), half-life 50, ε = 0.2. I did not change them.

One thing was not the same: the number of days. In Parts 3 and 4b the sweep used 33,000 days, Q-learning used 100,000 days, and value iteration used 0 days. In Part 4c both routes that use days got the same budget.

## 2. Why each route behaves as it does

**Value iteration** repeats the Bellman backup: Q(s,a) = R(s,a) + γ Σ P(s'|s,a) V(s'). When γ < 1, each repeat brings V closer to one fixed answer, so the result is the optimal policy. It needs the table P and R, and it uses no days. This matches my run: on the lecture shop it stopped after 386 sweeps (25,476 backups, 0 days), and its score of 8,460.2 is the best possible score. It cannot be used when the table is not known. If the table is wrong, the policy is optimal only for a shop that does not exist.

**Q-learning** does the same backup, but from one real day at a time, not from the whole table. With a step size that gets smaller and enough exploration, it should reach the same answer. But with a limited number of days it still has noise. This matches my run: after 100,000 days the mean regret on the lecture shop is 39.2 tenge, not 0, and the score changes from seed to seed (sd 41.5). It is weak when there are too few days (see Part 4c).

**The order-up-to sweep** only searches one small family of rules: "order up to S". It tries each S and keeps the best one. It is optimal only if the best policy is in this family. Without a fee it is: the best level is 4 and the best policy is "order up to 4 when stock ≤ 3". With a fee of 200 it is not: the best policy is "order up to 6 when stock ≤ 2". This policy waits until stock is low and then orders a lot. An order-up-to rule cannot do that. So the sweep's regret (983.3) is a floor set by the family of rules. More days do not remove it.

## 3. What was measured

**Lecture shop (no fee, 10 seeds).** The best possible score is 8,460.2.
- Sweep: score 8,460.2, regret 0.0, sd 0.0, 33,000 days. All ten seeds picked level 4.
- Value iteration: score 8,460.2, regret 0.0, 0 days.
- Q-learning (100,000 days): mean score 8,421.0, sd 41.5, min 8,341.5, max 8,460.2, mean regret 39.2.

**Choosing the fee (Part 4a).** The regret of the best order-up-to rule (level 4 every time) was: K = 50: 54.3; K = 100: 352.1; K = 200: 983.3; K = 300: 1,896.2; K = 400: 2,864.5. I chose **K = 200** because the loss is big (5,082.2 compared with the best score of 6,065.5), so it is not just noise. Also, 200 tenge is the margin of one unit, so it is a realistic fee. K = 50 is too small, and K = 400 is an extreme case.

**Shop with K = 200 (10 seeds).**

| Route | Mean score | sd | Mean regret | Days | Seconds per run |
|---|---|---|---|---|---|
| Order-up-to sweep | 5,082.2 | 0.0 | 983.3 | 33,000 | 0.82 |
| Value iteration | 6,065.5 | 0.0 | 0.0 | 0 | 0.03 |
| Q-learning | 5,979.3 | 108.2 | 86.2 | 100,000 | 4.07 |

**Same number of days (Part 4c, K = 200, 10 seeds).** Mean regret of Q-learning compared with the sweep:
- 1,000 days: 641.8 and 1,004.2 (the sweep needs at least 2,200 days, so it used 2,200)
- 3,000 days: 351.4 and 1,004.2
- 10,000 days: 204.6 and 1,004.2
- 30,000 days: 46.2 and 983.3
- 100,000 days: 86.2 and 983.3

Worst seed of Q-learning at these budgets: 1,424.8, 747.6, 687.3, 135.5, 373.9. Worst seed of the sweep: 1,192.5 up to 10,000 days, and 983.3 after that.

**Why regret, and why the same seeds?** With a fee, scores can be negative, so a percentage of the score means nothing. Regret (best score minus the route's score, in tenge) is easy to compare. I used the same seeds for all routes so that only the route is different, not the luck.

## 4. The choice, and what would reverse it

**I recommend value iteration for a manager who knows the transition table.** It uses no days, it takes 0.03 seconds, and its regret is 0.0 in both shops. The sweep has regret 983.3 at K = 200, and Q-learning has 86.2 (sd of the score 108.2).

**For a manager who knows only the days that have passed,** value iteration cannot be used. Then I recommend Q-learning. With 30,000 days its mean regret is 46.2, and even its worst seed (135.5) is much better than the sweep (983.3). But one day costs one day: 30,000 days is about 82 years. So this experience must come from a simulator or from many similar shops, not from one real shop.

**What would change my recommendation:**
- **No fee (K = 0).** The sweep reaches the best score (regret 0.0). It is the simplest route, so a manager who can simulate the shop should use it.
- **Very few days.** At 1,000 days, Q-learning has a lower mean regret (641.8), but its worst seed (1,424.8) is worse than the sweep's worst seed (1,192.5). If one bad run is not acceptable, the sweep can be a safer choice.
- **The table is unknown or wrong.** Value iteration cannot be used, or it solves the wrong shop.
- **Time.** Q-learning takes 4.07 seconds per run and the sweep 0.82 seconds, compared with 0.03 for value iteration. This is not a problem here, but it could be in a bigger shop.


## 5. What this comparison cannot settle

- **One shop, ten seeds.** I tested the lecture shop and one fee (K = 200). The ranking can be different for other demand or other fees.
- **Seed spread.** Q-learning's regret at 100,000 days (86.2) is higher than at 30,000 days (46.2). This difference is about the same size as the spread between seeds (sd 40.5 and 108.2), so I do not say that more days made it worse. I only say that the order between the larger budgets is not clear.
- **Settings I did not change.** I used the given α, half-life and ε. Other settings can change Q-learning's results.
- **The sweep's sd of 0.0** only means that all ten seeds picked level 4. It does not mean the sweep is more reliable in general. Its error comes from the small family of rules, not from noise.
- **What I would run next:** more seeds (for example 50), two or three more fees, and two or three settings of α and ε. This would make the ranking more reliable. It also makes my claim about 30,000 days weaker: it is a point from five budgets and ten seeds, not a sharp limit.

## 6. AI-use declaration

I used Claude (Anthropic) as an assistant. It helped me to: understand the task and plan the order of work.It helped to
write a code, but all interpretation write by myself.
