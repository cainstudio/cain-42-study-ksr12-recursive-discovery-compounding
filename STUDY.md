# ksr12-recursive-discovery-compounding-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001616 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T23:25:43Z |
| Merkle root | `39340911deefbfe55758e09535dabb2a3d73cbb7f0544d53c3e4b78fb137cbac` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **SUPPORTED** |
| Files | 25 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr12-recursive-discovery-compounding-2026-12-01/`.

## Contents

- `KSR12_ADVERSARIAL_REPORT.json`
- `KSR12_CAUSAL_MEMORY.json`
- `KSR12_COST_LEDGER.json`
- `KSR12_EXTERNAL_REPRODUCTION_PACKAGE/ATTESTATION_TEMPLATE.json`
- `KSR12_EXTERNAL_REPRODUCTION_PACKAGE/EXPECTED.json`
- `KSR12_EXTERNAL_REPRODUCTION_PACKAGE/README.md`
- `KSR12_EXTERNAL_REPRODUCTION_PACKAGE/verify_reproduce_ksr12.py`
- `KSR12_FAILURE_REGISTER.json`
- `KSR12_FREEZE.json`
- `KSR12_GENERATION_LEDGER.json`
- `KSR12_HYPOTHESIS_REGISTER.json`
- `KSR12_LIVE_ANTHROPIC_RESULTS.json`
- `KSR12_MECHANISM_REGISTRY.json`
- `KSR12_NEXT_BOTTLENECK.md`
- `KSR12_PHASE0_FORENSIC_KSR11.json`
- `KSR12_PREREGISTRATION.json`
- `KSR12_REPORT.json`
- `KSR12_REPORT.md`
- `KSR12_TAMPER_REPORT.json`
- `KSR12_TRANSFER_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBKEY.hex`
- `SIGNATURE.json`
- `verify_ksr12_offline.py`
