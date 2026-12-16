# Payment portal — setup guide

**Current state (2026-12-15):** the payment portal is **LIVE** as a bank-transfer
portal. Both payment pages (EN/GR) now have an interactive section: pick the
amount (€75 deposit / €150 full / custom), optionally set a reference, and the
page renders a **SEPA EPC QR code** (`BCD/SCT`, Eurobank) that banking apps can
scan to open a pre-filled transfer — plus the static details block with a
copy-IBAN button. The QR is generated entirely in the visitor's browser by a
self-hosted copy of `js/qrcode.js` (qrcode-generator 1.4.4, Kazuhiko Arase, MIT
license — no CDN, no network calls, no tracking).

The card section is **staged for a Wise payment request link** (debit-only
policy stated on the page). The PayPal and Ko-fi sections remain commented
out. To enable the card option: create the payment request in the Wise app
(Request money → share link), uncomment the card section in both payment
pages, and replace `REPLACE_WISE_PAY_LINK` with the URL.

`payment.html` and `payment-gr.html` carry placeholders inside the commented
sections. Check what's left at any time:

```bash
grep -n "REPLACE_" *.html
```

## Placeholders (only needed when enabling that option)

| Placeholder | Replace with |
|---|---|
| `REPLACE_WISE_PAY_LINK` | Wise payment request link (the card option) |
| `REPLACE_STRIPE_PAYMENT_LINK` | Stripe Payment Link URL (`buy.stripe.com/...`) |
| `REPLACE_PAYPALME` | your PayPal.me username |
| `REPLACE_KOFI` | your ko-fi.com username |

## 1. Wise payment request link — the next card option

1. Wise app → **Request money** → create the request (amount can be left open
   so the payer enters it).
2. Choose **share link / copy link** and paste it into both payment pages'
   card sections (uncomment them first).
3. The payer opens the link and pays by debit card on Wise's secure page —
   card details never touch this site. **Policy: debit only, no credit.**

## 2. Stripe (alternative, fuller card checkout)

1. Create an account at dashboard.stripe.com (Greece is supported). Activation
   needs ID verification and a payout bank account — check at activation which
   account details Stripe accepts.
2. Dashboard → **Payment Links** → **New**.
3. Pricing model: **Customers choose what to pay** — verified in Stripe's docs
   (docs.stripe.com/payment-links/create): supported for one-time payments, not
   recurring. This fits the deposit / balance model.
4. Copy the `buy.stripe.com/...` URL into both payment pages.
5. For the Care plan (€40/month), create a **separate** Payment Link with a
   fixed recurring price and share it in offers — only add it to this page if
   you want self-serve sign-up.
6. Fees: check the current EU pricing at stripe.com/pricing before deciding.

## 3. PayPal

1. Claim your PayPal.me link at paypal.me (a business account is recommended
   for receiving commercial payments).
2. Replace `REPLACE_PAYPALME` in both files.
3. Fees for commercial payments are a percentage plus a fixed amount — check
   the current numbers in your PayPal account before relying on it.

## 4. Ko-fi

1. Create a page at ko-fi.com and pick a username.
2. Connect Stripe and/or PayPal in Ko-fi settings — payments then go to your
   own accounts.
3. Replace `REPLACE_KOFI` in both files.

## 5. Bank transfer (Eurobank) — LIVE

Details in both payment pages (visible text and the button's `data-copy`):

- Holder: `SOHOS KONSTANTINOS`
- IBAN: `GR9102606080000510201062628` (bank code 026 = Eurobank Ergasias)
- BIC: `ERBKGRAA`

If the account ever changes, update **both** files — the IBAN appears twice in
each (visible text and `data-copy`).

## 6. Calendly booking link — staged

A "Book a meeting" section is commented out in both homepages
(`index.html`, `index-gr.html`), waiting for `REPLACE_CALENDLY_LINK`.

1. Sign up at calendly.com/signup with **ksohos@protonmail.com** (email
   signup, not "Sign up with Google" — that would attach the Gmail identity).
2. Verify the email (lands in the Proton inbox).
3. Create one event type: 20 minutes, "Συνάντηση / Meeting", phone or at
   their shop; set availability; timezone Europe/Athens.
4. Copy the booking link (`calendly.com/username/event`) and replace
   `REPLACE_CALENDLY_LINK` in both homepages; uncomment the sections.

**Notifications** (verified from Calendly help, 2026-12-15): they go to the
login email by default → **ksohos@protonmail.com**, automatically. Sending to
extra addresses needs the paid Standard plan (Automations → "Email someone
else"); on the free plan the documented path is a forward filtered on
`notifications@calendly.com` and `no-reply@calendly.com` → set that up in
Proton to also reach `konstantinos.sohos@gmail.com`.

Note: the site links out to Calendly rather than embedding their widget
script, keeping the no-third-party-scripts promise on kaloconcierge.com
itself.

## 7. Going live

From this directory: `vercel deploy --prod` (CLI) or push to GitHub if the
project auto-deploys from the repository.

## Two things worth deciding with care

- **Vercel Hobby plan is for non-commercial use** per its terms. A business
  payment page sits awkwardly on it; Vercel Pro is $20/month. Your call —
  nothing breaks today.
- **Greek invoicing**: online payments still need proper invoices/receipts
  (myDATA / POS-era rules). That's accountant territory — just make sure it's
  part of the plan before money flows.

## After going live

- Test each method with a small real payment (e.g. €1 via a card of your own)
  and confirm it lands. Refund it afterwards if you like.
- Re-check the privacy promises on the home page still hold: the payment page
  adds no cookies and no tracking of its own; only the providers' own pages
  (which you leave this site for) do what they do under their policies.
