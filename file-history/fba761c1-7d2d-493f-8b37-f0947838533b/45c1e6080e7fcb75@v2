# Plan for Extending Pine Labs POS Simulator

## Context
The simulator currently supports legacy `/api/payment` and cloud‑based integration endpoints for CARD and UPI flows. We need to add support for six additional Pine Labs Plural API payment modes (NETBANKING, WALLET, CARD + EMI, CARDLESS_EMI, BNPL, PAYMENT_LINK) while preserving existing behaviour.

## High‑level Approach
1. **Data model** – introduce `server/models.py` with a `Transaction` dataclass (or plain dict schema) that captures all fields used by both existing cloud transactions and the new plural payments (including `plural_payment_method`, `redirect_url`, `webhook_fired`).
2. **Configuration** – extend `server/config.py` with webhook settings (`WEBHOOK_CALLBACK_URL`, `WEBHOOK_SECRET`, `WEBHOOK_ENABLED`).
3. **EMI data** – add static `server/emi_data.py` containing the `EMI_PLANS` dictionary.
4. **Outcome routing** – implement `resolve_plural_payment` in a new module `server/simulator.py`. It will inspect the incoming `payment_method` and auxiliary fields (`bank_code`, `wallet_type`, `card_bin`, `customer_mobile`, etc.) and return one of `"success"`, `"declined"`, or `"timeout"` based on the test identifiers defined in the specification.
5. **Webhook dispatch** – add a helper `dispatch_webhook(transaction, outcome)` in `server/simulator.py`. It builds the JSON payload, signs it with HMAC‑SHA256 using `WEBHOOK_SECRET`, and posts to `WEBHOOK_CALLBACK_URL` in a daemon thread.
6. **Flask routes** – extend `server/app.py` with the new endpoints:
   - `POST /api/pay/v1/orders/<order_id>/payments` – validates request, creates a `Transaction` (using `models.Transaction`), stores it in `cloud_transactions`, sets `manual_action_required` based on `config.OUTCOME_MODE`, returns `redirect_url` and initial status.
   - `GET /api/pay/v1/orders/<order_id>/payments/<payment_id>` – returns current status (`PENDING`, `SUCCESS`, `FAILED`).
   - `GET /api/pay/v1/emi-plans` – reads `emi_data.EMI_PLANS`, falls back to `DEFAULT`, computes monthly instalment if `amount` query param is present.
   - `GET /api/pay/v1/payment-methods/netbanking` – returns static list of supported banks.
   - `POST /api/pay/v1/payment-links` – creates a payment‑link record (in‑memory dict), returns link URL.
   - `GET /api/pay/v1/payment-links/<link_id>` – returns link status.
   - `POST /api/simulator/trigger-webhook` – manual trigger for testing; calls `dispatch_webhook`.
   - `GET /sim/redirect/<order_id>` – renders a simple HTML page (via `render_template_string`) with Approve/Decline/Timeout buttons that POST to `/api/transactions/<ptrn>/resolve`.
7. **UI extension** – modify `ui/index.html` (and accompanying `terminal.js` if needed) to add a **Plural Payments** tab showing a table of plural transactions, action buttons, webhook trigger, live‑refresh toggle, and a payment‑link generator form.
8. **Connector updates** – in `frappe_integration/pinelab_connector.py` add methods for each new mode (`initiate_netbanking`, `initiate_wallet`, `initiate_cc_emi`, `initiate_cardless_emi`, `initiate_bnpl`, `create_payment_link`, `get_payment_link_status`, `get_emi_plans`, `get_payment_status`). Each method builds the appropriate JSON payload, posts to the new simulator endpoints, parses the response, and raises `PineLabsError` on non‑200 / error codes.
9. **Tests** – extend `frappe_integration/test_integration.py` with test functions for every new flow (netbanking success/failure, wallet success/failure, EMI lookup, EMI payment, cardless EMI, BNPL, payment‑link lifecycle, webhook firing, manual‑mode pending behavior). Tests will:
   - Call `/api/config` to set `outcome_mode` (`manual`, `card_rules`, or `random`).
   - Use the new connector methods to invoke the simulator.
   - Poll status via the appropriate endpoint or use `/api/transactions/<ptrn>/resolve` when in manual mode.
   - Verify that the response JSON contains expected keys (`ResponseCode`, `ResponseMessage`, `PaymentMethod`, etc.) and that webhook payloads are posted when enabled.
10. **Documentation** – update `README.md` and `CLAUDE.md` sections to include the new endpoints, payload schemas, and UI tab description.

## File Modification Order
1. `server/emi_data.py` – create with static `EMI_PLANS` dict.
2. `server/models.py` – create `Transaction` dataclass (fields listed above).
3. `server/config.py` – add webhook constants with sensible defaults.
4. `server/simulator.py` – create module containing:
   - `resolve_plural_payment(request_data)`
   - `dispatch_webhook(transaction, outcome)`
   - helper functions for signature generation.
5. `server/app.py` – import `models` and `simulator`; add the new route handlers; ensure they interact with `cloud_transactions` and `transaction_log` consistently.
6. `ui/index.html` – add a new tab markup for **Plural Payments**; minimal changes to static HTML; JS enhancements can be added later.
7. `frappe_integration/pinelab_connector.py` – add the nine new public methods, updating the class docstring accordingly.
8. `frappe_integration/test_integration.py` – add test suites for each new method, following the existing pattern.
9. `README.md` – append a “New Plural API Endpoints” section.
10. `CLAUDE.md` – add a brief note in the “High‑level architecture” that `server/models.py` and `server/simulator.py` now exist and describe the new Plural flow.

## Verification
- **Unit‑level**: Run `python -m pytest frappe_integration/test_integration.py` after starting the simulator (`python server/app.py`). All existing tests plus the new ones must pass.
- **Manual UI check**: Open `ui/index.html` and verify the **Plural Payments** tab appears, displays created transactions, and the Approve/Decline buttons resolve payments correctly.
- **Webhook**: Start a simple HTTP echo server (e.g., `python -m http.server 8000`) and point `WEBHOOK_CALLBACK_URL` to `http://localhost:8000/webhook`. Ensure the echo server receives a JSON payload with a valid `signature` header after a transaction resolves.
- **Backward compatibility**: Execute the original legacy `/api/payment` flow and cloud upload/status/cancel flows; confirm responses are unchanged.

## Risks & Mitigations
- **Name collisions** – new route paths must not overlap existing ones; we use the `/api/pay/v1/…` namespace which is distinct.
- **Thread safety** – all modifications to `cloud_transactions` and `transaction_log` continue to use the existing `lock` primitive.
- **Signature correctness** – use `hmac.new(secret.encode(), payload.encode(), hashlib.sha256).hexdigest()`; include unit test to verify header format.
- **UI impact** – only adding a new tab; existing UI logic remains untouched.

---
*End of plan.*