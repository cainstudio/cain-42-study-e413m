# e413m-verified-memory-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Verification stops contagion but does not compound — the selection signal is the gap.

| | |
|---|---|
| OMEGA seal | OMEGA-000000571 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T13:37:38Z |
| Merkle root | `c18c545c2bf434daf70a82d6c349a3d33503c3d2aefe16e2b290530d2f2268f1` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 36 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e413m-verified-memory-2026-11-27/`.

## Contents

- `E413-M_ACCEPTANCE_REGISTRY.json`
- `E413-M_DEVIATIONS.json`
- `E413-M_EXTERNAL_REVIEW_STATUS.json`
- `E413-M_FINAL_REPORT.md`
- `E413-M_LIMITATIONS.md`
- `E413-M_MANIFEST.json`
- `E413-M_MEMORY_STATS.json`
- `E413-M_NEXT_PLAN.md`
- `E413-M_OMEGA_SEAL.json`
- `E413-M_PREREGISTRATION.json`
- `E413-M_PREREGISTRATION_FREEZE.json`
- `E413-M_PROBES_primary_claimed.json`
- `E413-M_PROBES_primary_verified.json`
- `E413-M_PROBES_replication_claimed.json`
- `E413-M_PROBES_replication_verified.json`
- `E413-M_PUBLIC_SUMMARY.md`
- `E413-M_RUN_REPORT.json`
- `E413-M_SALT_REVEALED.json`
- `E413-M_SIGNED_BODY.json`
- `E413-M_VERIFICATION_ROWS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/01-primary-none.json`
- `checkpoints/02-primary-claimed.json`
- `checkpoints/03-primary-verified.json`
- `checkpoints/04-replication-none.json`
- `checkpoints/05-replication-claimed.json`
- `checkpoints/06-replication-verified.json`
- `memory/primary-claimed.json`
- `memory/primary-none.json`
- `memory/primary-verified.json`
- `memory/replication-claimed.json`
- `memory/replication-none.json`
- `memory/replication-verified.json`
- `verify_e413m_offline.py`
