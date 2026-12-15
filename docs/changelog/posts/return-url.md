---
date: 2026-12-15
categories:
  - iOS
  - Android
---

# Return to the browser after approval

Signing links can now carry `return_url`. When a user opens your link in
their phone's browser and approves, YanezYID reopens your page there.

<!-- more -->

## :material-rocket-launch: New

- **`return_url` parameter**: a web page YanezYID opens in the phone's browser
  after the user approves and your callback accepts the signed decision. A
  decline doesn't open it. Supported from YanezYID 1.6.0 on iOS and Android.
- **Shown to the user and signed**: the link's `terms` must include a
  `Return URL` row with the destination, so the user sees where they will
  land and their signature covers it.
- **Fails quietly**: if any rule isn't met, YanezYID ignores `return_url` and
  the approval goes through as normal, without reopening the browser.

See [Returning to the Browser](../../yid/deep-link-signing.md#returning-to-the-browser)
for the rules and an example.
