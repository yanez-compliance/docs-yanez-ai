# Install YanezYID web registration

Use the YanezYID Chrome extension to register a YID from your website. The broker is the assigned Web YID origin that hosts the SDK and handles browser capture. The steps below use **PTest**. Use the same environment for your partner record and key, registry API, broker, and Chrome extension.

| PTest component             | Value                                                                                           |
| --------------------------- | ----------------------------------------------------------------------------------------------- |
| Launch API                  | `https://ptest.yanez.ai/api/partners/web/launches`                                              |
| Broker origin               | `https://web-yid-ptest.yanezcompliance.com`                                                     |
| SDK                         | `https://web-yid-ptest.yanezcompliance.com/sdk/v1/yanez-yid.js`                                 |
| Chrome extension            | [YanezYID (Partner)](https://chromewebstore.google.com/detail/cpicijjdagibbcoghbncfbogblpfdlhf) |
| Reference registration site | [PTest reference site (Sigtest)](https://qrcode-ptest.yanezcompliance.com/)                     |

If Yanez assigned a different environment, use the registry API, broker, and extension listing provided for that environment. Use Chrome 116 or newer and the current extension from your assigned listing. Chrome may show a package version that differs from the YanezYID product version shown by the SDK.

For [in-page signing](web-extension-signing.md), follow the iframe registration example below on the exact origin where signing will start.

## 1. Send these details to Yanez

- Your partner ID and a technical contact.
- The exact HTTPS origin for each environment you will use. An origin is the scheme, hostname, and optional port, with no path or trailing slash. For example, `https://app.partner.com`.

Wait for Yanez to confirm that web registration is enabled and the origins are approved. Your backend needs an active Ed25519 signing key registered to the same partner record.

## 2. Add a backend endpoint

Create `POST /api/yanez/web-launch` on the same origin as your website. The SDK sends JSON containing `origin` and a random `state`, plus the header `X-Yanez-Web-Launch: 1`. Your server calls the registry to create the launch. The extension uses the assigned broker for the claim, session, and capture requests.

1. Check the user's session, enforce your CSRF policy, and require `origin` to match the exact approved origin for this page. The SDK's `state` uses 32–128 characters from `A–Z`, `a–z`, `0–9`, `_`, and `-`. Forward it unchanged.
2. From your server, send the request to the PTest launch API, signed with your existing partner key.

   ```http
   POST /api/partners/web/launches HTTP/1.1
   Host: ptest.yanez.ai
   Content-Type: application/json
   X-Yanez-Partner-Id: <partner ID>
   X-Yanez-Key-Id: <registered key ID>
   X-Yanez-Signature-Alg: EdDSA
   X-Yanez-Timestamp: <current UTC timestamp in ISO 8601>
   X-Yanez-Nonce: <fresh random base64url nonce>
   X-Yanez-Content-Sha256: <body SHA-256 in unpadded base64url>
   X-Yanez-Signature: <Ed25519 signature in unpadded base64url>

   {"origin":"https://app.partner.com","state":"<state from the browser>"}
   ```

   Hash the exact UTF-8 body bytes you send. Sign the following UTF-8 lines joined by LF, with no trailing newline. Use the exact timestamp, nonce, and body digest from the headers.

   ```text
   YANEZ-SIG-V1
   POST
   /api/partners/web/launches
   <partner ID>
   <registered key ID>
   EdDSA
   <timestamp>
   <nonce>
   <body digest>
   ```

3. Return the successful JSON response unchanged with `Content-Type: application/json` and `Cache-Control: no-store`. Yanez returns HTTP 201 with `launch_url` and `expires_at` (Unix seconds). The browser needs both fields. The URL carries a single-use ticket valid for about two minutes. Keep it out of logs. Keep the signing key on your server.

## 3. Add the script tag

Add this to the top-level page that offers registration.

```html
<script
  defer
  src="https://web-yid-ptest.yanezcompliance.com/sdk/v1/yanez-yid.js"
  data-launch-endpoint="/api/yanez/web-launch"
  data-mode="iframe"
></script>
```

- The example opens registration inside your page and links the YID to your exact origin after successful capture. Use this mode if the same site will offer in-page signing. Omit `data-mode` to use a separate window and allow popups for that mode. A window registration alone leaves that origin unlinked.
- If your endpoint expects a CSRF token, add `data-csrf-token="<token>"`. The SDK sends it in `X-CSRF-Token`.
- If your site uses a Content Security Policy, allow the PTest broker in `script-src` for the SDK and `frame-src` for in-page registration and the identity relay. Allow your same-origin launch endpoint in `connect-src`.
- For in-page capture, if your site sets a `Permissions-Policy` header, allow camera access for the broker. For example, `Permissions-Policy: camera=(self "https://web-yid-ptest.yanezcompliance.com")`. Keep the rest of your existing policy intact.

The SDK adds a registration button by default. Use `data-target` to place it in an existing element, or `data-button` and `data-status` together to wire up your own button and status element. With custom controls, listen for `yanez-yid:registered` on the bound button to refresh identity after registration. If you call `YanezYID.register()` yourself, its initial success means the registration UI opened. Wait for completion before checking identity.

## 4. Check whether the user linked a YID (optional)

Call this after the SDK has loaded. In-page registration links the saved YID to the origin that started the registration.

```js
const { linked, yid, partner_sub } = await window.YanezYID.identity();
if (linked) {
  // Update this page with the linked YID and partner subject.
}
```

`partner_sub` is an opaque browser subject. The extension may reuse it across linked sites on the same installation. An unlinked origin receives `linked: false`, with `yid` and `partner_sub` set to `null`. Use the result for browser UI or as a hint to your server. To sign in or accept an approval, verify a signed result on your server. See the [web signing guide](web-extension-signing.md).

## 5. Install YanezYID (Partner) and verify

1. Install [YanezYID (Partner)](https://chromewebstore.google.com/detail/cpicijjdagibbcoghbncfbogblpfdlhf) in the Chrome profile you will use for PTest. Enable site access for `https://web-yid-ptest.yanezcompliance.com` and reload the registration page.
2. Open your approved site and start registration. Review the biometric processing terms, allow the camera when Chrome prompts, then complete the challenge and capture. For iframe mode, confirm your site sees `linked: true` afterward in that same Chrome profile. For a reference, open the [PTest Sigtest home page](https://qrcode-ptest.yanezcompliance.com/) and select **Register YID**. Its [separate registration page](https://qrcode-ptest.yanezcompliance.com/web-registration) uses a popup.
3. If the extension is disconnected, check that it is enabled for the broker and that the listing matches the SDK environment. If the iframe stays at a fixed height, check that the extension and hosted broker support registration resizing, then reload the extension and refresh your page. If the registry launch API returns 401, check the signature, clock, and registered key ID. If it returns 403, have Yanez check the partner's enabled status and exact approved origin. If the launch succeeds but capture never opens, start a fresh attempt and share the time and environment with Yanez so they can check the claim and session steps.
