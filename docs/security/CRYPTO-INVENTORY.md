# Cryptography inventory, PQ notes and open findings

**As of 2026-12-05.** Written after the 2026-12-02 NSA/CISA/ONCD notice
(disclosed weaknesses in "some cryptography currently in use"; move to PQC)
and the 2026-12-05 Anthropic/OpenAI statement (the NIST PQ standards ML-KEM and
ML-DSA are not affected). The affected primitives were not named publicly.

**Short version:** this service uses **no public-key cryptography of its own**.
Everything it does is symmetric or hash-based (HMAC-SHA256, PBKDF2-SHA256,
SHA-256, `secrets`), and none of that is what the disclosures are about. Its
quantum exposure is transport (TLS) and its vendors (Stripe, Cloudflare). Its
real risk is the post-AI one: a public repo whose logic can be read and
attacked quickly. The open findings below matter more than any algorithm.

## Inventory

| What | Algorithm | Key / secret | Where | PQ |
|---|---|---|---|---|
| Session tokens (dashboard + API) | JWT **HS256**, algorithm pinned on decode, `sub`/`exp`/`iat` required, 72 h | `JWT_SECRET` env. **An unset value or the public default `changeme` is now replaced by a random per-process key** | `server.py` `_load_jwt_secret`, `_create_token`, `_decode_token` | OK (symmetric). Use ≥ 32 random bytes |
| Password storage | **PBKDF2-HMAC-SHA256, 600,000 iterations**, 128-bit salt, constant-time compare. Legacy `salt:hash` rows (100,000 iterations) still verify and are re-hashed on the next good login | n/a | `db.py` `_hash_password`, `_verify_password`, `authenticate` | OK |
| API keys | `sk_<service>_` + 256-bit `secrets.token_urlsafe(32)`. Stored as unsalted SHA-256 (fine for 256-bit random input); first 20 chars kept as a display prefix | n/a | `db.py` `create_api_key`, `_hash_key` | OK |
| User / key / subscription ids | `secrets.token_urlsafe` | n/a | `db.py` | OK |
| Stripe webhook | Stripe-Signature = HMAC-SHA256 with a timestamp, verified by `stripe.Webhook.construct_event` | `STRIPE_WEBHOOK_SECRET` | `server.py` `stripe_webhook` | OK, **when set**. See F1 |
| Stripe API | HTTPS bearer | `STRIPE_SECRET_KEY` | `stripe_billing.py` | HNDL via TLS. Stripe's side |
| Downstream service → `/validate` | Plain HTTP(S) POST of the raw API key | n/a | `auth_client.py` | **HNDL** if `AUTH_SERVICE_URL` crosses a network in cleartext. Default is `http://localhost:8499` |
| Transport | Cloudflare in front of `auth.rjctdlabs.xyz` (the code trusts `CF-Connecting-IP`). Uvicorn serves plain HTTP on `0.0.0.0:8499` | Cloudflare-managed | `server.py` `__main__`, `Dockerfile` | **HNDL.** Cloudflare offers hybrid `X25519MLKEM768` to browsers by default. Make sure the Cloudflare → origin leg is TLS (Full (strict) or a Tunnel), not plain HTTP |

## Open findings (need Ben's decision or an env/infra change)

| # | Severity | Finding | Fix | Why not in this PR |
|---|---|---|---|---|
| F1 | **Critical if `STRIPE_WEBHOOK_SECRET` is unset in prod and the image was built with an old stripe SDK** | `/stripe/webhook` falls back to accepting an **unsigned** event when `STRIPE_WEBHOOK_SECRET` is empty. Anyone can POST `checkout.session.completed` with their own `metadata.user_id` and get Pro for free. On stripe-python ≥ 8 the fallback calls the removed `stripe.util` and 400s, so a *fresh* build already rejects unsigned events by accident | Delete the `else` branch and return 503 when the secret is unset. Confirm the secret is set in prod | Billing / money path. Left for Ben |
| F2 | High | `auth_client.py` **fails open**: any exception (auth down, timeout > 5 s, a non-JSON 502 from Cloudflare) returns `valid: True, tier: free, user_id: anonymous`, even for a made-up key. Knocking over or slowing `/validate` unlocks every downstream service | This PR adds `AUTH_FAIL_CLOSED=1`, which answers 503 instead. **Set it** in every service that vendors `auth_client.py`, and copy the updated file into each service (it is copied, not imported) | The default stays as-is so behaviour does not change without a deliberate switch |
| F3 | High | `CF-Connecting-IP` is trusted from any client. If port 8499 is reachable without going through Cloudflare, signup and login rate limits are bypassable by setting the header | Firewall the origin to Cloudflare IP ranges or use a Cloudflare Tunnel, or only honour the header when `request.client.host` is a Cloudflare range | Infra |
| F4 | Medium | The session JWT is returned in JSON and kept in `localStorage`, beside `<script src="https://cdn.tailwindcss.com">` (no SRI). A CDN compromise or any XSS can read it. There is no revocation: logout only clears the cookie, and a stolen token lives 72 h | Use the HttpOnly cookie only, ship Tailwind as a built CSS file, shorten the TTL, and add a `token_version` column for revocation | Product change |
| F5 | Medium | `requirements.txt` uses `>=` only and the Dockerfile `pip install`s at build time, so each build pulls the newest of everything (supply-chain drift) | Pin with hashes (`pip-compile --generate-hashes`) and let Dependabot bump. This PR adds a CI `pip-audit` and Dependabot | Changes the build |
| F6 | Medium | The container runs as root; `/data/auth.db` holds all password hashes and API-key hashes | Add a non-root `USER`, and `chown` the volume | Volume permissions on the host |
| F7 | Low | No email verification (`verified` is never set). The signup limit (3/IP/hour) is the only brake on bulk free-tier keys | Verify email before issuing keys | Product |
| F8 | Low | CORS `*` with `allow_methods=*`. Harmless while auth is a bearer header (no credentials mode), but it lets any site drive `/validate` | Restrict origins to the dashboard host | Behaviour |

## Changes made in the 2026-12 hardening PR

- JWT: unset or `changeme` `JWT_SECRET` → random per-process key (the
  forgeable public default is gone). `require: [sub, exp, iat]` on decode. HS256
  stays pinned.
- Passwords: PBKDF2 100k → 600k with a versioned format, transparent re-hash on
  login, `hmac.compare_digest`, a dummy verify for unknown emails (no timing
  oracle). Hashing runs in a threadpool, so a login no longer blocks the event
  loop.
- Response headers: `nosniff`, `X-Frame-Options: DENY`,
  `CSP frame-ancestors 'none'`, `Referrer-Policy: no-referrer`,
  `Permissions-Policy`, and `Cache-Control: no-store` on `/auth/*` and `/keys`.
- Dashboard: user-supplied key labels are HTML-escaped (was raw `innerHTML`).
- The in-memory rate-limit dict is bounded (keys come from a client header).
- `auth_client.py`: opt-in `AUTH_FAIL_CLOSED=1`.
- CI: `pip-audit` on push, PR and weekly; Dependabot for pip and actions.

## PQ migration path

Nothing to migrate in-code: HS256, PBKDF2 and SHA-256 are fine. Use 256-bit
secrets. Two external items:

1. Confirm Cloudflare → origin is TLS, so the HNDL-exposed leg gets PQ key
   agreement when Cloudflare offers it to origins.
2. If this service ever adopts asymmetric tokens (RS256 / ES256 / EdDSA, for
   example to let services verify without calling `/validate`), go straight to
   ML-DSA, or stay on HMAC with per-service keys. Do not introduce new ECDSA or
   RSA.
