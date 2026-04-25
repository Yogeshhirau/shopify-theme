# Shopify Horizon dynamic section

This repository contains a self-contained Shopify OS 2.0 section built for the
Horizon theme family.

## Sections

- `sections/from-the-customer-testimonial.liquid`
- `sections/editorial-promo-cards.liquid`

`from-the-customer-testimonial.liquid` recreates the testimonial layout from the
reference image: quote content on the left, editorial imagery on the right, a
circular brand seal, and arrow navigation for multiple testimonials.

`editorial-promo-cards.liquid` recreates a two-card editorial promotion layout
with a dark patterned background, decorative dividers, image cards, overlay
text, and call-to-action buttons.

## Install

1. Copy the desired `.liquid` file from `sections/` into the `sections/`
   directory of a Horizon theme.
2. In the Shopify theme editor, choose **Add section** and select the matching
   section name.
3. Add and configure the section blocks.
4. Configure images, badge/ornament text, colors, corner radius, overlays, and
   padding from the section settings.

## Notes

- Each testimonial block has its own quote, author, author detail, and image.
- If a testimonial image is not provided, the section uses the fallback image.
- Each promo card block has its own image, heading, text, button label, and
  link.
- The sections are self-contained and do not require extra snippets, assets, or
  JavaScript files.
