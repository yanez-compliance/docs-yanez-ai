# Deep Link Signing

YanezYID opens partner-initiated flows via a signed deep link. Partners
generate the deep link on the partner backend and deliver it to the user as a
QR code or tappable link.

Deliver the deep link as an **HTTPS App Link** (an iOS Universal Link / Android
App Link). The `yanezbio://` custom scheme is
[deprecated](#custom-scheme-deprecated): it still works, but migrate to the
HTTPS form.

## URL Format

```
{DEEP_LINK_BASE}?message=<b64url>&callback=<url>&method=post&request_id=<uuid>&event=<event>&description=<text>&app_id=<partner_id>[&kid=<kid>]&app_sig=<b64url>
```

| Environment | `DEEP_LINK_BASE` |
| --- | --- |
| Production | `https://yid.yanez.ai/open` |
| Partner test (ptest) | `https://ptest.yanez.ai/open` |

There is one exact path, `/open`, with nothing beneath it (`/open/foo` is a
`404`). Everything the link needs to carry rides in the query string.

`app_sig` is computed over the link exactly as delivered —
`{DEEP_LINK_BASE}?<query>` for the HTTPS form — see [Signing](#signing).

| Parameter | Required | Notes |
| --- | --- | --- |
| `message` | yes | Base64url-encoded payload the app signs verbatim (see [Message Payload](#message-payload)). |
| `callback` | yes | URL YanezYID delivers the result to — an HTTPS endpoint on your backend for `method=post`, or any URL the phone can open for `method=redirect`. Percent-encode it. There is no callback-domain allowlist. See [Delivery Modes](callback.md#delivery-modes). |
| `method` | yes | `post` or `redirect` — selects callback delivery (case-insensitive). Must be present and non-empty or the link is rejected; an unrecognized value falls back to `redirect`. See [Delivery Modes](callback.md#delivery-modes). |
| `request_id` | yes | Unique per-request identifier (a UUID works, but the app treats it as an opaque string). Use a fresh value per request. With `return_url`, see [Return URL](#return-url) for the required format. |
| `event` | yes | See [Supported Events](#supported-events). |
| `description` | yes | Short human-readable label shown in YanezYID. Not shown when the link has terms. |
| `terms` | no | What the user is approving, shown as a title, a summary, and labeled rows. Requires `method=post`. See [Approval Terms](#approval-terms). |
| `return_url` | no | Your page, opened in the phone's browser after the user approves. Requires `terms` and `method=post`. See [Return URL](#return-url). |
| `app_id` | yes | Your `partner_id` (e.g. `ptr_416582cd9ea9bb6c3750de1c`). |
| `kid` | no | Signing key id. Include if you manage multiple keys. |
| `app_sig` | yes | Ed25519 signature. **Must be the last parameter.** |

## How the Link Resolves

iOS (Universal Links) and Android (App Links) hand the link to YanezYID when
it's installed and has claimed the domain; otherwise the link opens normally
in the browser and `{DEEP_LINK_BASE}` 302-redirects the user to the App Store
or Google Play automatically, based on their device. This is what makes the
HTTPS form safe to render as a **QR code**: it never dead-ends.

## Supported Events

| Event | `event` value |
| --- | --- |
| Enroll a user | `enroll` |
| Transaction signing | `transaction.signed` |

`event` is a required, non-empty string; YanezYID treats it as opaque and
does not validate or reject the value. Use the values above — `transaction.signed`
is the canonical type the Yanez backend records for a signing. (Some test
tooling emits `transaction_sign`; because the value is opaque to the app, either
is accepted, but prefer `transaction.signed` for consistency with the backend.)

## Message Payload

The `message` parameter is the payload YanezYID signs. The only hard
requirement is that it is **valid base64url** — the decoded bytes are otherwise
unconstrained. The recommended shape for those bytes is a JSON object:

```json
{
  "v": 1,
  "rp": "<your RP domain>",
  "request_id": "<same uuid as request_id param>",
  "user_id": "<your internal user id>",
  "action": "<event>",
  "ref": "<event>:<user_id>",
  "required_tier": null,
  "nonce": "<random string>",
  "iat": 1782395776,
  "exp": 1783000576
}
```

JSON is a recommendation, not a requirement. YanezYID does **not** parse or
validate these fields: it treats the decoded `message` as opaque bytes, signs
them verbatim (BLS), and echoes the same base64url string back in the callback.
Your backend then verifies the callback byte-for-byte against the challenge it
stored (see [Verification Steps](callback.md#verification-steps)), and
correlation happens through `request_id` — so any decoded bytes work, even a
random nonce.

The JSON shape is recommended because it makes the signed bytes
self-describing: the BLS signature then attests to *what* was approved (`rp`,
`user_id`, `action`, `exp`), which helps with auditing and gives your callback
handler an independent expiry and user-binding check on top of the challenge
store. Whatever shape you choose, keep the exact bytes stable, since the
signature is computed over them.

## Approval Terms

Add `terms` when you need the user to approve specific details, such as a
transfer amount and addresses. YanezYID then shows exactly these details, the
user approves or declines with a face scan, and the user's signature covers
the details, the decision, and the request. See
[Signed Decisions](callback.md#signed-decisions) for what your callback
receives.

`terms` is a JSON object encoded as unpadded base64url (base64 with `-` and
`_`, and no `=` at the end):

```json
{
  "title": "Approve transfer",
  "summary": "Send 125.50 USDC from your Main wallet",
  "details": [
    {"label": "Amount", "value": "125.50 USDC", "emphasized": true},
    {"label": "From", "value": "0xAb12…"},
    {"label": "To", "value": "0xCd34…"},
    {"label": "Network", "value": "Base"}
  ]
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `title` | yes | Non-blank string. The screen's headline. |
| `summary` | yes | Non-blank string. One sentence that states the whole request. |
| `details` | yes | Array of rows, shown in order. Can be empty. |
| `details[].label` | yes | Non-blank string. |
| `details[].value` | yes | Non-blank string. Write amounts as text, such as `"125.50 USDC"`. |
| `details[].emphasized` | no | `true` shows the row more prominently. Defaults to `false`. |

Rules:

- No other keys are allowed, at any level. The user signs every key and value
  of `terms`, so YanezYID refuses fields it can't show. The signed envelope
  holds the decoded `terms`, not your parameter's original JSON bytes, so
  compare keys and values when you verify.
- Duplicate keys are invalid, and a link can have only one `terms`.
- A link with `terms` must use `method=post`.
- `terms` shares the link's 4,096-character limit.

If a rule fails, YanezYID shows an error and sends nothing, and
`POST /api/partners/signing-requests` returns `400`.

**Note:** Older versions of YanezYID ignore `terms`, show `description`, and
sign only `message`. Set `description` to something like "Update YanezYID to
approve this transfer", and treat a callback without a signed decision as not
approved.

## Return URL

Add `return_url` when the user opens your link in the browser on the same
phone. After the user approves with a face scan and your callback accepts the
[signed decision](callback.md#signed-decisions), YanezYID opens `return_url`
in the phone's browser, so the user lands back on your page. A decline does
not open it.

`return_url` is an HTTPS URL on your callback's host, percent-encoded in the
link. It carries one extra query parameter, `resume_challenge`, set to the
link's `request_id`:

```
https://app.example.com/vault?tab=keys&resume_challenge=admin-3f9c0a1b2d4e5f60718293a4b5c6d7e8
```

The link's `terms` must show the user that destination, without
`resume_challenge`, in a row labeled `Return URL`:

```json
{
  "title": "Unlock vault",
  "summary": "Unlock your Main vault in this browser",
  "details": [
    {"label": "Vault", "value": "Main"},
    {"label": "Return URL", "value": "https://app.example.com/vault?tab=keys"}
  ]
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `return_url` | yes | HTTPS URL on the same host as `callback`. Percent-encode it in the link. |
| `resume_challenge` | yes | Query parameter inside `return_url`, equal to `request_id`. Your page reads it to find the request. |
| `request_id` | yes | `admin-` followed by 32 lowercase hex characters, such as `admin-3f9c0a1b2d4e5f60718293a4b5c6d7e8`. |
| `Return URL` row | yes | One row in `terms.details`. Its value is `return_url` with only `resume_challenge` removed, character for character. |

Rules:

- A link with `return_url` must have `terms` and use `method=post`.
- A link can have only one `return_url`, and `terms` only one `Return URL`
  row.
- `return_url` starts with `https://` and has at most 2,048 characters of
  printable ASCII. It has no `\`, `#` fragment, user name, password, or port, and
  no `%` escapes in the path. The query may use `%` escapes.
- Its host is a domain name in lowercase letters, digits, and hyphens, such
  as `app.example.com`, not an IP address or `localhost`.
- `callback` uses HTTPS with no user name or port, and has exactly the same
  host as `return_url`.
- Write `return_url` the way a browser would, so it doesn't change when
  parsed.
- `return_url` is a parameter like any other: `app_sig` covers it, and it
  shares the link's 4,096-character limit.

If a rule fails, YanezYID ignores `return_url` and shows no error. The user
still approves, and your callback still receives the signed decision, but the
browser does not open.

When your page opens, look up the request from `resume_challenge` and show
the result your backend verified. The page opening is not an approval; only
the signed decision your callback verified is. If the browser does not open,
the approval still stands, and the user switches back to the browser on their
own.

Leave out `return_url` when the user scans a QR code from a computer. Your
page on the computer gets the result as usual (see
[Client Result Delivery](callback.md#client-result-delivery)), and YanezYID
shows its Done screen on the phone.

**Note:** YanezYID supports `return_url` from version 1.6.0 on iOS and
Android. Older versions ignore it, so keep your page able to show the result
when the user switches back on their own.

## Signing

The app verifies `app_sig` against your registered public key. The signature is
**computed over the link exactly as you deliver it** — every byte of the URL
before `&app_sig=`, base included. For the HTTPS App Link that is
`{DEEP_LINK_BASE}?<query>`; for the deprecated custom scheme it is
`yanezbio://sign?<query>`.

To sign:

1. Build the canonical string `{DEEP_LINK_BASE}?<query>` with every parameter
   **except** `app_sig`, in the order shown above.
2. Take the exact UTF-8 bytes of that string — do not re-order, percent-decode,
   or normalize.
3. Sign with your Ed25519 private key.
4. Base64url-encode the 64-byte signature.
5. Append `&app_sig=<signature>` as the final parameter and deliver that exact
   string.

!!! note "The custom scheme still works"

    The deprecated `yanezbio://` scheme is still supported: build and sign the
    canonical string `yanezbio://sign?<query>` the same way, and the link opens
    YanezYID when the app is installed on the device. When the app is **not**
    installed, the custom scheme does not take the user to the App Store or
    Google Play automatically — nothing happens.

!!! danger "Sign the link you deliver"

    The signed bytes and the delivered link must match byte for byte, base
    included. A signature computed over one base and delivered on another — for
    example signing `yanezbio://sign?...` and delivering the query on
    `https://yid.yanez.ai/open?...` — is rejected by the app with *"Untrusted
    signing request"*.

```python
import base64
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

def b64url(raw: bytes) -> str:
    return base64.urlsafe_b64encode(raw).rstrip(b"=").decode()

def sign_deep_link(unsigned_link: str, private_key_hex: str) -> str:
    """`unsigned_link` is the link exactly as delivered, with every parameter except app_sig."""
    private_key = Ed25519PrivateKey.from_private_bytes(bytes.fromhex(private_key_hex))
    sig = b64url(private_key.sign(unsigned_link.encode()))
    return f"{unsigned_link}&app_sig={sig}"
```

## Example (Enroll)

```python
import base64, json, secrets, time, urllib.parse, uuid

PARTNER_ID = "ptr_..."        # your partner_id
PRIVATE_KEY_HEX = "..."       # 32-byte Ed25519 private key, hex
DEEP_LINK_BASE = "https://yid.yanez.ai/open"  # https://ptest.yanez.ai/open in partner test

request_id = str(uuid.uuid4())
now = int(time.time())
message = json.dumps({
    "v": 1,
    "rp": "your.rp.domain",
    "request_id": request_id,
    "user_id": "your-internal-user-id",
    "action": "enroll",
    "ref": "enroll:your-internal-user-id",
    "required_tier": None,
    "nonce": secrets.token_urlsafe(32),
    "iat": now,
    "exp": now + 604800,
}, separators=(",", ":"))

encoded_message = base64.urlsafe_b64encode(message.encode()).rstrip(b"=").decode()
callback = "https://your-backend.example.com/api/yanez/callback"

query = (
    f"message={encoded_message}"
    f"&callback={urllib.parse.quote(callback, safe='')}"
    f"&method=post"
    f"&request_id={request_id}"
    f"&event=enroll"
    f"&description={urllib.parse.quote('Yanez Enrollment', safe='')}"
    f"&app_id={PARTNER_ID}"
)

# Sign the link exactly as it will be delivered.
deep_link = sign_deep_link(f"{DEEP_LINK_BASE}?{query}", PRIVATE_KEY_HEX)
# -> https://yid.yanez.ai/open?message=...&app_id=ptr_...&app_sig=...
```

## Custom Scheme (Deprecated)

!!! warning "Deprecated — migrate to the HTTPS App Link"

    The `yanezbio://` custom scheme is deprecated. It still works, but it fails
    silently when the app isn't installed — nothing happens, with no way to
    recover — so it must not be used for new integrations. Migrate existing
    integrations to the [HTTPS URL format](#url-format); the query string and
    signing are unchanged.

The deprecated form carries the same parameters on a different base:

```
yanezbio://sign?message=<b64url>&callback=<url>&method=post&request_id=<uuid>&event=<event>&description=<text>&app_id=<partner_id>[&kid=<kid>]&app_sig=<b64url>
```

Production builds on both platforms register `yanezbio://sign`. Test builds
differ by platform:

| Build | iOS | Android |
| --- | --- | --- |
| Production | `yanezbio://sign` | `yanezbio://sign` |
| Dev | `yanezbio-dev://sign` only | `yanezbio://sign` (also `yanezbio-dev://sign`) |
| Partner test | `yanezbio-partner://sign` only | `yanezbio://sign` (also `yanezbio-partner://sign`) |

An iOS test build does **not** respond to `yanezbio://sign` — use its suffixed
scheme and sign the link exactly as delivered, suffixed scheme included. On
Android use `yanezbio://sign` on every flavor.

Signing is identical to the HTTPS case: `app_sig` covers the delivered link —
here `yanezbio://sign?<query>` — with every parameter except `app_sig`,
appended last — see [Signing](#signing).

## Common Errors

| Message | Cause |
| --- | --- |
| "Untrusted signing request" | `app_sig` is missing, malformed, not the last parameter, or doesn't verify against the registered public key — including a signature computed over a different base than the one delivered (for example, signed `yanezbio://sign?...` but delivered on the HTTPS base). Also shown when `app_id` or another required parameter is absent. |
| "This signing request could not be verified" | The app could not fetch the partner's keys: `app_id` is not registered **in this app's environment** (a ptest `partner_id` on the production app, or vice versa), the partner has no active key, or the device is offline. |
