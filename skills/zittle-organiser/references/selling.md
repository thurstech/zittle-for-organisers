# Pages that sell

How to write and dress a Zittle website and its events so they get found and booked. Draft from what the business tells you, show it, and save only after they agree. Every claim on a page must be true for this business: never invent reviews, numbers, awards or inclusions. The longer versions of this advice are posts on the Zittle blog, named in brackets; point the business to them.

## What search engines and link previews read

- **Home page**: its title is the website **title**, its description in search results is the website **description** (roughly the first 150 characters show), and a shared link shows the first **landing image**.
- **Event page**: its title is _event title – venue – city_, its description is the event's **overview** (again, the first 150 or so characters show; a city's page starts it with _event in city:_), and a shared link shows the event's first **photo**.
- **An event's web address comes from its title** when `create-event` or `duplicate-event` makes it, and the connector can't change it. Get the title right before creating.
- **Place pages**: each place's description and image from `save-place`.
- **Reviews** feed the star rating search engines can show next to the business.
- Every storefront has a sitemap: `/sitemap.xml` on its website address.

## Words guests search for

Pages get found for the words guests type, not for how many keywords they hold. Before drafting a title, overview or website description, ask how guests describe what the business runs, then pick **one main phrase per event** from the kinds below:

- **Activity + place**: _pottery class Madhapur_, _baking workshop Hyderabad_. The page title already ends with the venue and city, so the activity words are what the title has to supply.
- **Occasion**: _date night ideas_, _things to do this weekend_, _kids activities in summer_, _team outing_, _birthday party activity_. Use one where the event really suits it, in the overview or an FAQ.
- **Level and format**: _for beginners_, _one-day_, _weekend_, _kids (ages 8–12)_.

Put the main phrase in the title, in the first line of the overview and in one FAQ answer, worded naturally. Never repeat it in sentence after sentence, list other cities or areas the business doesn't serve, or add words for things the event doesn't offer: search engines demote stuffed pages, and guests who land on the wrong thing don't book. Two events from one business shouldn't share a main phrase, or they compete with each other; tell them apart by level, age or format. Unless this assistant also has a keyword or search tool connected (Google Search Console, an SEO tool), you have no search-volume data: offer these as likely searches, not as figures. With one, prefer the searches it shows the business's pages already appear for, then phrases with real local volume.

## Event titles

Say what guests do and who it's for, in a few words. Clever names can come later (_How to write a workshop description that sells_).

- **Vague:** _Earth & Fire Experience_. **Clear:** _Wheel Throwing Workshop for Beginners_.
- Put the level, age group or format in the title when the business runs more than one version: _Kids Pottery Camp (Ages 8–12)_, _Couples Pottery Date Night_.
- Use the words guests search for (pottery class, wheel throwing, glaze painting), not only the studio's own names for things. The venue and city are added to the page title already; don't repeat them.

## Overview (up to 2,000 characters)

The first two lines matter most: they are the search snippet and what most visitors read. Lead with what guests do and what they take home, then follow this shape (_How to write a workshop description that sells_):

> **[What you'll do], [for whom]**
>
> [Two lines: what guests do and what they take home.]
>
> **Who it's for:** [experience level, age, group size]
>
> **What's included:** [materials, food, take-home items]
>
> **Good to know:** [duration, what to wear, where to arrive, cancellation in one line]

Write like the owner talks: short sentences, plain words, _you'll_ rather than _participants will_. Ask the business for anything you don't know (duration, what's included, what to bring) rather than guessing.

## Highlight and FAQs

- **Highlight** (up to 500 characters, shown on the event's card): one or two lines with the best part, such as _Make your own mug on the wheel. Clay, glazing and firing included._
- **FAQs**: the practical questions that otherwise stop a booking: experience needed, what to wear, how long it lasts, parking or metro, when pieces are ready, age limits, what if they're late. Three to six real ones beat ten generic ones.

## The website

- **Title**: the business's name. **Description** (up to 500 characters): what the business offers, where, and for whom, in the first sentence, such as _Hands-on pottery workshops in Madhapur, Hyderabad: wheel throwing, glaze painting and kids' classes._
- **Categories** and **sections**: name them as guests would (_Pottery classes_, _Kids' workshops_), since they are headings on the home page. One category per kind of event.
- **About**: who runs it, since when, what makes a session there good, with photos of the space and the people. This is where trust comes from.
- **Website FAQs**: questions about the business as a whole (gift vouchers, private group bookings, parking, accessibility).
- **Template**: V1 (the default) or V2, which adds a stats band and a WhatsApp chat button to the home page. The business can switch either way at any time, and its content carries over; on V2, set `stats` too.
- **Stats** (Template V2 only; V1 never shows them): real figures only, such as years teaching, guests taught or pieces fired. Give each default as the number alone (120, 4.8): the website adds the + after the counts and the ★ after the rating. Live counts (`showDynamicStats`) count bookings on Zittle, so leave them off for a new business until the numbers are worth showing.
- **Social links**: Instagram, WhatsApp and the Google Business Profile at least. A profile on Google Maps is free and sends bookings (_How to get your workshop on Google Maps_).

## Photos and look

- **Real photos of real sessions**: hands at work, finished pieces, the room, guests enjoying it. Stock photos make a page feel like an ad. The first photo of an event is its cover and its link preview: use the most striking one.
- **Event photos**: up to 4. **Landing images**: up to 5, wide (landscape) photos that read at a glance, since the title sits on top of them. **Logo**: square works best, as it is also the browser and home-screen icon.
- **Alt text**: a sentence on what each photo shows, such as _Two guests glazing bowls at the wheel_, read out by screen readers and used by search engines for image results. The business can type it under each photo in the upload area. You can't see the photos, so ask the business what a photo shows before writing alt text for it; never guess from the file name. Save it with `altTexts` (`create-event`, `set-event-photos`, `update-website`) or `imageAltText` (`save-place`). `manage-event-photos` and `get-website` return what each image has.
- You can't see the website. After a visual change, ask the business to open the storefront on their phone and tell you what looks off.

## Colours

The website has four, set with `update-website` `colors`. Where each shows:

| Colour        | Where guests see it                                                                                               |
| ------------- | ----------------------------------------------------------------------------------------------------------------- |
| `primary`     | Buttons (Book Now), selected choices, the header and footer, and also the text colour of links, labels and prices |
| `onPrimary`   | Text and icons on the primary colour (white when unset)                                                           |
| `secondary`   | Template V2's hero band, stats card and reviews card, and some secondary buttons                                  |
| `onSecondary` | Text on the secondary colour (white when unset)                                                                   |

The website keeps text readable by itself, without changing what is saved. Where the primary colour is too light to read as text on a white page, links, labels and prices use a darker shade of it (buttons keep the colour as chosen). Where a text colour is under 3:1 against the colour behind it, the website shows black or white instead.

How to choose:

1. **Primary from the brand**: the main colour of the logo, the studio's signage or its Instagram. A mid-to-dark shade looks most consistent, as links then match the buttons (terracotta rather than peach, forest green rather than mint). A pastel or bright yellow, lime or light pink works for buttons, but say that links and prices will look noticeably darker (a lime reads as olive).
2. **onPrimary**: white on a mid or dark primary; near-black (`#171717`) on a light one.
3. **Secondary**: a dark, calm colour that lets white text stand out, such as a deep shade of the primary's hue, charcoal (`#1F2937`) or navy. Avoid a second loud colour competing with the buttons.
4. **onSecondary**: white on a dark secondary.
5. **Check the result**: `get-website` and `update-website` return `colorWarnings` where a colour is hard to read as chosen (under 4.5:1, the international accessibility standard), each saying what the website shows. Explain it in plain words ("the gold is too pale to read as text, so your prices show in a darker gold"). A text colour the website keeps but says may be hard to read (3:1 to 4.5:1) is worth fixing: offer a darker or lighter shade. Where the website already shows something readable, offer a better colour, and keep the business's own if they prefer it.
6. **Don't** use pure neon colours, or make primary and secondary the same colour, or near enough that buttons disappear into the hero band.

If the business has no brand colours yet, offer two or three palettes that suit what they do (warm earth tones for pottery, deep greens for wellness, a bold jewel tone for dance), each passing the checks above, and let them pick.

## Bookings come from a full calendar

- **An event with nothing to book gets no bookings.** Keep sessions at least 8 weeks ahead. For a regular class, add a repeating schedule for the season at once (_Running a weekly workshop without the admin_). `check-launch-readiness` shows each event's sessions in the next 4 weeks and the 4 after.
- **Packages**: offer the ways people come (single, couple, group of four) rather than one flat price (_How to price a workshop_).
- **Coupons**: a first-booking or early-bird coupon with a real deadline helps a new event fill (_Early-bird pricing for workshops: does it work?_). Offer it; create it only after a yes.
- **Deposits and a clear cancellation policy** cut no-shows (_How to reduce no-shows at your workshops_, _Should you take a deposit for your workshop?_).
- **Reviews**: ask guests the same day, while it's fresh (_How to get more reviews for your workshops_).

## After launch: where guests come from

The connector can't post or message for the business. Give them the storefront and event links and point them to:

- **Instagram** bio, posts and stories, with the link everywhere (_How to sell event tickets on Instagram_).
- **WhatsApp** groups, broadcast lists and Status (_How to promote a workshop on WhatsApp_; message templates in _WhatsApp and Instagram templates to announce your workshop_).
- **Google**: the Google Business Profile with the website link, and Google Search Console with the sitemap above submitted, so new events are found sooner.
- **Campaign links** (dashboard) to see which posts bring bookings.
- **Google Analytics and Meta Pixel** (dashboard, **Integrations**): the business's own GA4 Measurement ID and Pixel ID. The website then sends them each visit, `view_item`, `add_to_cart`, `begin_checkout` and `purchase` (Pixel: `InitiateCheckout` and `Purchase`), so they can see which events are found and where guests stop. A Pixel is also what lets Instagram and Facebook ads find people likely to book. Suggest both early: numbers only start from the day they're connected.
