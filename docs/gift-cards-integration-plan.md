# TSSC gift cards: Gift Up + Stripe Checkout + Calendly

Status: **proposed architecture / implementation handoff; NOT deployed**  
Source: existing `aethereology/theskinsanctuary` main branch inspected December 7, 2026.  
Business: The Skin Sanctuary Co (Chesapeake, VA). Never publish the street address.  
Known checkout: https://checkout.yourgift.cards/dce9d1d1-dce7-4734-ad1f-c0fa90aff505  
Known Calendly account: https://calendly.com/theskinsanctuary  
Known deposit example: Korean Lash Lift & Tint, $130 service, $35 at booking. Verify this amount in the actual Calendly account before activating.

## Answer to product/ownership question

Stripe does NOT require, own, or automatically "use" Gift Up to issue gift cards. Gift Up is an independent gift-card issuer and ledger with an app in the Stripe Marketplace. If enabled:
1. **Gift Up -> Stripe payments:** Gift Up sells gift cards using TSSC's Stripe account; Gift Up issues and delivers them, Stripe collects the card payment.
2. **Gift Up -> Stripe Checkout & Billing:** an ADDITIONAL separate Gift Up integration mirrors eligible **currency-backed** gift-card balances into Stripe as promotion codes. A Stripe **Checkout Session** with `allow_promotion_codes: true` can redeem those codes; Gift Up handles the balance sync.
3. **Calendly -> Stripe:** Calendly independently charges booking deposits. Its Stripe payment field is not the same checkout as our own Stripe Checkout Session. Do NOT assume a Gift Up voucher entered there will redeem automatically.

Vendor references:
- https://help.giftup.com/article/75-stripe-payments
- https://help.giftup.com/article/188-stripe-checkout-billing
- https://calendly.com/help/calendly-stripe
- https://help.giftup.com/article/102-using-our-api-for-a-custom-integration
- https://developer.calendly.com/api-docs/calendly-api/scheduling-links/create-scheduling-link
- https://help.giftup.com/article/4-installing-our-drop-in-checkout-in-your-website

## Key product decision: keep two booking lanes

**Normal visitor:** existing service Book button -> existing paid Calendly event -> Calendly collects $35 deposit as before. Preserve all 16 service-specific booking links and the mobile "book my lash lift" CTA.

**Gift-card visitor:** "Have a gift card? Redeem here" -> /redeem -> $35 deposit processed through *TSSC-created Stripe Checkout Session*, with synchronized Gift Up gift-card promo code and any residual card charge -> verified completion -> server creates single-use Calendly link to an **unpaid** mirror event type -> booking confirmed by Calendly -> booking ledger updated. No second $35 Calendly payment. Gift card amount applied to deposit is credited toward service total.

We deliberately use an unpaid mirror event type for gift-card bookings because there is **no documented native Gift Up + Calendly payment-code integration**. A single-use link is not a full authentication system: gate its creation by validated payment, and do not publicly list the mirror event.

Before implementation, evaluate whether TSSC needs the fully automated lane right away. For immediate seasonal sales, launch /gift-cards and use a manual voucher verification / one-use Calendly coupon + Gift Up manual redemption workaround. Calendly offers per-event coupons with usage limits, including a 100% discount, but those coupons are NOT automatically Gift Up balances.

## Example: Korean Lash Lift $130, deposit $35

- $150 Gift Up currency-value card: Stripe Checkout deposit subtotal $35, voucher discount $35, out-of-pocket due $0; gift balance becomes $115; remaining service price due at visit $95; remaining card could cover that $95, leaving $20.
- $20 Gift Up currency-value card: deposit subtotal $35, voucher discount $20, Stripe card charge $15; gift balance $0; remaining service price due at visit $95.
- No voucher: customer stays on the existing $35-paid Calendly route (no custom checkout).

Rules: booking deposit is part of (not additional to) the $130 service price; make the payment/remaining balance explicit. Gift Up should be the authoritative card-balance ledger, never Stripe's coupon balance alone.

## Phase 0 — required provider configuration (no secrets in GitHub)

**Gift Up**
- Verify the exact provided hosted checkout belongs to Monica/TSSC; the supplied hosted page was not readable by the public browser tool. Do not invent voucher denominations, expiration, or refund rules.
- Select **currency-backed** gift cards for partial use toward any service; do not assume fixed-service gift vouchers work with Stripe promotion-code syncing.
- Enable Gift Up's **Stripe payments** integration to sell and deliver cards through TSSC's Stripe merchant account.
- Separately enable **Stripe Checkout & Billing** integration for gift-card promo-code synchronization. Ensure gift card codes are alphanumeric (Gift Up's docs: Stripe excludes punctuation in codes). Test that newly sold cards create matching valid codes in Stripe, with correct balance and refresh after redemption.
- Obtain official Gift Up drop-in checkout installation code from Monica's dashboard. Keep the hosted URL as the reliable fallback.
- Optional: configure Gift Up webhook signing secret if we need purchase/void/balance-change notifications.

**Stripe**
- Confirm that TSSC's existing `STRIPE_SECRET_KEY` in Vercel belongs to the **same merchant Stripe account** connected to Gift Up and to Calendly (separate integrations; matching account does not merge payment workflows).
- Configure a booking-specific webhook endpoint (verify signature), restricted provider API permissions, and a dedicated deposit Checkout product or dynamic price (server-generated, never client-provided amount).
- Set `allow_promotion_codes: true` only on the booking deposit Checkout Sessions where coupon use is intended.
- Confirm behavior with 100% voucher discount: completed zero-total Checkout Session, no card charge; validate its `payment_status` / relevant complete events in test mode, not just redirected query params.
- Account for **any** other available Stripe promotion codes: do not treat an arbitrary non-Gift-Up coupon as proof of voucher-funded deposit. Validate eligible discount/entitlement server-side.

**Calendly**
- Existing paid Korean Lash Lift event remains the public default (verify deposit is still $35).
- Create a *separate unlisted, no-payment* Korean Lash Lift event for redeemed gift-card deposits, with same appointment length, staff, buffers, location policy, and connected calendar availability. Do not advertise the unpaid event publicly.
- Obtain the event-type URI and API token/OAuth permissions for single-use scheduling links. Required API: `POST /scheduling_links` with `max_event_count: 1`.
- Confirm mirror event and paid event check the same connected calendar for conflicts; test no double booking. For other services, only add equivalent mirror events if their booking fees warrant it.
- Configure booking and cancellation webhooks. Document the cancellation/refund rule, including when deposit credit is reinstated.

## Phase 1 — launch gift-card sales with existing Gift Up checkout

- Create `app/gift-cards/page.tsx` with branded card copy, FAQ, policies, non-street location "Chesapeake, VA", and a prominent "Purchase Gift Voucher" link pointing to the confirmed hosted checkout.
- When Monica supplies her Gift Up embed installation snippet, add a client-side `components/gift-cards/GiftUpCheckout.tsx` wrapper. Load provider script once. Respect consent, CSP and accessibility. If embed fails, show the hosted-link fallback. Do NOT fabricate install code from the checkout URL.
- Add "Gift Cards" to `components/Header.tsx`, `components/Footer.tsx` and the homepage seasonal feature; preserve mobile sticky "book my lash lift" CTA.
- For Christmas promotion, a dismissible seasonal banner is optional; gift-card page remains year-round.
- Include gift-card and redemption instructions consistent with Monica's actual policy. No full street address.

## Phase 2 — voucher-aware appointment deposit checkout

Suggested additions (names may be adjusted to existing conventions):

- `app/redeem/page.tsx`: service selection, clear amount due and voucher field; don't call public Calendly payment event.
- `app/api/gift-bookings/checkout/route.ts`: POST validates chosen service from server-side catalog, creates booking intent and a Stripe Checkout Session for the deposit. For Korean Lash Lift, amount 3500 cents. Add `allow_promotion_codes: true`, client reference and unique booking-intent metadata; set correct success/cancel URLs.
- `app/gift-bookings/complete/page.tsx`: after returning from Stripe, server retrieves the Checkout Session and verifies completed, legitimate, correctly linked settlement (including no-payment-required sessions). Idempotently create/retrieve single-use Calendly link for the **unpaid** mirror event type. Show "Choose appointment time"; never expose unverified link.
- `app/api/webhooks/stripe/route.ts`: verify raw body + Stripe signature; idempotently record `checkout.session.completed`, asynchronous settlement events as necessary, amount actually paid, discount amount, any Git Up-related Stripe coupon identity, and booking intent.
- `lib/calendly-api.ts`: server-only Calendly REST API helper for one-time link creation, event matching, and webhook processing.
- `app/api/webhooks/calendly/route.ts`: verify provider authenticity; map scheduled invitee to booking intent by opaque tracking ID and identify appointment confirmed/canceled.
- `lib/giftup.ts` or `app/api/webhooks/giftup/route.ts`: **only if needed** for verified balance/restore workflows or when not using coupon synchronization. NEVER perform a second Gift Up redemption when its Stripe Checkout integration already redeems automatically.
- `lib/booking-intents.ts` / persistent database: durable booking state machine and reconciliation ledger.
- `docs/gift-card-ops.md`: how Monica redeems remaining value at appointment and reconciles cancellations.

Important: the existing `app/api/checkout/route.ts` is for **shop products** and currently creates ordinary Stripe Checkout sessions with no promotion-code setting. Do not reuse its product catalog or success page to mark appointment deposits paid; refactor shared Stripe initialization only if safe.

Example BookingIntent fields (Postgres): `id` UUID, `service_key`, `deposit_cents`, `stripe_checkout_session_id` unique, `stripe_payment_intent_id`, `stripe_discount_cents`, `stripe_amount_total_cents`, `gift_card_reference_hash`, `calendly_single_use_url`, `calendly_event_uuid`, `status`, `expires_at`, `created_at`, `updated_at`.

Statuses: CREATED -> CHECKOUT_PENDING -> CHECKOUT_COMPLETE -> SCHEDULING_PENDING -> BOOKED. Alternate transitions: PAYMENT_FAILED, ABANDONED, CANCELED, RECONCILIATION_REQUIRED, CREDIT_RESTORED.

Persist state **before** redirecting to Stripe. Verify webhook signatures, use a unique index on webhook event ID and Stripe Session ID, and lock on booking intent before link issuance. Do not trust a success URL parameter as payment proof.

### Critical failure scenarios

- Stripe payment completes but the client leaves before selecting a Calendly time. Preserve a resume link for the booking intent; send reminders as permitted. Have a documented expiry/refund-or-reinstatement process; NEVER silently consume $35 indefinitely.
- Gift Up balances sync asynchronously. Do not assume a Stripe promo code exists immediately after card purchase; handle synchronization delays gracefully.
- Two clients try to redeem the same card simultaneously: Gift Up remains balance authority; test sync/concurrency and add reconciliation. Avoid issuing two no-payment booking links based on the same deposit.
- If customer cancels under an eligible policy, credit must be restored correctly to Gift Up (or refunded to card for any non-gift portion), with an auditable transaction. **Refunding a Stripe $0 charge does not restore redeemed gift-card credit by itself.**
- No-payment Calendly event is not public; single-use links may still be shared or abandoned. Rate-limit issuance, bind to booking intent, track booking completion, and review misuse.
- For in-person balance settlement, Monica should redeem remaining voucher value once in Gift Up, and deduct only the remaining service price; avoid double charging amounts already recognized as deposit.
- Reconcile asynchronous provider events even if received more than once or out of order. Recover on transient API failures.

## Optional simpler mode — custom Gift Up API instead of Stripe coupons

If the Stripe Checkout & Billing coupon syncing cannot be configured reliably:
1. Request voucher code on TSSC redeem page.
2. Validate Gift Up card status and balance server-side via Gift Up API.
3. Use Stripe for any non-gift portion of deposit.
4. Atomically coordinate voucher redemption and booking-intent state, with manual recovery if external APIs disagree.
5. Release the unpaid Calendly event link only when the deposit is fully covered.
6. Implement a tested restore/refund workflow.

This avoids reliance on Stripe coupon synchronization but entails significantly more bespoke credit accounting, double-redemption prevention, and operational burden. Do not use **both** manual Gift Up redemption and Gift Up auto-sync redemption for the same transaction.

## Variables and provider access

Environment/config placeholders (never commit real keys):
- `STRIPE_SECRET_KEY` already used for shop Checkout; verify Stripe account association.
- `STRIPE_WEBHOOK_SECRET` booking checkout webhook signing secret.
- `CALENDLY_ACCESS_TOKEN` server-only; `CALENDLY_GIFT_BOOKING_EVENT_TYPE_URI` for no-payment mirrored event.
- `CALENDLY_WEBHOOK_SIGNING_KEY` where supported by the selected webhook auth method.
- `GIFTUP_API_KEY` **only** if making direct Gift Up API calls.
- `GIFTUP_WEBHOOK_SECRET` if subscribing to Gift Up webhooks.
- `DATABASE_URL` for durable booking ledger.
- `NEXT_PUBLIC_APP_URL` existing app base URL config.

Do not connect accounts or store keys in GitHub. Monica must authorize the two Gift Up/Stripe integrations and Calendly settings directly in provider dashboards.

## Acceptance tests / go-live gates

- Gift card purchased from TSSC website, delivered exactly once, reflected in Gift Up and (when configured) in Stripe Checkout promo list.
- For voucher balances $0, $20, $35, and $150, booking checkout collects only the required difference; zero-total sessions are accepted securely.
- Each checkout applies voucher credit to deposit exactly once; no accidental full $130 charge at booking.
- Paid regular Calendly booking continues to collect $35 and uses existing service-specific CTA.
- Gift-card booking yields a **single-use no-payment** Calendly reservation without a second deposit request.
- Resulting appointment is on Monica's calendar once, correct service/duration, and confirmation is visible in TSSC ledger.
- Abandoned checkouts, paid-but-not-booked, repeated webhooks, expired links, cancellation and voucher restoration are exercised.
- Confirm allowed coupons cannot bypass deposit without valid funding.
- Browser QA on mobile and desktop, accessibility audit, Stripe/Gift Up sync and end-to-end calendar sandbox tests.
- Build passes `npm run build`, no sensitive credentials or precise street address leaked.
- Only promote automated redemption publicly after real-provider staging end-to-end tests and Monica approves cancellation/refund rules.

## Commercial and provider notes

Gift Up charges a separate published platform fee (currently 3.49% of gift card sale, minimum $0.50) plus Stripe processing fees, subject to the specific plan. Confirm in Monica's dashboard before launch.

References:
- https://help.giftup.com/article/32-how-and-when-you-get-paid
- https://help.giftup.com/article/188-stripe-checkout-billing
- https://help.giftup.com/article/75-stripe-payments
- https://calendly.com/help/calendly-stripe
- https://developer.calendly.com/api-docs/calendly-api/scheduling-links/create-scheduling-link

**Not implemented by this document.** No keys, event-type IDs, live Gift Up configuration, confirmed checkout denominations, or real payment webhooks were available for an end-to-end deployment. Keep financial workflows disabled until configured and tested.
