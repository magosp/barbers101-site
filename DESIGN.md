---
version: alpha
name: Barbers 101 Midnight Editorial
description: Premium monochrome barber-brand system with cinematic imagery, dense captions, and high-contrast booking CTAs.
colors:
  primary: "#0C0C0D"
  secondary: "#141416"
  tertiary: "#F5F1EA"
  neutral: "#B6B0A7"
  success: "#A7FF62"
typography:
  h1:
    fontFamily: Inter
    fontSize: 5.6rem
    fontWeight: 800
    lineHeight: 0.94
    letterSpacing: "-0.05em"
  h2:
    fontFamily: Inter
    fontSize: 3rem
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: "-0.04em"
  body-md:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.65
  label-sm:
    fontFamily: Inter
    fontSize: 0.74rem
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "0.08em"
rounded:
  sm: 18px
  md: 24px
  lg: 30px
  pill: 999px
spacing:
  xs: 8px
  sm: 12px
  md: 18px
  lg: 24px
  xl: 34px
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.primary}"
    rounded: "{rounded.pill}"
    height: 48px
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.tertiary}"
    rounded: "{rounded.pill}"
    height: 48px
  panel-card:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.tertiary}"
    rounded: "{rounded.md}"
    padding: 24px
  media-caption-pill:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.tertiary}"
    rounded: "{rounded.pill}"
    padding: 10px
---

## Overview

This system is for a dark, premium barber landing page that feels cinematic instead of corporate. The visual language should feel like documentary stills from the shop floor laid onto calm, black editorial surfaces.

The design direction borrows from the DESIGN.md ecosystem used in repositories like awesome-design-md: consistent tokens, strong component rules, and motion that reinforces hierarchy instead of distracting from booking intent.

## Colors

- **Primary (`#0C0C0D`)** — base canvas and deepest surfaces.
- **Secondary (`#141416`)** — elevated panels, cards, and section shells.
- **Tertiary (`#F5F1EA`)** — main text and high-emphasis booking controls.
- **Neutral (`#B6B0A7`)** — supporting copy and lower-contrast metadata.
- **Success (`#A7FF62`)** — small proof accents, pills, and status markers only.

Use color sparingly. The site should read mostly monochrome, with the green accent appearing as a subtle proof signal rather than a loud brand color.

## Typography

- Headlines are tight, bold, and compressed by spacing rather than by swapping to a novelty display face.
- Body copy stays readable and slightly warm against the near-black background.
- Small labels and kickers are uppercase with generous tracking to create an editorial metadata feel.

## Layout

- Use wide cinematic media near the top, then settle into dense but readable card grids.
- Let images do trust-building work early so later proof and review sections feel supported rather than repetitive.
- Keep spacing compact but deliberate; this brand should feel premium and efficient, not airy and sparse.
- Pair one dominant image with smaller supporting stills when introducing a section.

## Elevation & Depth

- Large panels use soft black shadows with long blur radius.
- Borders are hairline and low-contrast, never bright outlines.
- Image overlays should darken toward the lower third to support white captions.

## Shapes

- Cards use rounded rectangles (`24px` to `30px`) with a calm, premium silhouette.
- CTAs and metadata pills are fully rounded.
- Avoid sharp-cornered boxes unless intentionally referencing utility tables.

## Components

- **Primary buttons**: pale fill, dark text, high contrast, reserved for booking/calling actions.
- **Secondary buttons**: dark translucent fill with subtle border for supporting actions.
- **Media cards**: always include a lower-third overlay and caption cluster.
- **Service panels**: image first, pricing list second.
- **Team cards**: portrait or in-action still above, role and short supporting copy below.

## Do's and Don'ts

- **Do** use real shop imagery whenever available.
- **Do** keep motion slow, smooth, and tied to scroll or hover.
- **Do** make captions feel editorial and evidence-based.
- **Don't** introduce colorful gradients or glossy startup-style effects.
- **Don't** use generic stock barber photos when authentic stills exist.
- **Don't** let animation hide content before reveal timing is ready.

## Responsive Behavior

- Collapse multi-column editorial blocks to one column below tablet widths.
- Keep media cards tall enough to feel cinematic, but shorten caption copy on smaller screens.
- Preserve one clear primary CTA in each viewport band.
- Let proof/gallery rails remain swipeable on touch instead of forcing all cards into a static stack.

## Agent Prompt Guide

- Build dark-first landing sections with real monochrome barber imagery and restrained green proof accents.
- Prefer one dominant media frame plus smaller support frames when introducing a section.
- Keep copy tight; if an overlay needs more than two short lines, move the rest below the image.
- Reuse the same tokens and component language across hero, service panels, proof rails, team cards, and CTAs.
