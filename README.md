# Shopify Horizon dynamic section

This repository contains a self-contained Shopify OS 2.0 section built for the
Horizon theme family.

## Section

- `sections/from-the-customer-testimonial.liquid`

The section recreates the testimonial layout from the reference image: quote
content on the left, editorial imagery on the right, a circular brand seal, and
arrow navigation for multiple testimonials.

## Install

1. Copy `sections/from-the-customer-testimonial.liquid` into the `sections/`
   directory of a Horizon theme.
2. In the Shopify theme editor, choose **Add section** and select
   **From the customer**.
3. Add one or more **Testimonial** blocks.
4. Configure the section image, badge image/text, colors, corner radius, and
   padding from the section settings.

## Notes

- Each testimonial block has its own quote, author, author detail, and image.
- If a testimonial image is not provided, the section uses the fallback image.
- The section is self-contained and does not require extra snippets, assets, or
  JavaScript files.
