# Kazkazh — Product Requirements Document

**Product:** Kazkazh (كزكزة) — flower and gift delivery for Jordan, expanding to the Gulf and the wider Middle East.
**Live app:** https://fabughali.github.io/kazkazh/ · **Repository:** https://github.com/fabughali/kazkazh
**Status:** demo release (sample data) · **Date:** 2026-11-22

## 1. Vision
Make sending flowers in Jordan as easy and trustworthy as the best international flower stores: beautiful
catalog, honest photos, delivery to every city, and help that answers in seconds — in Arabic and English.

## 2. Users and apps
| User | App | Core jobs |
|---|---|---|
| Guest / client | Storefront (web = website, phone/tablet = app) | Browse, choose city, order, pay, track, approve the bouquet photo, chat, manage account |
| Florist shop | Florist portal `/vendor/` | Receive orders, prepare, upload photo, mark ready, see earnings |
| Courier / delivery partner | Driver app `/driver/` (+ partner API) | Accept jobs, pick up, deliver with proof photo |
| Support | Staff portal `/admin/` | Live chat, tickets, address confirmations, refunds, re-assignments |
| Marketing | Staff portal | Campaigns, banners, occasion reminders, promo codes, content, reviews — AI drafts with human approval |
| Owner / admin | Staff portal | Everything configurable: cities, fees, settings, integrations, AI switches, audit — two-step sign-in |

## 3. Functional requirements
**Storefront**
- Two-row website header (links, language, order status, account; gradient bar with catalog menu, search, city, phone, favourites, bag); app layout on phone/tablet with bottom navigation.
- Delivery city picker (popular + other cities, search); prices, delivery fees, phone number and page titles follow the chosen city; city links such as `/irbid`.
- Home: benefits, hero slider, deals of the day with countdown, category chips, filters, product rails, reviews.
- Catalog: sections with counts, filters (price, sale, flowers, colour, occasion, recipient, type), sort, "show more", search.
- Product page: gallery, sizes or stem counts, delivery date, order / buy in one click / favourite, information accordions, add-ons, recommendations, recently viewed.
- Cart with free card and greeting templates, add-ons, bonus preview; checkout with sender, recipient call options (clarify address and time / surprise / clarify address / clarify time), date and time window, address, substitution rules, photo before delivery, promo code and bonuses.
- Post-purchase address confirmation with the recipient and an extra-payment link when delivery costs more.
- Order tracking (created → paid → assembly → on the way → received), photo approval, repeat and rate.
- Personal account: profile, orders, notifications, events calendar, bonuses, partner cards, favourites, referral code, promo codes.
- Information pages, help centre (clients / partners), 404 page, newsletter.
- Live chat: AI assistant first, "talk to a person" and automatic hand-over to staff.

**Operations**
- Orders are offered to nearby partner shops and assigned automatically; unprepared orders are re-issued; ready orders are offered to couriers (app or partner API).
- Staff portal sections for orders, shops, cities and fees, dispatch, delivery partners, support, live chat, address confirmations, marketing, settings, integrations, AI controls and audit log.
- AI on/off and mode per service (chat, address calls, marketing drafts/autopilot, reminders, review replies, photo check, late-order watcher, refunds), with human approval paths.

## 4. Non-functional requirements
- English and Arabic with full right-to-left layout (all horizontal arrows mirror).
- Responsive: website ≥ 1024 px, tablet rail 600–1024 px, phone app < 600 px; 44 px touch targets; 4.5:1 contrast; reduced motion respected.
- Security: row-level security on every table, staff two-step sign-in, secrets only in the vault, no credentials in apps.
- Everything configurable by admins; no business values hard-coded.
- Quality: automated tests for apps, database rules and server functions.

## 5. Out of scope for this release / next steps
- Connecting the live backend (database, payments gateway, AI key, SMS/WhatsApp provider).
- Live map picker, chat attachments, AI refunds, and the remaining AI services behind their switches.
- Gulf markets and additional currencies.
