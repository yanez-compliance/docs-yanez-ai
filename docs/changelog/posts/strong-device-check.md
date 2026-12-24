---
date: 2026-12-23
categories:
  - Backend API
  - Android
---

# Strong device check in record validation

In the test environment, `POST /api/partners/records/validate` can now tell you
whether the Android phone that registered a key passed Google's strictest device
check.

<!-- more -->

## :material-rocket-launch: New

- **`registration_strong_integrity` field.** Yanez turns it on per partner
  account. If you rely on it, refuse the signature when it is `false` or
  missing. See
  [Strong Device Check](../../yid/api/backend-api.md#strong-device-check) for
  what each value means.
- The field is available in the test environment only. Ask
  [Yanez](../../support.md#get-in-touch) to turn it on for your account and to
  confirm the production date.

If the check isn't on for your account, your responses don't change.

## :material-wrench: Changed

- **Android phones must reach `MEETS_DEVICE_INTEGRITY`** in Google Play
  Integrity to register. Phones that reach only the basic level, which includes
  many rooted phones, are refused. See
  [Device Requirements](../../yid/platforms/android.md#device-requirements).
