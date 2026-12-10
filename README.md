# Cotswold Construction — Paid Media Funnel

Cold-traffic Meta Ads funnel for **Cotswold Construction & Development Ltd**: high-end
refurbishments and extensions (average project around £1 million) across Gloucestershire, the
Cotswolds and Bristol. Vanilla HTML, CSS and JS. No framework, no build step.

## File tree

```
/
  vercel.json        Rewrites / → /landing.html
  landing.html       Landing page: hero, GHL form, sales copy, project photos
  thank-you.html     Confirmation: expect a call and a text (conversion event lives here)
  privacy.html       Privacy policy placeholder
  terms.html         Terms of service placeholder
  styles.css         All styling (mobile-first)
  script.js          UTM capture/carry, GHL hidden-field feed, sticky CTA, FAQ accordion
  assets/img/        Project photos (compressed, multiple widths for the CW66 set)
```

## Funnel flow

`landing.html` → GHL form (redirects qualified leads) → `thank-you.html`

## Before launch — manual steps

1. **GHL form embed.** Installed directly under the hero (form u5XkRTVVmiGI0Ya3pJrg, "Cotswolds Form",
   data-height 721).
2. **GHL hidden fields.** Add Hidden fields with Query Keys `utm_source`, `utm_medium`,
   `utm_campaign`, `utm_content`, `utm_term`, `fbclid`, `gclid`, `ttclid`, `msclkid`.
   `script.js` appends stored values to the iframe src, so GHL fills them in.
3. **GHL redirect.** Set the form's on-submit redirect to `/thank-you.html`.
4. **Tracking.** Paste GTM / Meta Pixel code into the `<!-- ... PASTE HERE -->` comments on
   every page. Fire the booked-call / qualified-lead event **only** in the
   `CONVERSION EVENT` slot on `thank-you.html`. A lower-intent Lead event may fire on form
   submit once tracking exists.
5. **Confirm with the client (Dan):**
   - Phone number 07855 848481 is the one to display.
   - Thank-you page response window (currently "within 24 hours").
   - FAQ: "we can point you to architects we work with" is accurate.
   - Homeowners are happy for their project photos to be used in ads (no addresses shown).
   - Brand colours: palette is a stand-in (deep green / stone / brass) until checked
     against cotswoldconstruction.co.uk.
6. **Proof to add once confirmed** (commented-out slots in `landing.html`): review rating
   and count, years in business, projects completed, a real homeowner testimonial.
   Never publish an unconfirmed figure.
7. **Legal pages.** Fill in [ADDRESS], [NUMBER], [EMAIL], [DATE], [PERIOD] and have them reviewed.
8. **Meta ad URLs.** Pass `utm_content={{ad.name}}` (or `{{ad.id}}`) so attribution carries through.

## Photos

From the client's Drive (Client Media). Captions name the project type and area only.
The hero and several sections use the high-resolution CW66 (Bath area) set; the
Clifton and Bath folders only hold 800px copies, so those are used in grid tiles.
Original full-size photos from the client would sharpen the gallery.

## Deployment

Vercel deploys `main` to production. The root URL rewrites to `landing.html`.
