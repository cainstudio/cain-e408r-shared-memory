# E408R — shared-memory RSI

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Sealed evidence bundle: `e408r-shared-memory-rsi-2026-11-27`.

- OMEGA seal: **OMEGA-000000554** (ALLOWED)
- Merkle root: `None`

## Verify

```bash
cd bundle
python3 -I verify_e408r_offline.py .
```

The verifier imports no CAIN code. A seal certifies re-verification at sealing time; it is not an
external review. See `bundle/LIMITATIONS.md` and `bundle/MANIFEST.json`.
