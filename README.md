# FreelanceEscrowJudge

GenLayer Intelligent Contract that judges freelance deliverables against the client brief and decides escrow release, refund, or split.

## How it works

1. `open_case(case_id, brief, deliverable, client_claim)` records a dispute.
2. `adjudicate(case_id)` asks validators to judge whether the deliverable evidence satisfies the brief under the platform rules set at deployment. The leader proposes a verdict, score, and release percentage; validators independently re-judge and must agree on the verdict within a score tolerance.
3. `get_case(case_id)` returns the stored JSON record with status, verdict, score, release_percent, and reason.

Verdicts: `release` (brief substantially met), `refund` (not met at all), `split` (partially met).

## Contract

- Source: `contracts/escrow_judge.py`
- Network: GenLayer Studio testnet
- Built for the GenLayer Builders journey by kaniasemut.
