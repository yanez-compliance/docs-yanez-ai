---
date: 2026-12-23
categories:
  - Backend API
  - Android
---

# Strong device check in record validation

`POST /api/partners/records/validate` can now tell selected partners whether the
Android phone that registered a key passed Google's strictest device check. In
production, Yanez also requires that level for some Android registrations.

<!-- more -->

## :material-rocket-launch: New

- **`registration_strong_integrity` field.** Yanez turns it on per partner
  account. If you rely on it, refuse the signature when it is `false` or
  missing. See
  [Strong Device Check](../../yid/api/backend-api.md#strong-device-check) for
  what each value means.
- The field is available in test and production, for selected partner accounts.
  To request it, [contact Yanez](../../support.md#get-in-touch).

If the check isn't on for your account, your responses don't change.

## :material-wrench: Changed

- **Android phones must reach `MEETS_DEVICE_INTEGRITY`** in Google Play
  Integrity to register. Phones that reach only the basic level, which includes
  many rooted phones, are refused.
- **Some Android phones must reach the stricter `MEETS_STRONG_INTEGRITY` level**
  to register in production:
    - Phones that register from the link of a partner with the strong device
      check.
    - Phones that connect from a data center IP address, which can include a VPN.
      This applies to users of every partner, and also when a registered phone
      signs in to Yanez. Features such as Pulse approvals can fail until the user
      changes networks.

See [Device Requirements](../../yid/platforms/android.md#device-requirements).
