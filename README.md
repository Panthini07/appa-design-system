# Appa Design System · v3.0

The design system for **Appa**, a calming procrastination-productivity app.
Teal-led, pink accent, calm on entry, joyful on exit, never overwhelming.

## The doc

### https://panthini07.github.io/appa-design-system/appa-design-system.html

That is the live, visual version. Everything below is only a map of it.
The bare repo URL serves an older colour-only palette page.

## How it is organised

**General · sections 1 to 12.** These apply everywhere and are open by default.

1. Colors
2. Typography
3. Spacing
4. Buttons & alignment
5. Borders & Radius
6. Shadows & Elevation
7. Sizing
8. Brand & Motion
9. Components
10. Content & UX Writing
11. Data Visualization
12. CSS Tokens

**Features · sections 13 to 21.** These are collapsed by default. Open the one
you are working in. Each documents only what that surface does differently from
the general rules, plus the signatures that belong to it alone.

13. Rules for DIY
14. Community
15. Badges
16. Buddy Chat
17. P-Type Test
18. Insights
19. Signup
20. Check-in
21. Odyssey

There is an expand-all control at the top if you want to read or print the
whole thing at once. Printing opens every feature automatically.

Browser find-in-page does not search inside a closed section, so click
"Expand all" before using Ctrl+F.

## What v3 settled

**Type.** Google Sans Flex is the one general face, for body, UI, headings and
figures. EB Garamond is the accent voice, capped at two uses per screen, with
italic carrying feeling. Mono survives only as an 11px micro-label. Default UI
text is 15px, long-form reading 16px.

**Buttons by purpose.** Filled teal commits a flow and appears once per screen.
Outline acts within content. Ghost exits. Sizes are 56 / 44 / 36.

**Canvas.** White in light, black in dark. Cards separate through bevel shadows
and hairlines rather than a tinted background.

**Elevation.** Bevel is the system. Every shadow carries a soft white top
highlight over a single teal-tinted drop shadow. Dark mode goes glow-based.

**Icons.** Google Luminous Symbols, outline style, at 20 / 24 / 28 / 40.

**Focus.** One system app-wide: a 3px teal ring at 2px offset, on
`:focus-visible`, with 44px minimum targets.

**Dark mode.** A `data-theme` attribute on `<html>`, starting from the system
preference and remembering a manual override. Geometry stays frozen across
themes apart from documented legibility exceptions.

**Data colour.** One shared extended palette drawn from the brand colours, with
teal reserved for "you".

**Removed.** Bottom navigation guidance is gone from the system. Mock phone
chrome, fake status bars and hand-built keyboards were prototype scaffolding and
are not part of the doc.

## House rules

- No em dashes. Use the `·` separator.
- No horizontal lines or dividers. No arrows on buttons.
- White tile backgrounds, colour on the border only, never fill.
- First-person copy.

## Still open

The Data Visualization charts still use placeholder sample data. They become
real once we confirm what Insights actually tracks: which metrics, which time
ranges, which chart type per metric, and whether anything is compared.

The built features predate v3 and are being migrated to it.

## Files

- `appa-design-system.html` · the design system, linked above.
- `index.html` · an older colour-only palette page.
- `logo.png` · the Appa logo.
