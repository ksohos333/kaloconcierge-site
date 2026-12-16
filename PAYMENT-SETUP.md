# Payment portal — setup guide

**Current state (2026-12-15):** the payment portal is **LIVE** as a bank-transfer
portal. Both payment pages (EN/GR) now have an interactive section: pick the
amount (€75 deposit / €150 full / custom), optionally set a reference, and the
page renders a **SEPA EPC QR code** (`BCD/SCT`, Eurobank) that banking apps can
scan to open a pre-filled transfer — plus the static details block with a
copy-IBAN button. The QR is generated entirely in the visitor's browser by a
self-hosted copy of `js/qrcode.js` (qrcode-generator 1.4.4, Kazuhiko Arase, MIT
license — no CDN, no network calls, no tracking).

The card section is **staged for a Stripe Payment Link** (debit-only policy
stated on the page). The PayPal and Ko-fi sections remain commented out. To
enable the card option: create a Stripe Payment Link (see section 1),
uncomment the card section in the payment pages, and replace
`REPLACE_STRIPE_PAYMENT_LINK` with the URL.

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

## 1. Stripe — the card option (staged, needs account + Payment Link)

1. Create an account at dashboard.stripe.com/register (Greece is supported)
   with **konstantinos.sohos@gmail.com**. Verify the email.
2. Activate the account: country Greece, individual / sole proprietor if
   offered, your ΑΦΜ, ID document, and the Eurobank IBAN
   (`GR9102606080000510201062628`) as the payout account. Activation review
   is usually fast but can take a day or two.
3. Dashboard → **Payment Links** → **New**.
4. Pricing model: **Customers choose what to pay** — one-time payments only
   (fits the deposit / balance flow).
5. Copy the `buy.stripe.com/...` URL into the payment pages' card sections
   (uncomment them first). Policy on the page: debit only, no credit.
6. Fees: check the current EU pricing at stripe.com/pricing before relying
   on it.

## 2. Wise payment request link (alternative card option)

1. Wise app → **Request money** → create the request (amount can be left open
   so the payer enters it).
2. Choose **Share** → the Wisetag general link is permanent and reusable;
   amount-specific links expire after 30 days.
3. The payer pays by card on Wise's secure page — details never touch this
   site. Useful if Stripe activation is delayed.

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

## 6. Calendly booking link — LIVE

The "Book a meeting" sections are live on both homepages, pointing at
**https://calendly.com/ksohos** (account: ksohos@protonmail.com, free plan,
one event type). Booking notifications go to the Proton inbox automatically.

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
