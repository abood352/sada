<div align="center">

# صدى · Sada

**Event ticketing with a seat map, rotating-QR tickets and an organizer scanner**

[![Live app](https://img.shields.io/badge/Live%20app-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/projects/sada/) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `CSS Modules` · `Figma`

<img src="docs/cover.webp" alt="Sada screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**تذاكر فعاليات بخريطة مقاعد** · 2026

منصة تذاكر تعمل كاملة في المتصفح: 14 فعالية (حفلات، مباريات، مسرح، كوميديا، مهرجان) في أربعة أماكن بخرائط مقاعد مولّدة بالكود، حجز مؤقت 8 دقائق بعدّاد، أقسام للعائلات، مقعد مرافق لذوي الإعاقة، «أفضل المقاعد المتاحة» المتجاورة، وطابور افتراضي للفعاليات المزدحمة. تذاكر مسمّاة برمز QR متجدد، تحويل لصديق، واسترداد حتى 48 ساعة قبل الفعالية. ولوحة منظّم بخريطة إشغال حرارية وماسح بوابات.

**المشكلة:** بيع التذاكر في لحظة الإطلاق فوضى: مقاعد تُحجز لشخصين معاً، وتذاكر تُباع وتتسرب صورها، وعائلات لا تعرف أين تجلس، وبوابات لا تعرف إن كانت التذكرة صحيحة أو مستخدمة.

**الحل:** مخزون مقاعد يُحجز لثماني دقائق ولا يُباع مرتين، تذاكر باسم حاملها برمز يتجدد فلا ينفع تصويره، وطابور عادل للطلب العالي، وماسح للبوابات يقول فوراً هل التذكرة صالحة أم مستخدمة أم لبوابة أخرى.

### أبرز المزايا

- خريطة مقاعد من مستويين مع أقسام العائلات وألوان الأسعار
- حجز مؤقت 8 دقائق وأفضل مقاعد متجاورة وبدون خريطة لقارئات الشاشة
- طابور افتراضي للفعاليات المزدحمة
- تذاكر مسمّاة برمز QR يتجدد كل 30 ثانية وتحويل لصديق
- استرداد حتى 48 ساعة قبل الفعالية (رسوم الخدمة غير مستردة إلا عند الإلغاء)
- لوحة منظّم: مبيعات وخريطة إشغال وماسح بوابات
- عربي/إنجليزي، فاتح/داكن، والجوال أولاً

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:<port>/projects/sada/
npm run build      # type-check, build and prerender to dist/
```

Runs fully in the browser on a built-in mock server, so no backend is needed. `core/` holds the shared plumbing (service layer, auth, i18n, theme, router, formatters) used by all my portfolio apps.

## Technical notes

# صدى · Sada

Event ticketing for Saudi fans — browse concerts, football, comedy, theatre, family shows, esports, festivals and heritage nights
across four venues, pick your exact seats on a two-level seat map (or take the best available), hold them for 8 minutes, pay with
mada or Apple Pay, and get a ticket with a rotating QR you can transfer or refund — plus an organizer dashboard with live sales
and a gate scanner. Frontend-only with an in-browser mock API, deployed at `https://abdulhadi.review/projects/sada/`.
Arabic (RTL) first with English, light/dark, phone-first. The events, venues, fees and promo codes are fictional demo data.

```bash
npm run dev:sada        # from the repo root → http://localhost:5190/projects/sada/
npm run build           # from the repo root → dist/projects/sada/
```

**Try it:** sign in as the demo fan ريان الشهراني (`0551234567`, code `1234`). He has two seats for tonight's concert (a night of
Tarab at Al-Waha Theatre), a ticket a friend transferred to him, three seats in the family stand for next week's football match
(bought with `FAN25`, still refundable), a past show, and a ticket being sent to him that he can accept or decline. Open My tickets
to see the rotating QR (it changes every 30 seconds), transfer a ticket to a phone number, or refund an order (until 48 hours before
the start; the 5% service fee and its VAT are not refunded, except when the event is cancelled: then the full total is refunded at any time; refunds are all-or-nothing and only the buyer can refund). Finished events cannot be bought (`409 EVENT_PAST`). To buy, open an event, choose seats on the map or use Best available,
and finish within 8 minutes: the checkout adds a 5% service fee plus 15% VAT on the fee, and accepts the promo codes `SADA10` (10% off,
up to SAR 150, any event) and `FAN25` (SAR 25 off, football only). Family sections (the stadium's west stand, the festival's family
area) only sell to the Families option, and a wheelchair space must be booked with a companion seat (Best available with the accessible option picks at least 2 seats). The limits are 6 seats per order and 12 per person per event. The hot event, the **Nabd Al-Ufuq
2026 Tour** at Al-Ufuq Stadium, sells through a virtual queue: join it and wait for your turn (roughly 5 to 7 minutes in the demo), then you have
10 minutes to pick seats. A new phone number can sign up with a name. Then sign in as the organizer شركة موجة للفعاليات (Mawja Events,
`0500004444`, code `1234`): see sales and revenue for tonight's concert and the other events, pause or resume sales, watch the live
seat map fill with checked-in seats, and use the gate scanner to scan real tickets (valid, already used, wrong gate, wrong event,
expired QR, refunded, invalid; refunded and already-used tickets are reported before an expired QR) and see check-ins per gate.

Demo accounts: sign in with the phone number and the code shown on screen in mock mode (`1234`). The mock database re-seeds
itself when the day changes, so the demo always has an event tonight and a ticket for it; accounts and orders you create are kept.

## Screens

Routes (hash routing, `src/App.tsx`):

| Route | Screen |
| --- | --- |
| `/` | Home: tonight, featured and coming-soon events |
| `/events` | Search and filter events (city, category, date, price, status) |
| `/events/:slug` | Event details, price classes and availability |
| `/events/:slug/queue` | Virtual queue for hot on-sales |
| `/events/:slug/seats` | Seat map, best available and the hold |
| `/checkout/:holdId` | Holders, payment, promo code and the order total |
| `/orders/:id` | Order confirmation and refund |
| `/tickets`, `/tickets/:id` | My tickets and a ticket with its rotating QR and transfer |
| `/login` | Phone and one-time code sign-in |
| `/account` | Account |
| `/organizer`, `/organizer/event/:id`, `/organizer/:section` | Organizer dashboard: events, per-event stats and live seat map, gate scanner |

## Structure

```
src/             App.tsx · main.tsx · boot.ts · entry-server.tsx
  api/          types.ts · services.ts · venues.ts (4 venues, seat refs, geometry) · seats.ts (best available, orphan seats, companions) · pricing.ts (fee, VAT, promos, constants) · qr.ts (rotating QR) · catalog.ts (price classes, order lines) · bits.ts (sold-seat bitsets) · clock.ts · util.ts (Riyadh dates) — shared by UI and mock
  mock/         server.ts (auth, events, availability, best available, holds, queue, orders, refunds, transfers, organizer, scan, daily refreshDemo) · seed.ts (15 events, pre-sold seats, demo fan and organizer, relative dates) · none.ts (empty stand-in when VITE_USE_MOCK=false)
  state/        session (phone OTP) · checkout (booking draft) · guard (sign-in redirect) · store
  components/   Shell · Poster · EventCard · Timers (hold countdown, rings) · DevPanel · Icon · ui
  seatmap/      VenueOverview · SectionView (SVG seats, event delegation) · PanZoom · BestPanel · GaPanel · ListPicker (keyboard / screen-reader picker) · Tray · Legend · items
  lib/          fmt (dates, labels, errors) · event · card · hooks
  i18n/         ar · en
  pages/        Home · HomeSections · Events · Event · Queue · Seats · Checkout · Order · Tickets · Ticket · Auth · Account · NotFound · PageFallback · organizer/{Organizer, OrgEvents, OrgEvent, Scanner}
docs/           api-contract.md · database-schema.md · architecture.md
```

Switch to a real backend with `VITE_USE_MOCK=false` and `VITE_API_URL=…` (see `docs/architecture.md`).

---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
