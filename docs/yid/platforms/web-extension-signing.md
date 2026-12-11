# Integrate YanezYID web signing

This guide covers requesting a signed approval in Chrome and verifying it on your server. The example routes belong to your website. Use your own approved HTTPS origin in place of `https://partner.example`.

Before you start, confirm that Yanez has enabled web signing for your partner record and exact origin. Use an active Ed25519 key registered to that partner. Use the registry API, broker SDK, issuer, receipt keys, and Chrome extension assigned to the same environment. For PTest, the registry is `https://ptest.yanez.ai` and the broker is `https://web-yid-ptest.yanezcompliance.com`. The extension must support embedded signing and pin that broker's issuer public key. Embedded signing requires YanezYID product version 1.6.1 or later. Chrome's package version may differ from the product version returned by `identity()`.

A browser YID can sign in-page when `YanezYID.identity()` reports `linked: true` for your exact origin in the same Chrome profile. For first-time setup, use iframe mode in the [web registration guide](web-extension-registration.md). If it reports `linked: false`, complete iframe registration from the signing origin.

## 1. Add a signing-session endpoint

Create `POST /api/yanez/web-sign` on your website. The browser calls your endpoint. Your server creates the signed request, obtains a grant from the registry, and exchanges it at the broker. The extension uses the same broker for preflight and capture.

1. Check the user's session or pending sign-in and enforce your origin and CSRF policy. Resolve the action, expected YID, and linked subject. Treat browser-supplied `yid` and `sub` as hints. Create a UUIDv4 request ID, a fresh nonce, and an expiry within five minutes.
2. Build and save a signed `yanezbio://sign?…` request. Encode each query value with JavaScript `encodeURIComponent` or Python `urllib.parse.quote(value, safe='')`. Spaces must be `%20`, not `+`, and the `:` and `/` in `callback` must be `%3A` and `%2F`, in uppercase. Do not use form encoders such as `URLSearchParams` or Python `urlencode`, or Python `quote` without `safe=''`. Yanez refuses those requests.

   | Query field | Value |
   | --- | --- |
   | `message` | Base64url of the UTF-8 challenge JSON below, without padding |
   | `callback` | HTTPS verification URL under your approved origin |
   | `method`, `event` | `post`, `routine` |
   | `request_id`, `description` | The values in the challenge |
   | `app_id`, `kid` | Your partner ID and registered Ed25519 key ID |

   ```json
   {
     "schema": "yanez.web-approval.v1",
     "origin": "https://partner.example",
     "action": "account.approve",
     "request_id": "<UUIDv4>",
     "sub": "<linked partner subject>",
     "expected_yid": "<32 lowercase hexadecimal characters>",
     "nonce": "<32 random bytes in unpadded base64url>",
     "expires_at": 1796861100,
     "message": "Approve this account action",
     "description": "Approve this account action"
   }
   ```

   Set `expires_at` to the actual Unix expiry in seconds. Keep `sub` to 8–64 letters, digits, dots, underscores, or hyphens. Use 1–64 lowercase letters, digits, dots, or underscores for `action`, starting with a lowercase letter. Limit the challenge `message` to 1–2,048 UTF-8 bytes and the matching `description` to 1–256 characters. Use your Ed25519 key to sign the exact UTF-8 request string before the `&app_sig=` marker. Append the marker and the unpadded base64url signature as the final query field.
3. Send `POST /api/partners/web/sign-grants` to your registry. Use the [signed HTTP request format](#sign-a-registry-request) with this path and the hash of this body. The grant API returns HTTP 201 with `grant` and `expires_at`.

   ```json
   {"origin":"https://partner.example","sign_request_sha256":"<unpadded base64url SHA-256 of the completed sign_request>"}
   ```

4. Send the grant to `POST /api/partner-sign-session` on the broker, with no `Origin` header. Use the same `sub`, exact `sign_request`, and expiry as the signed challenge. Set `require_liveness` according to your policy. This endpoint issues routine requests at the medium signing tier.

   ```json
   {
     "grant": "<registry grant>",
     "sub": "<linked partner subject>",
     "sign_request": "<exact completed signed request>",
     "require_liveness": true,
     "expires_at": 1796861100
   }
   ```

   The issuer returns HTTP 200 with `token` and `standin_url`. Return those fields, `request_id`, and `sign_request` to the browser with `Cache-Control: no-store`. The returned `standin_url` is the assigned broker origin. Pass it through unchanged. Keep the grant and signing key on your backend and keep the bearer token out of logs. If the exchange fails, start again with a fresh request and grant.

## 2. Open the signing prompt

Load the SDK from your assigned broker on the top-level page that opens signing. If you use a Content Security Policy, allow the broker under `script-src` and `frame-src`, and allow same-origin API calls under `connect-src`. If you set a `Permissions-Policy` header, delegate camera access to the broker. The registration script tag can also load the SDK for signing on that page. Pass `{ mode: 'iframe' }` to `sign()` to open approval in-page. The user accepts the biometric processing terms if prompted, reviews the request, selects **Approve and capture**, and completes the face check.

```js
async function approveWithYanezYID(csrfToken) {
  const sdk = window.YanezYID;
  if (!sdk?.supportsIframeSigning) throw new Error('Embedded signing is unavailable');

  const { linked, yid, partner_sub: sub } = await sdk.identity();
  if (!linked || !yid || !sub) throw new Error('Set up YanezYID for this site');

  const headers = { 'Content-Type': 'application/json', 'X-CSRF-Token': csrfToken };
  const start = await fetch('/api/yanez/web-sign', {
    method: 'POST',
    headers,
    body: JSON.stringify({ yid, sub }),
  });
  if (!start.ok) throw new Error('Could not start YanezYID approval');
  const { request_id, token, standin_url, sign_request } = await start.json();

  const outcome = await sdk.sign({ token, standin_url, sign_request }, { mode: 'iframe' });
  if (outcome.result !== 'signed') return outcome;

  const finish = await fetch('/api/yanez/web-sign/verify', {
    method: 'POST',
    headers,
    body: JSON.stringify({ request_id, outcome }),
  });
  if (!finish.ok) throw new Error('YanezYID approval could not be verified');
  return { result: 'verified' };
}
```

If the user declines, closes the prompt, or the SDK returns an error, leave the action incomplete. If the request expires or you cannot confirm the outcome, start a fresh request for a new attempt. Verify the outcome on your server before confirming the action.

## 3. Verify and accept the approval

Create `POST /api/yanez/web-sign/verify` on the same website. Complete the partner action only after your server verifies and accepts the approval.

1. Apply your origin and CSRF policy and look up `request_id` under the same session or pending sign-in that started the request. Check that it is pending and unexpired. Require `outcome.result` to be `signed`.
2. Get receipt keys from `GET /v4/receipt-keys` on your configured Web YID broker. Ask [Yanez support](../../support.md#get-in-touch) for the Web YID reference verifier during onboarding. Use it to check `outcome.response` against the exact request and policy you saved. For example, after loading `pending` from your server's request store and `receiptKeys` from the broker:

   ```js
   import { verifyWebSignature } from './reference_rp/src/verify.js';

   const { accepted } = verifyWebSignature({
     response: outcome.response,
     issued: {
       signRequest: pending.signRequest,
       origin: pending.origin,
       tier: 'medium',
       strictFloor: pending.strictFloor,
       requireLiveness: pending.requireLiveness,
     },
     receiptKeys,
   });
   if (!accepted || outcome.response.yid !== pending.expectedYid) {
     throw new Error('YanezYID approval could not be verified');
   }
   ```
3. Select `group_public_key` from the verified response's `keys` entry whose `threshold_tier` matches `matched_tier`. Send the verified YID and that key as `yid` and `public_key` in a `POST /api/partners/records/validate` request to the registry. Use the same [signed HTTP request format](#sign-a-registry-request). Require both `yid_valid` and `public_key_valid`, then check the user's permission to perform the action.
4. Accept the request atomically and only once, then issue the session or complete the action. Test a disposable approval on your approved origin, submit the same result again to confirm replay is refused, and confirm that canceling leaves the action incomplete.

## Sign a registry request

Use the following headers for the grant and record-validation calls. Compute the body digest as the unpadded base64url SHA-256 of the exact UTF-8 bytes you send. Generate a fresh nonce and UTC timestamp for each call.

```http
Content-Type: application/json
X-Yanez-Partner-Id: <partner ID>
X-Yanez-Key-Id: <registered key ID>
X-Yanez-Signature-Alg: EdDSA
X-Yanez-Timestamp: <current UTC timestamp in ISO 8601>
X-Yanez-Nonce: <fresh random base64url nonce>
X-Yanez-Content-Sha256: <body digest>
X-Yanez-Signature: <Ed25519 signature in unpadded base64url>
```

Sign these UTF-8 lines with your registered Ed25519 key. Join them with LF and omit the trailing newline. Copy the timestamp, nonce, and body digest from the headers exactly. Use the path of the registry endpoint you are calling.

```text
YANEZ-SIG-V1
POST
<registry path>
<partner ID>
<registered key ID>
EdDSA
<timestamp>
<nonce>
<body digest>
```
