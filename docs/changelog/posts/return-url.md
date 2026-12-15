---
date: 2026-12-15
categories:
  - iOS
  - Android
  - Docs
---

# Return URL

YanezYID 1.6.0 and later can open your page in the phone's browser after the
user approves. This was not documented until now.

<!-- more -->

## :material-rocket-launch: New

- **`return_url` parameter.** When the user opens your link in the browser on
  the same phone, YanezYID opens `return_url` there after the user approves
  and your callback accepts the signed decision. A decline does not open it.
  See [Return URL](../../yid/deep-link-signing.md#return-url).
- **`Return URL` row in `terms`.** The link's `terms` must show the destination
  in a row labeled `Return URL`, so the user sees it and their signature
  covers it.

## :material-information: Clarified

- If a `return_url` rule fails, YanezYID ignores it and shows no error. The
  approval still goes through, but the browser does not open.
- Leave out `return_url` when the user scans a QR code from a computer.
