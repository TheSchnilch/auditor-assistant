# General Bug Validity

## Description

This document defines the baseline requirements every finding must satisfy before severity is evaluated. A technically sound, realistic, and correctly scoped finding is the prerequisite for any payout consideration. Findings that fail any criterion below are invalid regardless of the severity claimed.

## Validity Requirements

A finding is only valid if it satisfies all of the following:

### 1. Technical Precision

The report must identify the exact vulnerable code path — specific contract, function, and line numbers — and trace how that path leads to the claimed harm. Vague statements such as "this function could be exploited" or "the accounting may be incorrect" are insufficient. The report must show:

- The precise sequence of calls or state transitions an attacker performs.
- How each step produces or depends on the preceding state.
- A concrete end-state where user or protocol funds are lost, locked, or incorrectly distributed.
- It must be checked that the state of the contract that is required for the bug is reachable

A finding that cannot be reduced to a reproducible sequence of on-chain actions is not valid.

### 2. No Trusted Privileged Roles Required

Roles might be defined in Roles.md in this case follow the instructions there otherwise follow the instructions below.

The attack path must be executable by an unprivileged external actor without any action from a trusted privileged address.

The High severity definition creates one narrow exception: an attack that requires only **common admin actions** (routine parameter updates that admins regularly perform in the normal course of protocol operation) may qualify at High. An action is a "common admin action" only if it is a routine, non-emergency operation that admins perform regularly as part of normal protocol maintenance. Actions that would constitute an abuse of privilege, a deliberate protocol misconfiguration, or a deviation from normal operating procedure are not common admin actions and do not qualify for this exception.

Attacks that require a privileged role to act maliciously, to be compromised, or to perform an unusual action outside normal operations are out of scope.

### 3. Realistic and Atomic Attack Path

The attack must be executable under realistic on-chain conditions:

- Every precondition the attacker depends on must be reachable through permissionless actions or normal protocol usage, not hypothetical future states.
- If the attack requires a specific token balance, liquidity level, or external protocol state, the report must demonstrate that this precondition is achievable without relying on conditions that are practically impossible to arrange (e.g., the attacker must control the majority of a deep liquidity pool at zero cost).

### 4. Material, Direct Harm

The finding must produce a concrete, quantifiable harm to users or the protocol. Acceptable harms include direct loss of user funds, permanent freezing of funds, or severe disruption of core protocol functionality. The following are not valid impact claims on their own:

- Incorrect state that does not cause fund movement.
- Theoretical economic inefficiency or "missed opportunity" yield.
- Rounding errors on small amounts.
- Impacts that are covered by existing out-of-scope exclusions in the bug bounty rules.

### 5. In-Scope Code and Impact

The vulnerable code must be in the scope if a scope file is provided. The harmful outcome must be caused by a bug in protocol code — impacts caused solely by external oracle failures, external protocol misbehaviour, or LST/LRT depegging that the protocol does not directly cause are out of scope.

## Feasibility Gate (Apply Before Severity)

Before assigning any severity, the finding must pass a realistic feasibility check. This gate is applied aggressively — default to downgrading when in doubt.

### State Probability Thresholds

Classify the required precondition state and apply the corresponding severity ceiling:

| Required State | Estimated Occurrence | Severity Ceiling |
|----------------|---------------------|-----------------|
| Normal operating state — the contract reaches this state routinely during regular usage over weeks/months or the attacker can bring the contract into that state easily | >50% of operational lifetime | Uncapped (use impact matrix) |
| Niche but plausible — requires a specific combination of user actions or market conditions that occur occasionally | 10%–50% of operational lifetime | **High** ceiling |
| Unlikely edge case — requires a rare sequence of events, specific market conditions, or timing that happens infrequently | 1%–10% of operational lifetime | **Low** ceiling |
| Extreme edge case — requires conditions that almost never occur in real deployments | <1% of operational lifetime | **Low** ceiling |
| Theoretical only — requires conditions that are practically impossible under normal protocol operation | <0.1% / near-impossible | **Informational** |

### Extreme Edge Case Examples (Auto-Downgrade to Low or Lower)

The following preconditions are extreme edge cases by definition. A finding that requires any of these as a precondition is capped at **Low** unless the impact is catastrophic AND the condition is demonstrably reachable by the attacker:

- Withdrawal of ≥90% of total protocol TVL from a specific pool or contract before the attack
- Market price crash of ≥80% from current levels within the attack window
- A token depegging by ≥2% from its peg
- Near-zero liquidity in a pool that normally holds deep liquidity
- Block timestamps or block numbers reaching values that are decades away
- Integer overflow/underflow only triggerable with asset amounts exceeding realistic market caps
- Simultaneous failure of multiple independent external protocols or oracles
- Attacker controlling the majority of staked/deposited assets in a mature protocol

### Feasibility Self-Check (Mandatory for Every Finding)

Before assigning severity, answer all of the following:

1. **Is the required state currently present in the contract, or will it arise naturally within weeks of normal operation?** If yes → feasibility confirmed. If no → estimate probability and apply ceiling from the table above.
2. **Can the attacker themselves create the required precondition without trusted roles?** If the precondition depends on organic user behavior, market movements, or external events the attacker cannot control or force, the state probability must be evaluated conservatively.
3. **Does the impact persist, or does it self-correct?** Bugs where the protocol auto-recovers (e.g., next rebase, next rebalance, next price update restores correct state) have significantly reduced impact — cap one tier lower than the matrix result.
4. **Is the extractable value bounded?** If the attacker's profit is capped by a per-transaction limit, a fee, or the pool size at the moment of attack, use the realistic bounded amount — not the theoretical maximum — when placing on the severity matrix.
5. **Has the condition ever occurred on mainnet for this or similar protocols?** If yes, it is not an extreme edge case. If no, apply skepticism and require explicit justification for why it would occur.

## Severity Calibration

Once a finding passes all validity requirements and the feasibility gate above, severity is assigned. Apply the feasibility ceiling from the state probability table — the lower of (impact matrix result) and (feasibility ceiling) is the final severity.

- **Critical**: Direct, material loss or permanent freezing of funds affecting the protocol broadly; no privileged access required; the attack path is permissionless and realistic; the required state arises in normal operation.
- **High**: Fund loss or freezing limited to a subset of users, or significant disruption of core functionality; the attack path may require specific conditions, but those conditions are realistic and occur in at least 10% of the protocol's operational lifetime; the only permissible privileged involvement is a common admin action as defined above.
- **Medium**: The bug is real but requires a niche state (1%–10% occurrence) or the extractable impact is limited; the scenario is uncommon but not implausible.
- **Low**: Extreme edge case preconditions, negligible extractable value, or the protocol self-corrects before harm is realized.
- **Informational**: Theoretical bugs with no realistic attack path under expected operating conditions.

Severity must not be inflated by:

- Assuming worst-case market conditions that are not realistically achievable by the attacker.
- Chaining an in-scope bug with an out-of-scope precondition (e.g., a trusted role acting maliciously, a depegged LST) to reach a higher impact.
- Reporting theoretical maximum loss without demonstrating that the attacker can actually extract that amount under realistic constraints.
- Treating an impact that affects only a small or bounded amount of funds as protocol-wide.
- Using a state that requires ≥90% TVL withdrawal, ≥80% price crash, or equivalent extreme preconditions to justify a High or Critical rating.
- Claiming "the protocol could be in this state" without demonstrating it arises naturally or is forceable by the attacker.

If the realistic extractable value under achievable conditions places the finding in a lower severity tier than the theoretical maximum, the lower tier applies. When in doubt between two severity tiers, apply the lower one.
