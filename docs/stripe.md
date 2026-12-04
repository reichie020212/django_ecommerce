# Lumen Goods — Stripe integration

## Required env

Set these in `.env` before exercising the Payment step end-to-end:

```
STRIPE_SECRET_KEY=sk_test_…              # backend (PaymentIntent + webhook verify)
STRIPE_WEBHOOK_SECRET=whsec_…            # backend (webhook signature)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_…   # frontend (Stripe.js + Elements)
```

Until real keys are set, the Shipping form still renders, but `POST /api/checkout/payment-intent/` returns `503 {"detail": "Set STRIPE_SECRET_KEY..."}` and the frontend surfaces that message in the checkout flow. Test keys come from your Stripe dashboard (`Developers → API keys`).

## Mode

- **Test mode** in dev (`sk_test_…`, `pk_test_…`).
- **Live mode** in prod — same env vars, swapped keys, loaded from `infra/secrets/`.

## API surface

| Endpoint | Purpose |
|---|---|
| `POST /api/checkout/payment-intent/` | Validates the current cart and shipping body, creates an `Order` (status: pending), creates a Stripe `PaymentIntent`, returns `{ client_secret, payment_intent_id, order_id, display_number, amount_cents }`. |
| `POST /api/checkout/confirm/` | Body `{ payment_intent_id }`. Idempotent: re-retrieves the PI from Stripe; on `succeeded`, marks the Order paid, increments coupon redemptions, and clears the originating cart. |
| `POST /api/webhooks/stripe/` | Verifies the signature with `STRIPE_WEBHOOK_SECRET`; on `payment_intent.succeeded`, marks the Order paid (idempotent if already paid). On `payment_intent.payment_failed`, records `stripe_status`. |
| `POST /api/coupons/redeem/` | Body `{ code }`. Returns `{ valid, code, percent_off, amount_off_cents }` for redeemable coupons; `{ valid: false }` otherwise. `LUMEN10` (10% off) is seeded by `promotions/migrations/0002_seed_lumen10.py`. |

## Frontend wiring

`frontend/components/Checkout.tsx` uses `@stripe/react-stripe-js`'s `<Elements>` provider, fed with the `client_secret` returned from `POST /api/checkout/payment-intent/`. The `<PaymentElement />` renders the multi-method card form. Final charge runs `stripe.confirmPayment({ redirect: 'if_required' })`; on success the frontend POSTs to `/api/checkout/confirm/` to finalize the order server-side.

## Webhook events handled

- `payment_intent.succeeded` → mark order paid (idempotent), record `stripe_status = "succeeded"`, set `paid_at`.
- `payment_intent.payment_failed` → record `stripe_status = "failed"`. The customer-facing UI shows the Stripe error message inline; the webhook is the safety net.
- `charge.refunded` → not handled in v1; refunds are issued from the Django admin and the webhook is a planned post-launch addition (it will mark the Order refunded and trigger a Celery email task).

## Test cards

Use the test card numbers from [Stripe's testing docs](https://docs.stripe.com/testing): the successful-payment card, the generic decline, insufficient funds, and a card that requires 3D Secure. Any future expiry; any 3-digit CVC; any ZIP. They only work with test-mode keys.

## Local webhook delivery (dev)

Stripe's CLI forwards live events to your local `/api/webhooks/stripe/`:

```bash
stripe listen --forward-to http://localhost:8000/api/webhooks/stripe/
# Copy the printed `whsec_…` into STRIPE_WEBHOOK_SECRET in .env, then restart api.
```

## Webhook signature verification

`orders.stripe_helpers.construct_webhook_event` wraps `stripe.Webhook.construct_event(payload, sig, secret)`. Bad signatures → 400. Missing config → 503. No fallbacks; we never trust an unverified webhook.

## Customer linkage

`accounts.User` already has a `stripe_customer_id` field (indexed, blank by default). The Stripe `Customer` row is created lazily on the first authenticated checkout — when an authed user `POST`s to `/api/checkout/payment-intent/` and they don't yet have a customer ID, the helper in `orders/stripe_helpers.py` creates one and stores its `cus_…` on the user.

Saved payment methods are then referenced via Stripe `PaymentMethod` IDs, never stored locally as raw card data. The list-cards UI on `/account` is a planned post-launch addition; the cleanest path is a link-out to the Stripe-hosted **Customer Portal** (`stripe.billing_portal.sessions.create`) so we don't reimplement the management UI ourselves.
