# DormDeport Mobile App Prototype (High-Fidelity)

## Information Architecture (Bottom Tab Navigation + Key Sections)
- **Home**
  - Discovery feed (Buy/Sell/Donate/Storage)
  - University filter chip + distance slider
  - Seasonal banners (Move-in / Move-out)
- **Marketplace**
  - Search + filters
  - Categories (Electronics, Furniture, Kitchen, Books, Sports, Misc.)
  - Item detail
  - Chat + offers
- **Storage**
  - Request storage
  - Host listings
  - Bids/acceptance
  - Check-in/out with QR
- **Messages**
  - Chat threads
  - Offers and payment status
  - Safety banners
- **Profile**
  - Verification status
  - Listings (Sell/Donate/Storage host)
  - Wallet & escrow
  - Ratings
  - Settings & safety

---

## User Flows (Step-by-Step Screens)

### 1) Onboarding & Verification
1. **Welcome**
   - Value props + “Continue with university email”.
2. **Email OTP**
   - Enter university email → send OTP → enter code.
3. **Verification Status**
   - Success state + optional **Student ID badge upload**.
4. **Profile Basics**
   - Name, university, dorm/area, language.

### 2) Buying an Item
1. **Home / Marketplace** (search + filter by university and distance)
2. **Results** (cards + distance + verified badges)
3. **Item Detail** (photos, seller rating, pickup location)
4. **Chat** (protected contact warning, make offer)
5. **Offer & Escrow** (price, escrow protection banner)
6. **Pay In-App** (card/PayMe/Alipay HK)
7. **Meetup Confirmation** (location + time)
8. **Handover Confirm** (buyer confirms receipt)
9. **Rate Seller**

### 3) Selling an Item
1. **Create Listing**
2. **Add Photos** (photo guidance)
3. **Item Details** (condition, price, price guidance)
4. **Publish**
5. **Chat & Offer**
6. **Escrow Accepted**
7. **Meetup Confirmed**
8. **Handover Confirm** (buyer confirms)
9. **Payout** (wallet transfer)

### 4) Donating
1. **Create Donation Listing** (free)
2. **Pickup Scheduling**
3. **Handover Confirm**
4. **Thank You / Rate**

### 5) Storage Request (Peer Storage)
1. **Post Storage Request** (item, duration, size, value bracket, location)
2. **Host Bids** (price/day, dorm proximity)
3. **Accept Host** (escrow + policy)
4. **QR Check-In** (host scans + photos)
5. **Countdown** (remaining days + extension option)
6. **QR Check-Out** (photos + return)
7. **Payout**
8. **Ratings**

---

## Screen List (12–18 Screens)

> Total: **16 screens**

### 1) Welcome
- **Layout**: Logo, hero illustration, value props (Buy, Sell, Donate, Store), “Get started”.
- **Primary CTA**: Continue with university email.
- **Secondary CTA**: Explore as guest.
- **Microcopy**: “Verified students only. Safer campus handovers.”

### 2) Email OTP
- **Layout**: Header, email field, OTP input, resend link.
- **Primary CTA**: Verify email.
- **Secondary CTA**: Change email.
- **Microcopy**: “We only accept .edu.hk and approved partner domains.”

### 3) Verification Status
- **Layout**: Success card, optional ID badge upload, progress bar.
- **Primary CTA**: Continue.
- **Secondary CTA**: Upload student ID (optional).
- **Microcopy**: “ID badge boosts trust and visibility.”

### 4) Home (Discovery)
- **Layout**: Header with location + university, search bar, filter chips, feed cards.
- **Primary CTA**: Search.
- **Secondary CTA**: Filter.
- **Microcopy**: “Only protected if paid in-app.” (banner)

### 5) Marketplace Results
- **Layout**: Results list, sort, distance slider, university filter.
- **Primary CTA**: View item.
- **Secondary CTA**: Save search.
- **Microcopy**: “Showing verified sellers near HKU.”

### 6) Item Detail
- **Layout**: Image carousel, price, condition, seller profile, pickup map.
- **Primary CTA**: Chat / Make offer.
- **Secondary CTA**: Save.
- **Microcopy**: “Pay in-app for escrow protection.”

### 7) Chat & Offer
- **Layout**: Chat thread, offer module, safety warning banner.
- **Primary CTA**: Send offer.
- **Secondary CTA**: Report user.
- **Microcopy**: “Do not share phone numbers before escrow.”

### 8) Offer & Escrow
- **Layout**: Price, fees, delivery/meetup notes, escrow badge.
- **Primary CTA**: Pay in-app.
- **Secondary CTA**: Edit offer.
- **Microcopy**: “Funds held until you confirm handover.”

### 9) Meetup Confirmation
- **Layout**: Time + location, map, confirm button, chat.
- **Primary CTA**: Confirm meetup.
- **Secondary CTA**: Propose new time.
- **Microcopy**: “Meet in a public campus area.”

### 10) Handover Confirm & Rate
- **Layout**: Confirm receipt, star rating, optional tip.
- **Primary CTA**: Confirm handover.
- **Secondary CTA**: Report an issue.
- **Microcopy**: “Confirming releases escrow.”

### 11) Create Listing
- **Layout**: Stepper, photo upload, category.
- **Primary CTA**: Next.
- **Secondary CTA**: Save draft.
- **Microcopy**: “Clear photos sell 2× faster.”

### 12) Item Details & Price Guidance
- **Layout**: Condition picker, price field, recommended range.
- **Primary CTA**: Publish.
- **Secondary CTA**: Preview.
- **Microcopy**: “Suggested price based on recent campus sales.”

### 13) Donation Listing & Pickup
- **Layout**: “Free” toggle, pickup slots, preferred location.
- **Primary CTA**: List donation.
- **Secondary CTA**: Message before pickup.
- **Microcopy**: “Donations are for verified students only.”

### 14) Storage Request
- **Layout**: Item details, duration, size, value bracket, location selector.
- **Primary CTA**: Post request.
- **Secondary CTA**: Save draft.
- **Microcopy**: “No warehouse. Hosts are students.”

### 15) Host Bids & Acceptance
- **Layout**: Host cards with ratings, price/day, dorm distance.
- **Primary CTA**: Accept host.
- **Secondary CTA**: Message host.
- **Microcopy**: “Pay in-app for protection.”

### 16) Storage Check-In/Out (QR)
- **Layout**: QR scanner, photo capture, condition checklist, countdown timer.
- **Primary CTA**: Complete check-in/out.
- **Secondary CTA**: Report issue.
- **Microcopy**: “Photos are required for escrow release.”

---

## Design System

### Style
- **Minimal, modern, student-friendly**
- Clean spacing, large touch targets, friendly rounded corners

### Colours (British English spelling)
- **Primary**: Dorm Green `#2E7D32`
- **Secondary**: Deep Teal `#0F4C5C`
- **Accent**: Sun Yellow `#F4B400`
- **Background**: Mist `#F7F9FB`
- **Surface**: White `#FFFFFF`
- **Text**: Charcoal `#1E1E1E`
- **Success**: `#2E7D32`
- **Warning**: `#F59E0B`
- **Error**: `#D32F2F`

### Typography
- **Primary**: Inter (or SF Pro on iOS)
- **H1**: 28/34, Semibold
- **H2**: 22/28, Semibold
- **Body**: 16/24, Regular
- **Caption**: 12/16, Medium

### Components
- **Buttons**: Primary (filled), Secondary (outline), Tertiary (text)
- **Chips**: Filter chips with icons (distance, university)
- **Cards**: Item, host, offer
- **Badges**: Verified, Escrow Protected
- **Inputs**: Floating labels, inline validation
- **Banner**: Safety/escrow warnings
- **Stepper**: Listing progress
- **Map Preview**: Static card

### Icons
- Line icons (Feather/Material): Search, Filter, Chat, Shield, QR, Location, Calendar, Camera, Report.

### Accessibility Notes
- Minimum 4.5:1 contrast for body text
- Large text option for headings and CTAs
- Tap targets ≥ 44px
- Avoid colour-only state indicators

---

## Safety & Compliance UI

### Contact Blocking Warning
- Banner in chat: “Contact details are hidden until payment is in-app.”

### Escrow Protection Banner
- “Only protected if paid in-app.” (Home, Item Detail, Offer)

### Report / Block / Dispute Screens
- **Report User**: reason list, attach evidence, submit
- **Block User**: confirm modal + undo timer
- **Dispute**: escrow status, issue type, photo evidence, timeline

---

## Figma-Ready Structure

### Frames
- **iPhone 14 Pro** (390×844) or Android equivalent
- 16 frames for the screen list above

### Auto-Layout Suggestions
- **Page**: Vertical auto-layout, 24px horizontal padding, 16px vertical spacing
- **Header**: H-stack: Back, Title, Actions
- **Cards**: Vertical stack with 12px gaps
- **Buttons**: Full-width, 48px height

### Component Names (suggested)
- `Button/Primary`, `Button/Secondary`, `Button/Text`
- `Card/Item`, `Card/Host`, `Card/Offer`
- `Badge/Verified`, `Badge/Escrow`
- `Chip/Filter`, `Chip/Distance`
- `Input/Text`, `Input/OTP`, `Input/Price`
- `Banner/Safety`, `Banner/Escrow`
- `Modal/Report`, `Modal/Block`
- `Stepper/Listing`
- `Map/Preview`
- `QR/Scanner`
