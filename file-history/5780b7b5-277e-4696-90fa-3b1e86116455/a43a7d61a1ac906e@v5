# Pay-by-Link API Logging

## Context

When the Send Payment Link button fails, the user sees a single
"Payment link failed" toast with no clue where in the chain it broke.
Add console logging so the request and response of each Pay-by-Link API
call are visible in the bench-start console (via `print`) and the Frappe
site log (via `frappe.logger()`).

The user's original instructions named `payment_link.py` and
`services.py`. Both were deleted in Phase 1. Per the user's confirmation,
logging goes into the two current files instead:

- `pinelabs_fin/api/plural.py` — orchestration entry (`initiate_payment_link`)
- `pinelabs_fin/api/plural_client.py` — HTTP layer
  (`_get_plural_access_token`, `create_payment_link`)

## Scope

Only logging is added. No helpers, no doctype changes, no architecture
changes, no settings changes, no rewrites.

Each log line uses both:
- `print(...)` — lands in the bench-start console
- `frappe.logger().info(...)` for normal lines / `.error(...)` for errors
  — lands in the Frappe site log

Lines are prefixed `[PineLabs PayByLink]` so they're greppable.

## Changes

### `pinelabs_fin/api/plural_client.py`

Inside `_get_plural_access_token` (currently lines 227–260):

1. Right after the `url = ...` and `payload = {...}` lines for the token
   request, before `requests.post(...)`:
   ```python
   print(f"[PineLabs PayByLink] Token Request: url={url} payload={payload}")
   frappe.logger().info(f"[PineLabs PayByLink] Token Request: url={url} payload={payload}")
   ```
2. Inside the `except Exception as exc:` for the token request:
   ```python
   print(f"[PineLabs PayByLink] Token ERROR: {exc}")
   frappe.logger().error(f"[PineLabs PayByLink] Token ERROR: {exc}")
   ```
3. Right after `data = response.json() if response.text else {}`:
   ```python
   print(f"[PineLabs PayByLink] Token Response: status={response.status_code} body={data}")
   frappe.logger().info(f"[PineLabs PayByLink] Token Response: status={response.status_code} body={data}")
   ```

Inside `create_payment_link` (currently lines 58–93):

4. Right before `requests.post(...)`:
   ```python
   print(f"[PineLabs PayByLink] Link Request: url={url} payload={payload}")
   frappe.logger().info(f"[PineLabs PayByLink] Link Request: url={url} payload={payload}")
   ```
5. Inside the `except Exception as exc:` for the link request:
   ```python
   print(f"[PineLabs PayByLink] Link ERROR: {exc}")
   frappe.logger().error(f"[PineLabs PayByLink] Link ERROR: {exc}")
   ```
6. Right after `data = response.json() if response.text else {}`:
   ```python
   print(f"[PineLabs PayByLink] Link Response: status={response.status_code} body={data}")
   frappe.logger().info(f"[PineLabs PayByLink] Link Response: status={response.status_code} body={data}")
   ```

### `pinelabs_fin/api/plural.py`

Inside `initiate_payment_link` (the whitelisted entry point):

7. At the top of the function body, before any other work:
   ```python
   print(f"[PineLabs PayByLink] Initiate: reference_doctype={reference_doctype} reference_name={reference_name} flow={flow}")
   frappe.logger().info(f"[PineLabs PayByLink] Initiate: reference_doctype={reference_doctype} reference_name={reference_name} flow={flow}")
   ```
8. Just before the final `return result`:
   ```python
   print(f"[PineLabs PayByLink] Initiate Result: {result}")
   frappe.logger().info(f"[PineLabs PayByLink] Initiate Result: {result}")
   ```

If `initiate_payment_link` already wraps its body in a `try/except`, add
an error log inside that handler too (matching the same pattern). If it
doesn't, leave it — propagated exceptions land in `frappe.log_error`
already.

## Files touched

- `pinelabs_fin/api/plural_client.py` — 6 log calls inserted
- `pinelabs_fin/api/plural.py` — 2 log calls inserted (plus 1 if there's
  a wrapping try/except)

No other files touched.

## Verification

1. `bench --site payment.local console`:
   ```python
   import frappe
   frappe.cache().delete_value("pine_plural_access_token")
   from pinelabs_fin.api.config import test_plural_connection
   test_plural_connection()
   ```
   Expect `[PineLabs PayByLink] Token Request:` and
   `[PineLabs PayByLink] Token Response:` in the bench-start console and
   in `bench --site payment.local tail-logs`.

2. Open a Sales Invoice → click Send Payment Link → flow=All Methods.
   Expect (in order):
   - `[PineLabs PayByLink] Initiate: reference_doctype=Sales Invoice ...`
   - `[PineLabs PayByLink] Token Request: ...` (only if cache cold)
   - `[PineLabs PayByLink] Token Response: ...`
   - `[PineLabs PayByLink] Link Request: ...`
   - `[PineLabs PayByLink] Link Response: ...`
   - `[PineLabs PayByLink] Initiate Result: {...}`

3. Error path — temporarily point `plural_base_url` at a bogus host,
   click Send Payment Link. Expect `[PineLabs PayByLink] Token ERROR: ...`
   followed by `[PineLabs PayByLink] Initiate Result:` carrying the
   failure dict.
