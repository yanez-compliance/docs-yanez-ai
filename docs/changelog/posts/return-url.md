---
date: 2026-12-15
categories:
  - iOS
  - Android
  - Docs
---

# Return URL in YanezYID 1.7.0

YanezYID 1.7.0 for iOS and Android lets you return users to your page after
approval using your own request IDs.

<!-- more -->

## :material-rocket-launch: New

- **`return_url` parameter.** When the user opens your link in the browser on
  the same phone, YanezYID opens `return_url` there after the user approves
  and your callback accepts the signed decision. A decline does not open it.
  See [Return URL](../../yid/deep-link-signing.md#return-url).
- **Partner request IDs.** No prefix is required. Set `resume_challenge` to
  the exact `request_id`, including letter case. For example, use `req_123`
  in both places.
- **`Return URL` row in `terms`.** The link's `terms` must show the destination
  in a row labeled `Return URL`, so the user sees it and their signature
  covers it.

## :material-information: Clarified

- If a `return_url` rule fails, YanezYID ignores it and shows no error. The
  approval still goes through, but the browser does not open.
- Leave out `return_url` when the user scans a QR code from a computer.
