# Identity and Keys

## Yanez Identity ID

A `yid` is the stable unique Yanez ID for a user — a unique identifier, not a
KYC identity. Partner APIs treat it as an opaque 32-character hex string.
Do not infer internal structure from the value.

## Bio-Derived Keys (BLS)

The YanezYID mobile app derives cryptographic keys from the user's biometric
on the device. Mobile camera images stay on the device. See
[Web App Integration](../yid/platforms/web.md#choose-a-flow) for browser capture.

The scheme is **BLS12-381 G2Basic**:

| Item | Size |
| --- | --- |
| Group public key (G1) | 48 bytes (96 hex chars) |
| Signature (G2) | 96 bytes (192 hex chars) |

DST: `BLS_SIG_BLS12381G2_XMD:SHA-256_SSWU_RO_NUL_`

## Threshold Tiers

Each Yanez record has multiple assurance levels called **threshold tiers**
(e.g. `low`, `medium`, `high`). Tiers are ordered — `low < medium < high`.
Each tier has its own distinct group public key.

A higher tier means greater biometric agreement and higher assurance.
Step-up authentication requires `matched_tier ≥ required_tier`.

## Address

Each BLS public key has a derived **address**:

```
EIP-55(keccak256(pubkey_g1)[-20:])
```

This is a stable, human-referenceable identifier. It is **not** a usable
Ethereum address. See [Callback Verification](../yid/callback.md) for the derivation
function.

## Public Key Binding

A Yanez record carries one group public key per threshold tier. Partners can
call the record validation API to check whether a supplied public key is bound
to a specific `yid`. The validate endpoint tests membership only — it never
enumerates all keys on a record.
