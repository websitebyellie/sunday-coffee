# Sunday Coffee: Landing Page Brief

Concept brand, December 2026

## 1. Brand overview

- **Name:** Sunday Coffee
- **Concept:** A neighborhood café built for slow mornings, quiet work and long talks
- **Tagline:** Stay for one more hour.
- **Offer:** Specialty espresso, manual brew, fresh pastries, bookable tables
- **Price feel:** Affordable premium, $3 to $7
- **Story:** Most cafés rush you out. Sunday Coffee was made for people who want to sit, breathe and stay a while.

## 2. Audience

| Who | Needs | Worry |
| --- | --- | --- |
| Remote workers, 22 to 35 | Wi-Fi, power outlets, calm | "Will I find a seat?" |
| Friends and couples | Cozy spot, good photos | "Is it too loud?" |
| Coffee lovers | Quality beans, manual brew | "Is it just sweet drinks?" |

## 3. Page goal

- **Primary action:** Reserve a table
- **Secondary action:** View the menu
- **Success metric:** Completed reservation forms

## 4. Voice

Warm, calm and short. Talk like a friendly barista. No buzzwords.

- Yes: "Your table is waiting."
- No: "Experience our premium coffee solutions."

## 5. Visual identity

| Role | Color | Hex |
| --- | --- | --- |
| Background | Oat cream | #F6EFE4 |
| Text | Espresso | #2B1D16 |
| Button | Terracotta, white text | #B4532A |
| Accent, decoration only | Sage | #7C8B6F |
| Cards | Warm white | #FFFBF5 |

- **Headings:** Fraunces
- **Body:** DM Sans
- **Shapes:** 16px card radius, pill buttons, one arch shape on the hero image
- **Photos:** Morning window light, hands holding cups, wood texture, real steam

## 6. Page structure and copy

### Navbar

Logo, Menu, Our Story, Visit, button **Reserve a table**

### Hero

- **Headline:** Stay for one more hour.
- **Subheadline:** Slow coffee, soft light and a seat that is yours. Come work, talk or do nothing.
- **Buttons:** Reserve a table / See the menu
- **Visual:** Large arched photo of a latte beside a window

### Why stay (3 cards)

- **Room to breathe:** Wide tables and no rush.
- **Work friendly:** Fast Wi-Fi and an outlet at every seat.
- **Beans with a name:** Single origin, roasted every week.

### Signature menu

| Item | Description | Price |
| --- | --- | --- |
| Sunday Latte | Espresso, oat milk, brown sugar | $5 |
| Slow Pour | Hand brewed single origin | $6 |
| Salted Cloud | Cold brew with sea salt cream | $5.50 |
| Butter Croissant | Baked every morning | $4 |

### Our story

**Headline:** Made for people who linger.

**Body:** We started Sunday Coffee because good conversations should not end when the cup is empty. So we built a place where staying is the point.

### Gallery

Six photos: counter, pour over, pastry, work corner, two friends, storefront.

### Testimonials

Three card placeholders, each marked "Sample review". Replace with real reviews before any commercial use.

### Reservation form

**Headline:** Your table is waiting.

| Field | Type | Rule |
| --- | --- | --- |
| Name | Text | Required |
| Email | Email | Required, valid format |
| Date | Date | No past dates |
| Time | Select | 07:00 to 20:00 |
| Guests | Number | 1 to 8 |
| Note | Textarea | Optional |

- **Button:** Save my seat
- **Error:** "Please check this field."
- **Success:** "Done. See you soon, [name]." In this demo, no data is sent.

### FAQ

- **Can I work here all day?** Yes. We only ask for one order every few hours.
- **Do you have non-dairy milk?** Oat, soy and almond.
- **Can I walk in?** Always. Booking just saves your spot.

### Visit and footer

- **Address:** 24 Maple Lane (sample)
- **Hours:** Daily, 07:00 to 21:00
- **Links:** Instagram, map, email
- **Closing line:** The kettle is on.

## 7. Interactions

- Sticky navbar that gains a soft shadow on scroll
- Sections fade up once, respecting reduced motion settings
- Buttons lift 2px on hover, with a visible focus state
- Menu filter: Coffee, Cold, Pastry
- FAQ accordion
- Inline form validation

## 8. Build requirements

- HTML, CSS and vanilla JavaScript
- Mobile first: 375px, 768px and 1200px
- Semantic tags, alt text and labelled inputs
- Compressed WebP images, lazy loaded below the hero

## 9. Definition of done

- Visitor understands the café within 5 seconds
- Reserve button is reachable from the first screen
- Form works, including error and success states
- No horizontal scroll on mobile
