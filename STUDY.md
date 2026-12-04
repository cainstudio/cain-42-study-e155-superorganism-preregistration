# e155-superorganism-preregistration-2026-11-23

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000086 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-23T21:15:43Z |
| Merkle root | `b95afb1137ac2445876da0066c7ff38705538da9bce66fe9daba6253f483f228` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 7 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e155-superorganism-preregistration-2026-11-23/`.

## Contents

- `E155_PREREGISTRATION.json`
- `E155_PREREGISTRATION.md`
- `G0_DOMAIN_CALIBRATION.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `e155-prereg.json`
- `verify_e155_prereg.py`
