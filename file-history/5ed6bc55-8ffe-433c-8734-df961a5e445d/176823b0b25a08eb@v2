# Plan: Bring Pay-by-Link simulator into spec conformance

## Context

The user pasted a greenfield-style spec for a Pine Labs Pay-by-Link simulator on top of the existing Flask app. The simulator already implements ~85% of that spec — token endpoint, all six payment-link routes, sim-resolve, customer page, HMAC-signed webhook with retry, the `PineLabsConnector` with all six methods, a Pay-by-Link UI tab with the generator form and status badges, and 8 integration tests. The remaining gap is a mix of two real bugs, a handful of behavior divergences from the spec, a partly-broken customer-facing page, and ~20 missing tests.

User has chosen the **medium scope**: fix bugs and close behavior gaps; skip the cosmetic module-split refactor. User has also chosen to fix the webhook callback URL in `config.py` (currently truncated `pinelabs_fin.api.payment_li`).

The aim is one focused pass that leaves every spec section in §6 functionally correct, the customer-facing page actually rendering its data, and the test suite covering the previously-untested webhook signing/retry and edge-case paths — without churning files for purely organisational reasons.

## Scope

### A. Bug fixes (must-fix, user-visible)

**A1. Customer payment page renders raw template placeholders.** `server/app.py:1161-1163` uses an outer f-string with `{{` to escape braces, which causes `{txn.amount_paise / 100:,.2f}`, `{txn.description}`, and `{txn.expiry_date}` to render as literal text rather than the customer's amount/description/expiry. Fix by either: (a) computing those values into local variables before the f-string and interpolating once, or (b) switching this block to a normal string with `.format()` / `render_template_string` plus a context dict. (b) is cleaner because the same f-string also embeds JS curly braces `{{ ... }}` whose escaping is tangled with the data-substitution; a Jinja-rendered template avoids that whole class of bug.

**A2. `POST /api/pay/v1/payment-links` accepts malformed bodies silently.** `server/app.py:986-1024` only validates the `Request-ID` / `Request-Timestamp` headers; missing `merchant_payment_link_reference`, `amount.value`, or `customer.mobile_number` falls straight through to `simulator.create_pay_link()` and produces a record with `None` fields. Add explicit field validation at the top of the route returning `HTTP 400` with `{"error": "missing_field", "field": "<dotted.path>"}`. Reuse the validation style already present in `legacy_required_fields_missing` / `cloud_required_fields_missing` (`server/app.py:606-622`).

### B. Spec-divergent behavior

**B1. Auto-expiry on GET endpoints.** Both GET routes (`server/app.py:1027` and `:1049`) should check whether `expiry_date` has passed and the current `link_status` is not in `{PROCESSED, CANCELLED, EXPIRED}`; if so, flip to `EXPIRED` before returning. Add a small helper `_apply_auto_expiry(txn)` near the top of the payment-link routes block. `expiry_date` is stored as an ISO 8601 string — parse with `datetime.fromisoformat(expiry_date.replace("Z", "+00:00"))` and compare against `datetime.now(UTC)`.

**B2. Promote `sim-initiate` to its own route.** Today the customer page uses `outcome="PENDING_INITIATED"` as a magic value into `sim-resolve` (`server/app.py:1097-1105`) — confusing, undocumented, and overloads a route. Add a dedicated `POST /api/pay/v1/payment-links/<link_id>/sim-initiate` that sets `link_status="PAYMENT_INITIATED"`, `order_status="PENDING"`, and stores `payment_method`. Update the customer-page JS (`server/app.py:1222-1230`, body of `selectMethod()`) to call the new route. Remove the `PENDING_INITIATED` branch from `sim_resolve_pay_link` once the JS no longer calls it.

**B3. Resend should reject CANCELLED/EXPIRED.** `server/app.py:1076-1087` currently always returns 200. Add a guard returning `HTTP 400` if the link is `CANCELLED` or `EXPIRED`, with message `"Cannot resend notification for a CANCELLED or EXPIRED link"`. Apply auto-expiry first (B1) so an expired-but-not-yet-marked link still rejects.

**B4. Track `webhook_last_attempted_at`.** Add a `webhook_last_attempted_at: Optional[str] = None` field to `PayByLinkTransaction` in `server/models.py:36-59`. Update `simulator.fire_webhook` (`server/simulator.py:128-205`) to set it on every attempt (success or failure) using the same UTC-ISO format used elsewhere.

**B5. Reject CASH on the payment-link path.** Spec §8 requires CASH to be blocked. Today `validate_supported_payment_mode` (`server/app.py:623-631`) is only called from legacy/cloud routes. Apply it inside `sim_resolve_pay_link` and the new `sim-initiate` route when the body contains `payment_method == "CASH"`, returning the existing message verbatim. This is the only place `payment_method` enters the Pay-by-Link path.

**B6. Webhook callback URL fix.** `server/config.py:23` reads `"http://localhost:8000/api/method/pinelabs_fin.api.payment_li"` — truncated. Replace with `"http://localhost:8000/api/method/pinelabs_fin.api.payment_link.handle_webhook"` per spec §6.5.

**B7. `/api/integration-config` add one missing key.** `server/app.py:850-875` already returns most spec fields; add `"webhook_secret_configured": bool(config.WEBHOOK_SECRET)` to the response. No restructuring.

### C. Tests to add

Extend `frappe_integration/test_integration.py` (currently 8 tests) with the following. All tests assume the simulator is running at `BASE_URL`; reset between tests via the existing `reset_simulator()` helper.

**Token / auth tests:**
- `test_token_invalid_grant_type` — `grant_type="password"` → 400.
- `test_token_missing_client_secret` — omit secret → 400.
- `test_token_reused_within_expiry` — call `connector._get_token()` twice; second call should return the same string (no extra HTTP request — assert via `requests_mock` or by inspecting `connector._token`).

**Create-link validation tests:**
- `test_missing_merchant_ref_returns_400` — body without `merchant_payment_link_reference` → 400 with `field == "merchant_payment_link_reference"`.
- `test_missing_amount_value_returns_400` — body with `"amount": {"currency": "INR"}` → 400 with `field == "amount.value"`.
- `test_amount_stored_in_paise` — send `value=250000`, GET back, assert `amount.value == 250000`.

**Lifecycle / expiry tests:**
- `test_auto_expiry_via_get_by_id` — create a link with `expiry_date` 1 minute in the past; GET → `status == "EXPIRED"`.
- `test_auto_expiry_via_get_by_merchant_ref` — same as above via the merchant-ref endpoint.
- `test_processed_link_does_not_auto_expire` — approve link, then make `expiry_date` past; GET still returns `PROCESSED`.

**Cancel tests:**
- `test_cancel_processed_link_returns_400` — approve a link, then DELETE → 400.
- `test_cancel_already_cancelled_returns_400` — DELETE twice → second call returns 400.

**Resend tests:**
- `test_resend_on_cancelled_returns_400` — cancel then resend → 400.
- `test_resend_on_expired_returns_400` — let link auto-expire then resend → 400.

**Webhook tests** (require a small local HTTP listener — implement with `werkzeug.serving.make_server` in a daemon thread, or use `http.server.HTTPServer` with a custom handler that records every POST):
- `test_webhook_fires_on_success` — set `WEBHOOK_CALLBACK_URL` via `POST /api/config` to the listener, approve a link, wait briefly, assert listener received `event_type="ORDER_PROCESSED"`.
- `test_webhook_signature_matches_raw_body` — listener captures both raw body and `x-verify` header; recompute HMAC-SHA256 with `WEBHOOK_SECRET` over raw bytes, assert match.
- `test_webhook_uses_compact_json` — assert raw body has no spaces around `:` or `,` (i.e. matches `json.dumps(..., separators=(",", ":"))`).
- `test_webhook_payload_has_merchant_order_reference_and_rrn` — for a SUCCESS, assert `data.merchant_order_reference == merchant_ref` and `data.payments[0].acquirer_data.rrn` is set.
- `test_webhook_retries_on_500` — listener returns 500; observe ≥2 retry attempts before giving up.
- `test_webhook_status_retry_exhausted` — listener returns 500 for all attempts; after `WEBHOOK_MAX_RETRIES * WEBHOOK_RETRY_DELAY` seconds + slack, GET the link and assert `webhook_status == "RETRY_EXHAUSTED"`. (`webhook_status` isn't currently exposed on GET — see follow-up note.)

**Edge-case tests:**
- `test_cash_payment_method_rejected_on_sim_resolve` — POST `sim-resolve` with `payment_method="CASH"` → 400.
- `test_multiple_links_for_same_merchant_ref` — create two links with the same `merchant_payment_link_reference`; both retrievable by ID; merchant-ref lookup returns one of them deterministically (whichever the implementation picks — assert it's one of the two created).

A `webhook_status` field exposed on the GET response is needed for the `retry_exhausted` test to assert externally. Add it to the GET response shape in `server/app.py:1037-1046` — minor, no schema break.

### D. UI polish (light)

The Pay-by-Link tab in `ui/terminal.js:948-1015` is already broadly spec-compliant. Two small improvements:

**D1. Approve/Decline only when `PAYMENT_INITIATED`.** Currently shown for any non-PROCESSED/CANCELLED link (`ui/terminal.js:982`). Spec is stricter — gate them on `linkStatus === "PAYMENT_INITIATED"`. Cancel stays gated to `CREATED`/`CLICKED`. Open/Copy/Resend always shown.

**D2. Clean customer page rendering** — already covered by A1.

No new auto-refresh logic needed; the existing polling already drives `renderPluralFeed`.

### E. Out of scope (deliberately not doing this pass)

- Splitting `simulator.py` into `token_store.py` + `pay_link_store.py` — purely organisational, no behavior change.
- Renaming the token endpoint's `invalid_grant` error code to spec's `invalid_request` — cosmetic.
- Rewriting the customer page's NetBanking/Wallet branches to show bank dropdowns and wallet selectors — A1 fixes the rendering bug; richer per-method UI can be a follow-up.
- The structural refactor to a dedicated `webhook.py` module.

## Files to be modified

- `server/app.py` — A1, A2, B1, B2, B3, B5, B7, plus expose `webhook_status` on the GET shape (~120 lines net). Most density in lines 986–1265 (Pay-by-Link routes + customer page).
- `server/models.py` — B4: add `webhook_last_attempted_at` field (~1 line).
- `server/simulator.py` — B4: stamp `webhook_last_attempted_at` in `fire_webhook` (~3 lines).
- `server/config.py` — B6: fix `WEBHOOK_CALLBACK_URL` (~1 line).
- `frappe_integration/test_integration.py` — section C: ~20 new test functions plus a small webhook-capture helper (~250 lines added).
- `ui/terminal.js` — D1: tighten Approve/Decline gate (~3-line change in `renderPluralFeed`).
- `ui/index.html` — no change (form already has all spec fields).

## Existing pieces to reuse

- `validate_supported_payment_mode` (`server/app.py:623`) — for B5.
- `legacy_required_fields_missing` / `cloud_required_fields_missing` (`server/app.py:606`) — pattern for A2.
- `utc_timestamp()` (`server/app.py:43`) — for B4.
- `set_terminal_state()` (`server/app.py:81`) — already wired from sim-resolve flow; no new state mutators needed.
- `fire_webhook` (`server/simulator.py:128`) — extend, don't replace.
- `getStatusColor` / `getWebhookColor` in `ui/terminal.js:995` — reuse for any new status surface.

## Verification

After implementation, in order:

1. **Server starts cleanly:** `cd server && python app.py` — no import errors, no startup exceptions, all routes registered (existing and new `sim-initiate`).
2. **Customer page renders correctly:** `curl -X POST .../api/auth/v1/token ...` to get a token, create a link via `curl -X POST .../api/pay/v1/payment-links ...`, open the returned `payment_link_url` in a browser. Assert: amount displays as ₹X,XXX.XX (not literal `{txn.amount_paise / 100:,.2f}`), description and expiry date render. Click UPI, observe link status flips to `PAYMENT_INITIATED` (verify via `GET /api/pay/v1/payment-links/<id>`). Click Approve, see success screen.
3. **Validation fires:** `curl -X POST .../api/pay/v1/payment-links` with empty body → 400 with `field` in response.
4. **Auto-expiry fires:** create link with `expiry_date` 1 minute in the past, GET → `status == "EXPIRED"`.
5. **Webhook integrity:** start a tiny listener (`python -m http.server 8000` is enough to confirm POST arrives; for signature verification the new tests handle this end-to-end). Approve a link, observe a single POST with `x-verify` header on the listener.
6. **Existing flows still work:** run the legacy/cloud `curl` flows from `CLAUDE.md` Common commands and confirm `/api/payment` and `/API/CloudBasedIntegration/V1/...` all behave as before. (No code in those paths is touched, but it's worth a smoke test.)
7. **Test suite passes:** `cd frappe_integration && python test_integration.py` — all 8 existing tests + ~20 new tests pass. The webhook-retry tests will take ~30–60 seconds because they actually wait for `WEBHOOK_MAX_RETRIES * WEBHOOK_RETRY_DELAY`.
8. **Update CLAUDE.md** — the `/sim-initiate` route is now distinct from `/sim-resolve`; update the API surface section accordingly. (Single-line change.)
