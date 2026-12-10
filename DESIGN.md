---
name: ACE Consulting Group
description: A student-run, pro bono consulting group at the University of Waterloo, drawn in navy glass, one cyan accent and calm serif headlines.
colors:
  campus-night: "#10233b"
  campus-night-band: "#1e3144"
  panel-tint: "#152c48"
  card-navy: "#14294a"
  deep-navy: "#0b1a2d"
  logo-navy: "#14385f"
  signal-blue: "#2a6099"
  step-blue: "#3a78b8"
  hairline: "#28415f"
  cyan: "#4cc6f2"
  sky: "#9fe1fb"
  paper: "#f6f9fd"
  ink: "#eaf0f7"
  ink-soft: "#dbe6f1"
  soft-text: "#c9d8e8"
  muted-text: "#adbccc"
typography:
  display:
    fontFamily: "Newsreader, Georgia, 'Times New Roman', serif"
    fontSize: "clamp(42px, 7vw, 96px)"
    fontWeight: 400
    lineHeight: 1.02
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Newsreader, Georgia, 'Times New Roman', serif"
    fontSize: "clamp(34px, 4.6vw, 64px)"
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Newsreader, Georgia, 'Times New Roman', serif"
    fontSize: "clamp(22px, 1.4vw + 13px, 30px)"
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Jost, Futura, 'Century Gothic', system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "0.005em"
  lead:
    fontFamily: "Jost, Futura, 'Century Gothic', system-ui, sans-serif"
    fontSize: "clamp(18px, 1.2vw + 9px, 22px)"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "'DM Sans', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "15px"
    fontWeight: 500
    lineHeight: 1.3
rounded:
  inner: "4px"
  element: "8px"
  container: "12px"
  md: "16px"
  lg: "28px"
  panel: "64px"
  pill: "999px"
spacing:
  space-1: "4px"
  space-2: "8px"
  space-3: "12px"
  space-4: "16px"
  space-5: "20px"
  space-6: "24px"
  space-8: "32px"
  space-10: "40px"
  space-12: "48px"
components:
  button-primary:
    backgroundColor: "{colors.signal-blue}"
    textColor: "{colors.paper}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 28px"
    height: "52px"
  button-primary-hover:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
  button-nav-hollow:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "12px 16px"
    height: "44px"
  button-nav-hollow-hover:
    backgroundColor: "rgb(234 240 247 / 0.1)"
    textColor: "{colors.ink}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 28px"
    height: "52px"
  button-ghost-hover:
    backgroundColor: "{colors.signal-blue}"
    textColor: "{colors.paper}"
  tag:
    backgroundColor: "{colors.panel-tint}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "4px 12px"
  filter-chip:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "0 20px"
    height: "44px"
  filter-chip-selected:
    backgroundColor: "{colors.signal-blue}"
    textColor: "{colors.paper}"
  story-card:
    backgroundColor: "{colors.card-navy}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  stat-tile:
    backgroundColor: "{colors.campus-night-band}"
    textColor: "{colors.paper}"
    rounded: "{rounded.lg}"
    padding: "24px 28px"
  footer-panel:
    backgroundColor: "{colors.deep-navy}"
    textColor: "{colors.soft-text}"
    rounded: "{rounded.panel}"
---

# Design System: ACE Consulting Group

## Overview

**Creative North Star: "The Campus at Dusk"**

The site looks like the University of Waterloo's glass buildings after the lights come on: a deep navy ground, blue-tinted photography, one cyan accent and calm serif headlines. Nothing shouts. Each screen carries one idea at a large size, and the page is built from rounded navy panels that slide up over each other as you scroll. Real people and real places do the persuading, so photographs of the team, the campus and alumni carry the colour and the chrome stays quiet.

The mood is exact and a little warm: a student club that takes client work seriously. Headlines are roman Newsreader at one weight and one colour, paragraphs are Jost, labels are DM Sans, and the only bright thing on a screen is cyan, used for the current page and the action that matters. Photos that sit behind text are pulled into the same world with a grey-to-blue treatment, so a campus building, an alumni portrait background and a team photo all read as one family.

The system is dark only, on purpose. It holds up on a phone, with scripts off and under reduced motion; the pinned scroll sequences above 900px are an enhancement, never a requirement for reading.

**Key Characteristics:**
- Navy ground, one cyan accent, tinted neutrals; no pure white and no pure black.
- Roman serif headlines, no italic words, no labels above headings.
- Flat, full-width sections with hard edges, like Wealthsimple. A change of background tone is the only divider; cards and photos are rounded (28px).
- Photographs under a see-through blue wash wherever text sits on them.
- Depth from tonal navy steps and hairlines; shadows only on things that float.
- Pinned scroll sequences on wide screens, plain flow everywhere else.

## Colors

A navy-dominant palette with a single bright accent. Every colour comes from one token block, and tints are written as `rgb(var(--rgb-ink) / .1)` so no value appears twice.

### Primary
- **Cyan** (#4cc6f2): the one accent. The current nav item, links, the case-study rail, the number that matters. It carries text only on dark surfaces. Rare by design.
- **Signal Blue** (#2a6099): the primary button fill, selected chips and the nav's Contact pill. Paper-coloured text on it passes contrast.

### Secondary
- **Logo Navy** (#14385f): the ACE logo's own navy. Used for the nav glass tint, solid chips on photos and the Team role pill.
- **Step Blue** (#3a78b8): the lighter step in the recruitment timeline spine.
- **Sky** (#9fe1fb): cyan's pale partner for links and labels on dark bands.

### Neutral
- **Campus Night** (#10233b): page background and the base of every panel.
- **Campus Night Band** (#1e3144): the lighter band behind the home stats and the home door panels.
- **Panel Tint** (#152c48): alternating section tint and tag fill.
- **Card Navy** (#14294a): story, case and service card fill.
- **Deep Navy** (#0b1a2d): footer and the darkest overlays on photos.
- **Hairline** (#28415f): 1px borders and dividers.
- **Paper** (#f6f9fd): the lightest text and fills (button text, headings on photos). Ink pushed one step up.
- **Ink** (#eaf0f7): primary text. **Ink Soft** (#dbe6f1): body copy on photos and bands. **Soft Text** (#c9d8e8) and **Muted Text** (#adbccc): secondary and tertiary copy.

### Named Rules
**The One Cyan Rule.** Cyan marks the current place or the one action. If two things on a screen are cyan, one of them is wrong.

**The Tinted Neutral Rule.** There is no pure white or black. Paper is #f6f9fd and the darkest navy is #0b1a2d.

**The Blue Wash Rule.** Photos behind text sit under a grey-scale treatment and a see-through blue wash (`rgb(38 92 150 / .5)`), darker toward the text. The alumni story covers and the About role cards use the same recipe.

## Typography

**Display Font:** Newsreader (with Georgia, Times New Roman, serif)
**Body Font:** Jost, 400 (with Futura, Century Gothic, system-ui, sans-serif). A free Futura look-alike, standing in for Futura Std Book (paid), which Darren asked for on 2026-12-06
**Label Font:** DM Sans (menu, buttons, tags, labels and footer, with system-ui, -apple-system, Segoe UI, sans-serif)

**Character:** a quiet editorial serif over a plain humanist sans. The serif gives headings weight without volume; Jost gives paragraphs a geometric Futura voice. All three are open-licence and self-hosted. The nav uses DM Sans to match the bar it was measured from.

### Hierarchy
- **Display** (400, `clamp(42px, 7vw, 96px)`, 1.02, -0.025em): page and hero headlines. Never above 96px.
- **Headline** (400, `clamp(34px, 4.6vw, 64px)`, 1.05, -0.02em): section headings.
- **Title** (500, `clamp(22px, 1.4vw + 13px, 30px)`, 1.15): card and role headings.
- **Lead** (400, `clamp(18px, 1.2vw + 9px, 22px)`, 1.55, max 56ch): the sentence under a heading.
- **Body** (400, 17px, 1.65, 45 to 75ch): paragraphs.
- **Label** (500, 15px DM Sans): buttons, chips and tag text; tags are 13px/500.

### Named Rules
**The Roman Headline Rule.** Headings are one weight and one colour. No italic word, no accent word, no gradient text.

**The No Kicker Rule.** A heading is never preceded by a small label. A label that belongs to a heading (such as "Year one") follows it.

**The Tabular Numbers Rule.** Big figures use lining, tabular numerals so counts line up (`font-variant-numeric: lining-nums tabular-nums`).

## Layout

One centred column, `--max: 1240px`, with a side gutter of `max(5vw, 16px)`. Sections are flat full-width bands with hard edges: no rounded tops, no overlap, no shadow between them. Neighbouring sections always differ in background (Campus Night, Tint, Band or Deep), so the edge reads as a clean cut.

Spacing is a 4px scale with named steps (`--space-1` to `--space-12`, 4 to 48px); section padding is larger and fluid (`--sec-pad`, `clamp(96px, 13vw, 200px)`; group photos use `--photo-pad`, `clamp(40px, 5vw, 72px)`, equal above and below). Column grids share one gap token, `--col-gap: clamp(24px, 4vw, 64px)`; card grids use tighter 16 to 20px gaps. Prose has its own measure and never fills the column.

On a wide screen with a mouse or trackpad (900px and up, motion allowed) every scroll gesture, key press (PageDown, Space, arrows, Home, End) and wheel notch moves exactly one stop, and the rest of that gesture's momentum is swallowed. Stops are chosen by content: the top of every section, hand-picked phases inside the pinned sequences (card and stats, each service, each case, each role), and elsewhere equal steps nudged to the nearest block top so a heading is never cut off. No two stops are more than a screen apart, so nothing is out of reach. The scrollbar, links and find-in-page still move freely, and phones, tablets and reduced motion scroll normally. The logic is in `js/home.js` section 7.

Above 900px, with motion allowed and scroll-driven animation supported, several sections become pinned sequences: the home photo card that opens to full screen and carries the stats, the alumni story cards that fly up and settle, the Services opening and case file, and the About roles. Below 900px, with reduced motion, or without scroll timelines, every one of them is a normal stacked layout with all the same content.

## Elevation & Depth

Flat on purpose. Ground, band, tint and card are four navy steps separated by 1px hairlines. There are no shadows between sections, no stacking and no parallax. Only the floating photo, role pill and menu bar keep a soft offset shadow, never a coloured glow.

### Shadow Vocabulary
- **Menu bar** (`box-shadow: 0 8px 32px rgb(3 10 20 / .28)` plus inset rim light): the fixed glass nav bar.
- **Floating photo** (`box-shadow: 0 30px 80px rgb(3 10 20 / .45)`): the Services photo card on its stage.
- **Role pill** (`box-shadow: 0 10px 30px rgb(3 10 20 / .32)`): the Team group pill.

### Named Rules
**The Glass Is Only The Bar Rule.** The menu bar is the one liquid-glass surface (blur 22px, navy tint, rim light), by request. Cards, tiles, pills and panels are solid.

**The Hard Edge Rule.** Sections are flat bands. A new section gets a different background tone, never a shadow, rounded top or overlap.

**The No Glow Rule.** No coloured shadow, no halo, no blurred blob behind content.

## Shapes

Everything soft, with a clear ladder. Buttons, tags, chips and pill links are full pills (999px). Cards and photo panels are 28px. Section edges are square. The nav bar and its links are 12px. Things inside a padded container take the container's radius minus its padding. Photos are never circles or custom masks, except small round icon buttons (36px) on portraits.

The recurring silhouette is the ACE mark: squares and one long arc. The arc is drawn by the scrollbar behind the alumni stories, and the squares light up on the Services cards.

## Components

### Buttons
- **Shape:** full pill, 52px tall, 28px side padding, a small chevron that nudges forward on hover.
- **Menu bar Contact us:** hollow, copied from Wealthsimple's hollow nav pill: transparent, a 1px outline in Ink, 44px tall, 12px by 16px padding, fully round like Wealthsimple's, the one rounded button on the site (every other button is square-cornered since 2026-12-06), DM Sans 15px/500 with .07px tracking. Hover adds a 10% Ink tint over .35s on `cubic-bezier(.241, .969, .635, .997)`; it never fills solid.
- **Primary:** Signal Blue fill (#2a6099), Paper text, 2px border in the same blue, DM Sans 500/17px.
- **Hover / Focus:** hover turns the fill transparent, text to Ink, lifts 2px; press scales to .97; keyboard focus is a 3px cyan outline with a 3px offset.
- **Ghost:** transparent with an Ink border; fills with Signal Blue on hover.
- **On a photo band:** a Paper fill with navy text (the door panel) or a ghost with a Paper border.

### Chips and tags
- **Tag:** 13px/600 text on Panel Tint, 4px by 12px, full pill. Used for story topics and case-study services.
- **Filter chip:** 44px tall, hairline border, transparent; hover tints the border and fill with Signal Blue at 25%; selected is a solid Signal Blue with Paper text.

### Cards / Containers
- **Corner Style:** 28px.
- **Background:** Card Navy with a 1px Hairline; on photo bands, a navy wash over the picture.
- **Shadow Strategy:** none at rest; hover changes the border to cyan, never the image scale.
- **Internal Padding:** 24 to 28px (`--space-6` and up); stat tiles 24px by 28px.
- **Photo covers:** grey-scale picture under the Blue Wash, 2:1 on the Alumni page, 3:1 inside the pinned story stage.

### Navigation
- **Style:** a fixed 60px glass bar, inset 16px from the top and sides, 12px corners. Logo left, links beside it, a Contact us pill right.
- **Typography:** DM Sans 15px/500, 6px by 12px link padding, 12px link corners.
- **States:** hover is a 10% Ink tint; the current page is cyan text on a 10% cyan wash.
- **Mobile:** under 940px the links collapse behind a Menu pill; the panel drops from the bar. Without scripts the links stay visible.

### Stat tile
A Campus Night Band tile with a big roman figure (up to 68px for a single tile, up to 96px for the row) and a short label beneath. It sits in the hero's text grid, never floating over the headline.

### Team role pill (signature)
On wide screens (1320px and up) a solid Logo Navy pill carrying the ACE mark and the group name sits inside the menu bar while a team group is in view. The group's title folds into it as it scrolls away. Under 1320px it sits under the bar.

## Do's and Don'ts

### Do:
- **Do** keep one cyan thing per screen: the current page or the one action.
- **Do** use the spacing tokens (`--space-*`) and `--col-gap` instead of raw pixel values.
- **Do** put a photo under the Blue Wash whenever text sits on it, and darken toward the text.
- **Do** give every section at least 32px of space under its last content before the next band starts.
- **Do** keep every pinned sequence switchable off: plain layout under 900px, with reduced motion and without scroll timelines.
- **Do** keep every pinned sequence's stops at complete pictures; add a stop list in `STAGE` (`js/home.js`) for any new pinned section.
- **Do** keep numbers in `js/content.js` (`alumniCount`, `clientsCount`, `founded`) so the pages stay in step.

### Don't:
- **Don't** put an italic or accent-coloured word inside a heading, or a small label above one.
- **Don't** use frosted glass, blur or glow on cards, tiles or pills. The menu bar is the exception.
- **Don't** use pure white or pure black; use Paper and Deep Navy.
- **Don't** zoom images on hover; give the container the feedback.
- **Don't** set display type above 96px, or body text above 75ch.
- **Don't** put raw colour values in component rules; add a token first.

