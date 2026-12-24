# partial.ly checkout: how it works, what it costs, setup steps, and the fine print before you sign up

*Disclosure: links in this article are affiliate links to Partial.ly. If you open an account through them, I may earn a commission at no extra cost to you. I only recommend it where the math and the model genuinely fit.*

If you searched **partial.ly checkout**, you probably fall into one of two camps: you are a merchant deciding whether to put a Partial.ly payment plan button on your store, or you are a buyer staring at a Partial.ly checkout screen wondering what happens to your money. This guide covers both, because understanding the buyer side is what keeps merchants out of refund disputes later.

Short version for merchants: Partial.ly lets you offer payment plans, layaway, deposits, and pre-order schedules under your own terms. There are no credit checks and no third-party lender. You set the down payment, frequency, and duration; the buyer pays a down payment today and the rest automatically over time. Signing up is free, there is no monthly fee, and the standard price is **2% per successful transaction for domestic cards**, on top of Stripe's normal processing fees.

[👉 Open a free Partial.ly account and test the checkout](https://partial.ly/?a=yY77u1) — registration costs nothing, requires no credit card, and you can click through your own checkout before committing to anything. The fastest way to see what your customers would see is also Partial.ly's interactive checkout demo on its official site, where you click a product, pick a down payment, term, and frequency, and watch the installment plan update live. Every checkout you embed is branded to your own store.

## Partial.ly plans and what they actually cost

Partial.ly does not sell tiered monthly subscriptions. Its pricing is usage-based, with a custom option if you want negotiated terms. You will need a **Stripe account** to process the payments.

| Plan | Price & billing cycle | Key differences | Link |
| --- | --- | --- | --- |
| **Standard** | **2% per successful transaction** (domestic cards). No monthly or fixed fees; free signup, no credit card required. Billed as each payment succeeds, not as a monthly subscription. | Full self-serve payment plans: down payment, frequency, and term control; automated scheduled collections; manual early or custom payments with automatic schedule adjustment; embeddable button/widget and pre-built plan types. | [ Start with the Standard Partial.ly plan](https://partial.ly/?a=yY77u1) |
| **Custom** | Contact sales for a quote; no public per-transaction rate listed. | For businesses that need negotiated pricing or terms beyond the standard self-serve setup. You can also combine this with Partial.ly's Fully Custom API checkout route if your schedule logic is unusual. | [ Get in touch about custom Partial.ly pricing](https://partial.ly/?a=yY77u1) |

Two cost details deserve plain English, because they surprise people:

1. **The 2% is Partial.ly's fee, not your all-in processing cost.** Stripe processes the card payments and charges its own processing fees separately. Budget for both.
2. **2% is quoted for domestic cards.** The public pricing snippets do not publish a different international card rate, nor do they state plainly whether the 2% fee is returned to you when you refund a customer. If you sell cross-border or run high-refund categories, confirm both points inside your account terms before scaling spend.

A quick illustrative calculation: suppose you sell a **$1,200** item with a **$300 down payment** and **three monthly payments of $300**. Total paid by the customer is $1,200. At 2% on successful charges, Partial.ly's cut is **$24 across the whole plan** ($6 on each $300 charge as it clears), not a lump sum upfront. Stripe's processing fees come on top of that. If an installment fails and is never successfully collected, there is no successful transaction to charge that 2% against.

## What happens inside the Partial.ly checkout for a buyer

The flow is deliberately simple and works as an extra payment option alongside your normal checkout, other buy-now-pay-later services, and whatever else you already accept. You are not replacing your existing checkout; you are adding a way for someone to say yes without paying the full amount today.

1. **The widget or button appears on your product or cart page.** A customer can explore payment plan options right on the product page before choosing Partial.ly. You control which products show it.
2. **They choose terms within the limits you set.** Typical configurations let buyers pick a plan length (for example 3, 6, or 12 months), a payment frequency (weekly, bi-weekly, or monthly), and see their down payment and per-payment amounts before committing. You can also let them customize terms inside your guardrails, or lock the terms down yourself.
3. **They pay a down payment today.** Partial.ly collects that initial payment and sets up the installment schedule.
4. **The remaining payments are collected automatically.** Partial.ly charges the schedule on your terms. Automated reminders and retry handling on failed charges are part of the platform's collection toolkit, so you are not manually chasing invoices every week.
5. **Manual adjustments stay flexible.** You can process an already scheduled payment early, or run a custom payment of any amount, and the remaining schedule adjusts automatically.
6. **You know exactly when to ship.** For merchants using layaway-style fulfillment, you get a notification when the plan is complete (paid in full), so fulfillment is not a guessing game.

A concrete example from Partial.ly's own vintage/luxury demo: a $10,000 piece can be framed as roughly $192 per week over 12 months (depending on down payment and frequency). Whether or not that specific example fits your margins, it illustrates the core pitch — a high-ticket listing becomes approachable without you cutting the price.

There is one buyer-facing detail you must understand if you are a merchant, and skip straight to if you are a buyer: **Partial.ly is not the seller, and it does not issue refunds on the merchant's behalf.** Only the merchant who sold the plan can cancel it or process a refund. We will come back to why that matters in a moment.

## Five checkout and payment plan formats (and who each one fits)

Most reviews of Partial.ly stop at "you can split payments." That misses the most useful part of the product: there are five distinct checkout configurations, and picking the wrong one creates unnecessary support work.

| Checkout option | How the buyer builds the plan | Best fit | Concrete behavior worth knowing |
| --- | --- | --- | --- |
| **Dynamic Final Payment Date** | Picks a target completion date (appointment, event, service date) and a frequency — weekly, bi-weekly, or monthly. | Dental/healthcare procedures, weddings and events, travel, home improvement. | The system auto-generates a schedule that finishes **before** that fixed date. You can set a minimum down payment percentage. Final payment always lands before the service date. |
| **Layaway Widget** | Toggles preset installment counts of **3, 6, or 12**, picks a start date, sees each installment cost upfront. | Jewelry and luxury goods, electronics and appliances, furniture, custom or made-to-order items. | Automatic per-payment calculation and a clear cost breakdown. In the official example, a $1,200 item breaks into $200 payments over six installments. |
| **Split Payment Selector** | Picks an event/class date and weekly, bi-weekly, or monthly frequency; the balance is split evenly. | Tuition and course fees, gym/studio memberships, seasonal leagues and camps, subscription boxes. | Built for even splits rather than a custom curve. Official example: $900 across 8 bi-weekly payments of $112.50. Works with recurring or one-time services. |
| **Pre-Order Flexible Options** | Uses dropdowns for duration (**1–12 months**) and preferred payment day of the month, then previews the full schedule before checkout. | Product launches and crowdfunding, custom furniture/cabinetry, collectibles and limited editions, made-to-order fashion. | Shows every date and dollar amount before commitment, with configurable down payment rules. Cent-rounding is handled on the last installment (e.g., three payments of $166.67, $166.67, and $166.66 for a $500 balance). |
| **Fully Custom (API)** | Whatever schedule logic you build — custom fields, conditional logic, branded white-label flow. | Enterprise/B2B invoicing, marketplaces, usage-based SaaS, multi-vendor event ticketing. | Full REST API access (`POST /api/v1/payment_plan`), server-side plan creation and management, and **webhook notifications for events** so your own systems stay in sync. |

If you are unsure where to start, match the checkout to the *reason* the customer cannot pay in full today. A buyer who cannot afford a $1,200 watch all at once wants the Layaway Widget. A patient who must pay off a procedure before a surgery date wants Dynamic Final Payment Date. Giving both people the same generic 12-month slider creates confusion; giving each a purpose-built flow removes it.

[👉 Create your Partial.ly account and configure your first plan](https://partial.ly/?a=yY77u1)

## How to install the Partial.ly checkout on your store

There are two ways to put Partial.ly on a page: the **widget/button integration** managed from your merchant portal, or the **manual JavaScript checkout button** when you want tighter control over placement and data.

In the portal, button customization lives under **Settings → Integrations → [Your Platform] → Checkout Button**, where you can change the button text (such as "Pay in installments"), set a hex brand color, set a minimum order amount, and exclude specific products. Once installed, the "Pay with Partially" button (or your renamed label) opens a modal with your available plan options. Partially collects the down payment and sets up the schedule from there.

### Shopify

1. In Shopify Admin, go to **Online Store → Themes → Edit Code**.
2. Open **`theme.liquid`** under the Layout folder.
3. Find the closing `</body>` tag near the bottom and paste your Partially script on the line **directly above** it.
4. Save.

Get the script from **Settings → Integrations → Shopify → Checkout Button → Copy Script** in Partially.

The single most common mistake is pasting the script into a template or section file like `product-template.liquid` instead of `theme.liquid`. It must go in `theme.liquid` to load site-wide and behave predictably.

### WooCommerce

You do not install a manual script. Once the official Partially WooCommerce plugin is installed, activated, and your API key is entered, the checkout button is added automatically.

If the button does not show up, check three things in order:
- Is the plugin activated under **Plugins → Installed Plugins** in WordPress?
- Is your API key entered correctly under **Partially → Settings**?
- Does the product price meet the **minimum order amount** you configured? A $40 item will not display a plan button if your minimum is $100 — that is configuration working as intended, not a broken install.

### BigCommerce

1. Go to **Storefront → Script Manager** in BigCommerce Admin and click **Create a Script**.
2. Set the name to **Partially**, location to **Footer**, pages to **All pages**, and script type to **Script**.
3. Paste the script from **Settings → Integrations → BigCommerce → Copy Script** in Partially and save.

### Testing before you send traffic

Open a product page in a **private/incognito browser window** — cached pages can hide a newly installed script from you. Confirm the button renders, click it, and walk through the checkout to verify your offer terms appear. If nothing shows up, press **F12** and check the browser Console for JavaScript errors; pasting the script in the wrong template file is the culprit more often than anything else. BigCommerce's official app listing carries a single 1-star review, so do not rely on app-store star ratings to judge it — run your own test checkout and look at the actual flow.

## For developers: the manual checkout button and the options that matter

If you want to embed the button on a custom landing page, a non-standard cart, or your own HTML layout, Partially's checkout button is a small JavaScript snippet plus a configuration object. A minimal working setup looks like this:

html
<div id="partiallyCheckoutBtn"></div>
<script>
document.partiallyButtonConfig = {
    offer: '<your offer id>',
    amount: 500.99,
    currency: 'USD',
    renderSelector: '#partiallyCheckoutBtn',
    meta: {
        items: [
            {
                id: 123,
                name: 'Sample product',
                quantity: 1,
                price: 500.99,
                total: 500.99,
                sku: 'samplesku',
                image: 'https://example.com/image.jpg'
            }
        ]
    }
};
(function() {
 var script = document.createElement('script');
 script.type = 'text/javascript';
 script.src = 'https://partial.ly/js/partially-checkout-button.js';
 script.async = true;
 document.head.appendChild(script);
})();
</script>


Your `offer` ID comes from the integration tool for that offer in your Partially merchant portal. `amount` is the total plan amount, and `currency` defaults to USD or the offer's currency if omitted.

Beyond the basics, several config options save real development time:

- **`language`**: sets the checkout interface language to `de`, `en`, `es`, `fr`, `pt`, or `it` (default `en`). Useful for non-English storefronts without building a custom UI.
- **`quantitySelector`**: point it at your quantity input CSS selector on a product landing page and the plan amount adjusts automatically when quantity changes.
- **`noteSelector`**: if buyers enter special order notes, this syncs the note into the Partially order live — the customer does not have to submit a form first.
- **`customParams`**: forwards tracking parameters such as `_ga`, `gclid`, or UTM tags into checkout. If you run paid acquisition and care about attribution on installment plans, set this up from day one.
- **`attachSelector`**: attaches to your own HTML element and sets its `href` instead of rendering Partially's image button, so designers can use custom button markup.
- **`returnUrl` and `returnConfirmedUrl`**: control where "cancel checkout" and post-confirmation links take buyers back on your site. Use absolute URLs.
- **`customer.email`**: pre-fills the buyer's email so they type less.
- **Platform objects**: `shopifyCart`, `shopifyProduct`, and `shopifyVariant` populate `meta` automatically from Shopify data; `woocommerceProduct` does the same for WooCommerce, though you do not need it if you use the official WooCommerce plugin.

For full white-label or server-side logic — custom schedules, conditional fields, and automatic plan creation — skip the button config and use the REST API with webhooks (the "Fully Custom" option above).

## Refunds, cancellations, and the uncomfortable review scores

Here is what most affiliate reviews will not tell you, and you should know it before sending customers into this checkout.

On Trustpilot, Partial.ly's profile sits at **2.0 out of 5 from 13 reviews** (a very small sample, checked in December 2026). Read the complaints and a pattern stands out: many are buyers angry about refunds, merchant disputes, or feeling caught between Partial.ly and a store they bought from — alongside strong accusations of scams. That does not tell you Partial.ly itself is a scam. It tells you what happens when a buyer thinks they bought "financing from a lender" and discovers the merchant holds the refund keys.

Partial.ly's own customer FAQ is unambiguous:

- **Only the merchant** can cancel a payment plan or process a refund. Buyers are instructed to contact the merchant directly.
- Refunds only go back to **the original card that made the payment** — they cannot be rerouted to a different bank account or card. If the card expired or was canceled, the refund typically lands in the bank account linked to that card, depending on the bank's policy.
- Refunds take approximately **5–10 business days** to reach a bank account, and because each installment payment must be refunded individually, refunds may **not all arrive at the same time**. Buyers can check refund status in their login under **Other Payment Plans → Details → Refunds**.

If you are a merchant, this is an operational playbook item, not fine print. Put three sentences in your return policy and your post-purchase emails: *refunds are handled by our store, refunds return to the original card only, and multiple installments may clear on different days within 5–10 business days.* Most of those angry reviews come from a gap between what the buyer expects (a BNPL lender instantly reversing a balance) and how merchant-managed plans actually work. Closing that gap yourself protects your chargeback rate and your brand.

## How Partial.ly compares with standard buy now, pay later — and who should skip it

Fair comparison, no affiliate links attached:

Traditional BNPL providers (think Klarna, Afterpay, Affirm) act as third-party lenders or financing providers. They typically approve the buyer, often run eligibility checks or soft credit checks, pay you largely upfront, and take over the repayment relationship. If your top priority is getting 100% of the cash in the bank immediately with a lender absorbing repayment risk — and you are happy paying higher merchant fees for that service — a third-party BNPL provider is the more suitable tool.

Partial.ly is a different machine. **There are no third-party lenders and no credit checks.** You are letting your own customer pay you over time on terms you control, which brings three trade-offs:

**Choose Partial.ly when:**
- You sell **high-ticket, custom, pre-order, or dated-service items** where layaway, scheduled completion dates, or made-to-order timelines matter more than instant financing.
- You want to set your own down payment, term, and fees — and keep the customer relationship and plan terms inside your business.
- You want a predictable, usage-based cost structure with **no monthly subscription** to justify in slow months.
- You are comfortable with a buyer paying you over time rather than being paid the full balance upfront by a financing company. Because there is no lender buying the debt, you carry the exposure on unpaid balances if a customer stops paying.

**Skip it (or pair it with a lender BNPL) when:**
- You need the full sale proceeds upfront on every order.
- Your customers specifically want regulated credit or a lender covering missed payments.
- You cannot commit staff to handling cancellations and refunds directly, since Partial.ly will route those buyers right back to you.

For many stores, the sensible move is **both**: offer standard checkout and a BNPL lender for buyers who want instant credit, and offer Partial.ly alongside them for buyers who prefer flexible layaway-style terms without a credit check. Partial.ly is explicitly designed to run alongside your existing payment options.

## The bottom line

Partial.ly checkout earns its place when you want **control over terms, zero monthly overhead, and checkout formats built around real-world timing** — a surgery date, a class start date, a custom furniture build, a pre-order launch, or a classic layaway. At 2% per successful domestic card transaction plus Stripe's fees, you only pay Partial.ly when money actually comes in.

Go in with eyes open about the two catches: you — not Partial.ly — own every cancellation and refund, and you are extending payment time to buyers without a lender paying you upfront. If that fits how your business already operates, the lowest-risk next step is to create the free account, build one offer, and run a test checkout in an incognito window before putting the button in front of live traffic.

[👉 Sign up for Partial.ly free and try your first checkout plan](https://partial.ly/?a=yY77u1)
