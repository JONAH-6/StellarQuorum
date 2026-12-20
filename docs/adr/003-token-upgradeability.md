# ADR 003: Token upgradeability

## Decision

The QUORUM token remains non-upgradeable for now.

## Rationale

The token is the accounting and voting-power foundation of the protocol. An
upgrade authority could change balances, delegation, staking, or SEP-41
semantics after holders have relied on them. Keeping the deployed token
immutable makes the trust boundary explicit and avoids introducing an
additional privileged key. Governance contract upgrades remain available for
governance logic, while a token defect requires a separately governed token
migration.

This decision can be revisited through a future ADR that specifies a timelock,
upgrade event, migration guarantees, and a governance-controlled authority.
