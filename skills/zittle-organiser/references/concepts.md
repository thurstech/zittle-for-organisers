# Zittle concepts

How Zittle works, for explaining it to an organiser and choosing the right tool. Drawn from Zittle's docs; point the business to the page named in brackets for the full picture.

## Events, places, venues and packages

- **Event**: what guests book, such as _Wheel Throwing Workshop_. It has a title, an overview, a one-line highlight, 1–4 photos (the first is the cover), 1–4 category tags, an age range and optional FAQs. (_Create your first event_)
- **Place** (the dashboard's _Venues_ page): a physical location the business keeps once: name, address, city, a Google Maps link, and an optional description and image for its page on the website. Editing a place changes it for every event there. (_Run events at more venues_)
- **Venue of an event**: an event running at one place, with its own contact number and packages. The contact number is the business phone number or a number verified on WhatsApp with `add-contact-phone` (up to 20, Indian numbers only for now). One event can run at many places, even in different cities; guests pick a city on the website. (_Add a venue_)
- **Package**: a ticket guests can buy at a venue, such as _Single seat_ ₹1,800 or _Couple_ ₹3,400. Each has a price, an optional discount (0–100%), an optional deposit, and a number of tickets. Every venue has at least one. (_Add ticket packages_)
- **Ticket type** (the dashboard's _saved packages_): a package saved once, with its name and how many people one ticket admits, and picked on every venue that sells it. Prices are set per venue. Bulk price changes find packages by their ticket type, so a package not linked to one is left out of them. A ticket type can't be edited or deleted. (_Reuse saved packages_)
- **How seats are counted** (fixed per venue when it is added):
  - **Per package**: each package has its own number of tickets per session.
  - **Per session** (_Shared across packages_): one seat total per session, set when sessions are added; each ticket uses as many seats as its ticket type admits (a _Couple_ uses 2).

## Sessions

- A **session** (the dashboard's _slot_) is a date and time guests book. One-off sessions, or a **repeating schedule** (daily, weekly or monthly, for up to 12 months). Once a repeating schedule is added, its dates and times can't be edited, only its prices and seats. (_Add dates and times_)
- Bulk changes add sessions, change prices or seats, pause and resume, or set the venues' contact number, across many events, venues and dates at once; one change creates or edits at most 20,000 sessions or dates, and one over 2,000 runs in the background for a minute or two. (_Change dates and prices in bulk_)
- **Pause** stops new bookings (some dates, or a venue as a whole); guests who booked keep their places, and it can be resumed. A repeating schedule paused as a whole pauses every one of its dates. The Products page's **Sessions** view says why each session is paused (**Venue paused**, **Series paused**, **Date paused**, **Session paused**); its **Events** view labels venues (**Paused**, **Series paused**, **3 dates paused**) and **Paused only** lists just those. **Cancel** calls a session off and refunds every guest: dashboard only. (_Pause or cancel a session_)

## Money

- **Platform fee**, on every online booking, on what the guest pays online (after discounts and coupons): 5% for Indian phone numbers (3% convenience + 2% transaction), 7% for others. By default guests pay it on top of the ticket price and the business keeps the full price. The business can choose to pay part or all of it instead (dashboard). Offline tickets have no fee. (_Payments, fees and payouts_)
- **Deposit** (_partial payment_): part of the price paid online to book, as a fixed amount (less than the price after discount) or a percentage (under 100%); the rest is paid at the venue. The fee applies only to the deposit.
- **Payouts**: weekly. Every Monday, Zittle pays out the online payments received up to the previous Sunday to the business's bank account. Money paid at the venue never goes through payouts.
- **Held money**: online payments made while the business has no Zittle plan are held, not paid out, until it pays for that time (a Monthly plan per month, or Quarterly). If a month is left unpaid, Zittle takes a Monthly plan from the held money at the month's end and pays out the rest. Paying is dashboard only.
- **Coupons**: a code for a fixed amount or a percentage off (with an optional maximum), with an expiry, and optional limits: one event, a minimum order, a number of uses. Checkout shows "Have a coupon code?" only while a coupon is live. Each live coupon has a link (`list-coupons`) that applies it for the guest; the business can offer the box only to guests who opened a link (`set-coupon-box`), but a typed code always works, so that suits codes shared only as links, not on posters. (_Create coupons_)

## Guest cancellations

Whether guests can cancel their own bookings is set in the cancellation rules: up to how many hours before the start, and the charge. (_Add your policies_)

- **No charge** (`platform_fee_kept`): the guest gets back the ticket price they paid online; the platform fee they paid isn't refunded.
- **Full refund** (`full_refund`): everything, fee included; the business covers the fee from its payouts.
- **Keep your part of the fee** (`whole_platform_fee_kept`): if the business pays part of the fee, the guest doesn't get that part back either. Same as no charge when guests pay the whole fee.
- **A percentage by notice** (`percent`): up to 3 tiers of hours before the start and a share of the ticket price, such as 0% at 72+ hours, 25% from 24 hours, 50% with less notice. The fee isn't refunded either.

Only bookings paid online can be cancelled by guests. When the business cancels a booking or a session, it chooses the refund instead (dashboard).

## Website

- The website address is the business's name on Zittle's own domain, set once with the business details and never changed. A custom domain of the business's own is set up by the Zittle team. (_Add your business details_)
- **Title** (the main heading), **description** (up to 500 characters), **landing images** (up to 5), **logo** (also the browser and home-screen icon, so square looks best), **colours** (primary and secondary, and the text colour on each: keep it readable. The website uses a darker shade of a light primary for links, labels and prices, and shows black or white in place of a text colour under 3:1 contrast), and the home page button's text. (_Set up your website_)
- **Categories**, each with an image: the groups events are tagged with. **Sections** group categories under headings on the home page: categories not placed in another section show in the first one, and a category is in at most one section.
- **About** sections (a title, a description, up to 4 images), **FAQs**, and **social links** (Instagram, Facebook, YouTube, LinkedIn, WhatsApp, Google Business).
- **Policies**: terms and conditions, privacy, and cancellation pages, each starting as Zittle's starter text for the business to review. The cancellation page follows the cancellation rules for as long as it holds the starter text; once the business writes its own, it must keep it in step with the rules itself. (_Add your policies_)
- **GST**: an optional GST certificate PDF, approved by the Zittle team.
