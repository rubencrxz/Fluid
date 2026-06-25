# 🧭 Fluid and the Escalation of the Escaltion of the Escalation

In a Fluid audit contest at Sherlock, I submitted a finding involving a rebalance mechanism that could become blocked after certain local borrow states. At a high level, the issue was that pending accounting differences could accumulate in one part of the system, while the rebalance path responsible for synchronizing those differences with the liquidity layer could revert instead of completing the reconciliation.

The submission went through a highly inconsistent judging process: it was treated as valid during escalation, later invalidated, then reconsidered again after additional evidence was provided. It was ultimately dismissed using an argument I believe was technically incorrect, including the claim that the affected rebalance path was not time sensitive, despite the function being responsible for keeping protocol accounting synchronized after state changing activity.
