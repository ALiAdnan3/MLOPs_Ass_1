---
name: HomeForge AI
description: "Design. Generate. Customize. Experience Your Home." A house designed on an architect's finish sample board.
colors:
  n0: "#ffffff"
  n1: "#faf9f7"
  n2: "#f6f5f2"
  n3: "#f0eeea"
  n4: "#e4e2dd"
  n5: "#cfccc5"
  n6: "#a29f98"
  n7: "#6b6f6c"
  n8: "#3f4341"
  n9: "#1e2124"
  ink-secondary: "#565a57"
  hairline-soft: "#ecebe7"
  tape: "#1f6f68"
  tape-hover: "#195c56"
  tape-soft: "rgba(31, 111, 104, 0.1)"
  tape-line: "rgba(31, 111, 104, 0.35)"
  chalk: "#2b7aa8"
  chip-walnut: "#5b3a29"
  chip-sage: "#7e9a86"
  chip-brass: "#b8913a"
  chip-slate: "#4d5a63"
  danger: "#b4412c"
  warn: "#9a6400"
  ok: "#2f7d4f"
typography:
  display:
    fontFamily: "Hanken Grotesk, Segoe UI, system-ui, sans-serif"
    fontSize: "34px"
    fontWeight: 640
    lineHeight: 1.05
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Hanken Grotesk, Segoe UI, system-ui, sans-serif"
    fontSize: "24px"
    fontWeight: 650
    lineHeight: 1.15
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Hanken Grotesk, Segoe UI, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 650
    lineHeight: 1.2
    letterSpacing: "-0.015em"
  section:
    fontFamily: "Hanken Grotesk, Segoe UI, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 650
    lineHeight: 1.3
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Hanken Grotesk, Segoe UI, system-ui, sans-serif"
    fontSize: "13.5px"
    fontWeight: 450
    lineHeight: 1.45
    letterSpacing: "-0.003em"
  label:
    fontFamily: "Hanken Grotesk, Segoe UI, system-ui, sans-serif"
    fontSize: "12.5px"
    fontWeight: 550
    lineHeight: 1.3
  caption:
    fontFamily: "Hanken Grotesk, Segoe UI, system-ui, sans-serif"
    fontSize: "11.5px"
    fontWeight: 450
    lineHeight: 1.4
rounded:
  swatch: "4px"
  sm: "6px"
  control-sm: "8px"
  md: "10px"
  segment: "12px"
  menu: "14px"
  lg: "16px"
  modal: "20px"
spacing:
  hair: "2px"
  xs: "4px"
  sm: "8px"
  md: "12px"
  card: "14px"
  lg: "24px"
components:
  button-primary:
    backgroundColor: "{colors.tape}"
    textColor: "{colors.n0}"
    rounded: "{rounded.md}"
    padding: "0 14px"
    height: "34px"
  button-primary-hover:
    backgroundColor: "{colors.tape-hover}"
    textColor: "{colors.n0}"
  button-secondary:
    backgroundColor: "{colors.n0}"
    textColor: "{colors.n9}"
    rounded: "{rounded.md}"
    padding: "0 14px"
    height: "34px"
  button-secondary-hover:
    backgroundColor: "{colors.n1}"
  button-ghost-hover:
    backgroundColor: "{colors.n3}"
    textColor: "{colors.n9}"
  button-large:
    rounded: "{rounded.segment}"
    padding: "0 20px"
    height: "42px"
  field:
    backgroundColor: "{colors.n0}"
    textColor: "{colors.n9}"
    rounded: "{rounded.md}"
    padding: "0 10px"
    height: "34px"
  segmented-track:
    backgroundColor: "{colors.n3}"
    rounded: "{rounded.segment}"
    padding: "3px"
  segmented-on:
    backgroundColor: "{colors.n0}"
    textColor: "{colors.n9}"
    rounded: "9px"
    height: "28px"
  floor-chip:
    textColor: "{colors.ink-secondary}"
    typography: "{typography.label}"
    rounded: "9px"
    padding: "0 10px"
    height: "28px"
  floor-chip-on:
    backgroundColor: "{colors.n0}"
    textColor: "{colors.n9}"
  tool-on:
    backgroundColor: "{colors.tape}"
    textColor: "{colors.n0}"
    rounded: "{rounded.md}"
    height: "34px"
  mount-panel:
    backgroundColor: "{colors.n0}"
    rounded: "{rounded.lg}"
  tooltip:
    backgroundColor: "{colors.n9}"
    textColor: "{colors.n0}"
    rounded: "{rounded.control-sm}"
    padding: "6px 10px"
  modal:
    backgroundColor: "{colors.n0}"
    rounded: "{rounded.modal}"
    padding: "22px 24px"
---

# Design System: HomeForge AI

## Overview

**Creative North Star: "The Sample Board"**

The house is designed on an architect's finish sample board. The ground is board-white card stock; every working area is a white mount panel pinned to it with a hairline edge and a whisper of shadow; everything you can pick (a floor, a finish, a design option, a tool) is a physical chip that lifts off the board and takes a verdigris edge when it is chosen. Ink carries the words, one tonal ramp carries the hierarchy, and a single teal says "you can act here" or "this is the one".

Density is professional but calm: 12px gutters between panels, 34px controls, a 60px white title bar and a 32px status strip, so the plan and the 3D house get almost all of the screen. The interface recedes so the house is the hero; the 2D plan stays ink on paper and the 3D view sits in its own panel. The world refuses the grey CAD cockpit and the SaaS dashboard of identical cards. It is light only, by product rule: there is no dark theme, and the dark theme selector resolves to the same light values.

Motion is small and physical: buttons step up 1px on hover and press to 0.98 on click; chips lift 2px over 0.18s on a soft ease-out. Reduced motion collapses every transition to an instant step.

**Key Characteristics:**
- Board-white ground (n2) under white mount panels (n0) with 1px n4 hairlines and 16px corners.
- One ten-step neutral ramp (n0 to n9) for every surface, line and text tone.
- One action colour, verdigris teal, only on what can be done or what is selected.
- The chip as the signature: pickable things lift 2px and take a teal edge when chosen.
- Material swatch colours (walnut, sage, brass, slate) code floors and materials, never chrome.
- Hanken Grotesk alone, self-hosted, with hierarchy from weight (450 / 550 / 650) and a short size ramp.

## Colors

A warm, near-colourless paper palette with one verdigris voice and a small set of material swatch tones.

### Primary
- **Verdigris** (tape): the one action colour. Primary buttons, the active tool, the active dock tab, focus outlines, link text, switches and range fills, the icon of the active mode, and the edge of any chosen chip. On hover it deepens to **Deep Verdigris** (tape-hover). Its tints, **Verdigris Wash** (tape-soft) and **Verdigris Edge** (tape-line), carry the active icon-button fill, the field focus halo, the chosen floor chip's ring and hovered tiles.

### Secondary
- **Chalk Blue** (chalk): snapping and alignment guides on the plan only. It is a drafting aid, not an interface accent; it never colours a button or a selection.

### Tertiary
- **Material swatches**: **Walnut** (chip-walnut), **Sage** (chip-sage), **Brass** (chip-brass) and **Slate** (chip-slate). They appear as small swatch squares that lead a floor tile or floor chip, and in placeholder thumbnails. Floors are coded by level: walnut below grade, verdigris for the ground floor, brass and sage alternating on upper floors, slate for the roof.

### Neutral
- **Mount White** (n0): mount panels, the title bar, the status bar, cards, fields, modals and the "on" face of segmented controls.
- **Sheet** (n1): secondary panel fill, the pane foot that holds the disclaimer, button hover, the keyboard key face.
- **Board** (n2): the app ground the panels sit on; the showcase backdrop.
- **Recess** (n3): segmented-control and mode-switch tracks, ghost and menu hover fills, image placeholders.
- **Hairline** (n4): every 1px panel, card, field and button border; disabled switch track.
- **Soft Hairline** (hairline-soft): row dividers inside a panel (pane heads, area schedule rows, pane foot).
- **Stone** (n5): hovered borders, the scrollbar thumb, the dashed empty-state outline, nav group separators.
- **Pumice** (n6): placeholder text, the plan's ground line, scrollbar hover.
- **Graphite** (n7): tertiary text: captions, the disclaimer, the tagline.
- **Ink Secondary** (ink-secondary): secondary text: inactive tabs and chips, labels, hints.
- **Ink** (n9): primary text and the tooltip face.
- **State colours**: **Brick** (danger), **Ochre** (warn) and **Field Green** (ok) appear on toasts as a 6% tint fill with a 35% mixed border, and as text on danger buttons.

### Named Rules
**The Verdigris Only Acts Rule.** Teal marks only what can be done or what is selected: a primary action, the active tool or tab, a focus ring, a chosen chip's edge. If nothing happens when you click it and it is not the current choice, it is not teal.

**The One Ramp Rule.** Every neutral is a step of n0 to n9. Reach for the ramp before inventing a grey; the two in-between text and divider tones (ink-secondary, hairline-soft) are the only sanctioned exceptions.

**The Material Code Rule.** Swatch colours code materials and floors and nothing else. They never fill a button, a panel or a heading. The ground floor's verdigris swatch is the one place teal appears as a material, because the ground floor is the default working floor.

## Typography

**Display Font:** Hanken Grotesk (with Segoe UI, system-ui)
**Body Font:** Hanken Grotesk (with Segoe UI, system-ui)

**Character:** One self-hosted grotesk with a variable weight axis (100 to 900), used at in-between weights so the voice stays quiet and exact, like the lettering on an architect's sample card. Hierarchy comes from weight and a short size ramp, never from colour.

### Hierarchy
- **Display** (640, 34px, 1.05): the Home screen title only.
- **Headline** (650, 24px, 1.15): wizard step titles, presentation slide titles, the showcase house name (at 700).
- **Title** (650, 18px, 1.2, -0.015em): pane titles, panel titles, the modal heading (20px).
- **Section** (650, 16px, 1.3, -0.01em): card, sidebar and dock headings ("Tools", "Layers", "House"). The brand name in the title bar is this size at 700.
- **Body** (450, 13.5px, 1.45): all running text, inspector rows and values, menu items.
- **Label** (550 to 600, 12.5px): button text (550; 600 on primary), segmented options, floor chips, small buttons.
- **Caption** (450, 11.5px; 11px for the disclaimer): the pane foot, status text, compact mode labels.

### Named Rules
**The Weight Not Colour Rule.** Step up hierarchy with weight (450 body, 550 controls, 650 headings) and the size ramp. Values in an area schedule are 600 ink; their keys are 450 secondary ink. Teal is never a typographic emphasis.

**The Sentence Case Rule.** Every label, tab, heading and button is in sentence case. There are no uppercase eyebrows or tracked-out kickers anywhere in the system.

## Layout

The workspace is a board with pinned panels. A 60px white title bar spans the top (brand tile, menu, project chip, the mode switch as one segmented control, one teal primary action, then save, undo, redo, assistant and save state). Below it, on the board ground with 12px padding and 12px gaps: a tools-and-layers sidebar, the stage, and a 320px inspector. The stage splits into the plan and the 3D view as two mount panels side by side; a full-view mode (3D, materials, walkthrough) sits in a single mount panel. A 32px status bar runs along the bottom. The bottom dock (floors, materials, projects, assistant) starts closed and reopens from a centred tab, so the house takes the full height.

Inside panels: pane heads are 48px; dock cards have 40px heads with 14px padding; the modal uses 24px side padding. The rhythm is 4 / 8 / 12 / 14 / 24px, with 12px as the board gutter.

Home is a grid of mount panels on the same board, with 12px gaps. Its navigation is one segmented track grouped into the four journeys (plan a house; edit plan and 3D; see and share; drawings and cost), separated by short n5 rules. The showcase is a single white brochure sheet (max 1180px, 20px corners) centred on the board.

Responsive behaviour is width-driven for a desktop window. Below 1500px the title bar drops the tagline but keeps the brand name; at 1366px the primary action collapses to its icon; at 1280px mode labels shrink to 11px; at 1180px mode and nav labels hide and icons remain. Panes respond to their own width with container queries: below 600px the pane title drops (the floor picker names the view); from 560px floors show as swatch chips, below it as a select; below 470px and 420px controls tighten and zoom buttons yield to the mouse wheel.

### Named Rules
**The House Is the Hero Rule.** The plan and the 3D view get the space. Pickers, the dock and the disclaimer sit around the drawing, never on it: the disclaimer lives in a pane foot under the plan, and floors live in the pane header.

## Elevation & Depth

A hybrid of hairlines and soft, warm-neutral shadows tinted from the ink (rgb 30, 33, 36). Surfaces at rest are white on the board, defined by a 1px n4 hairline and the faintest shadow. Elevation is a response: hover steps a control up, choosing lifts a chip, menus and floating panels sit highest.

### Shadow Vocabulary
- **Rest** (`box-shadow: 0 1px 2px rgba(30, 33, 36, 0.06)`): mount panels, cards, secondary buttons, the "on" face of a segmented control.
- **Step** (`box-shadow: 0 2px 8px rgba(30, 33, 36, 0.06), 0 1px 2px rgba(30, 33, 36, 0.05)`): hovered buttons, hovered floor tiles, tooltips, the showcase sheet.
- **Lift** (`box-shadow: 0 8px 20px rgba(30, 33, 36, 0.1), 0 2px 4px rgba(30, 33, 36, 0.06)`): a hovered or chosen chip (swatches, design cards, project cards, Home tiles).
- **Float** (`box-shadow: 0 18px 40px rgba(30, 33, 36, 0.14), 0 2px 6px rgba(30, 33, 36, 0.06)`): menus, popovers and floating overlays.
- **Verdigris glow** (`box-shadow: 0 6px 16px rgba(31, 111, 104, 0.18)`): the chosen floor tile; the primary button carries a tinted 0 1px 2px at rest and 0 4px 12px on hover.
- **Scrim** (rgba(30, 33, 36, 0.32)): behind modals.

### Named Rules
**The Lift Means Chosen Rule.** Nothing floats at rest. Buttons step up 1px on hover; a chip lifts 2px on hover and stays lifted, with a teal edge, once chosen. If it is lifted and teal-edged, it is the current choice.

## Shapes

Gently rounded, card-like corners, stepped by size: 4px on swatch squares, 8px on small buttons, menu items and tooltips, 10px on standard controls (buttons, fields, icon buttons, tools, floor tiles, the brand tile), 12px on segmented tracks and large buttons (9px on the options inside), 14px on menus, toasts and design cards, 16px on mount panels, and 20px on modals and the showcase sheet. Borders are always 1px hairlines; the one 2px border is the teal edge of a chosen floor tile. Hidden floors take a dashed border at half opacity. Swatches carry an inset 1px ink ring at 12% so pale materials hold their edge on white.

## Components

### Buttons
Tactile and quiet: white cards that step up when you reach for them.
- **Shape:** gently rounded (10px), 34px tall, 14px side padding; large is 42px with 12px corners; small is 28px with 8px corners.
- **Primary:** verdigris fill, white 600 text, a teal-tinted rest shadow. One per surface: the title bar's "Share pictures", the dialog's "Done", "Change Material".
- **Secondary:** white face, 1px n4 hairline, ink 550 text, rest shadow.
- **Hover / Focus:** hover deepens primary to tape-hover, or moves secondary to n1 with an n5 border, and steps up 1px with the step shadow; active presses to scale 0.98. Focus is a 2px teal outline offset 2px. Disabled is 45% opacity with no lift.
- **Ghost / Icon:** transparent until hover, then n3. Icon buttons are 32px with 17px line icons in secondary ink; active icon buttons take the verdigris wash and teal icon.

### Chips (the signature)
- **Style:** a white tile with a 1px n4 edge, led by its material swatch (a 10 to 12px rounded square with an inset ink ring) or showing a material image with its name beneath.
- **State:** hover lifts 2px with the lift shadow; chosen stays lifted and takes a teal edge (a 1px teal ring on swatches, design and project cards; a 2px teal border with the verdigris glow on floor tiles; a teal-line ring on floor chips in the plan header).
- **Floor chips in the plan header:** a row of 28px swatch chips on an n3 track; the chosen one becomes a white face. Narrow panes fall back to a select.
- **Floor stack in 3D modes:** a slim column of 36px sample tiles below the view bar, an "All" tile above, an add tile below.

### Segmented controls and the mode switch
- **Style:** an n3 recess track (12px corners, 3px padding) with transparent options in secondary ink; the chosen option becomes a white face with the rest shadow and a 4% ink ring. Used for render style, quality, units and settings choices.
- **Mode switch:** the same track at 44px with icon-over-label options (14px track corners, 10px options); the active mode's icon turns teal. Home's navigation uses the same form, grouped by journey.

### Cards / Containers (mount panels)
- **Corner Style:** 16px.
- **Background:** mount white on the board.
- **Shadow Strategy:** rest shadow; Home tiles and design cards lift on hover (see Elevation).
- **Border:** 1px n4 hairline; internal dividers use the soft hairline.
- **Internal Padding:** 14px in dock cards; 8px around sidebar tools; 48px pane heads.

### Area schedule
The inspector's house figures read like an architect's area schedule: key on the left in secondary ink, value right-aligned in 600 ink, each row divided by a soft hairline with 8px vertical padding, no boxes.

### Inputs / Fields
- **Style:** 34px, white, 1px n4 hairline, 10px corners, 10px side padding; placeholders in pumice. Numeric fields right-align their value.
- **Focus:** the border turns teal with a 3px verdigris-wash halo. Hover moves the border to n5.
- **Switch:** 36 by 22px; off is an n4 track, on is verdigris with a white knob. Range sliders fill teal to the value and carry a white thumb with a 2px teal ring.

### Navigation
- **Title bar:** 60px white with an n4 bottom hairline; the verdigris brand tile (34px, 10px corners), brand name at 16px 700, the project chip (36px white tile), the mode switch, then the one teal action.
- **Sidebar tools:** 34px rows with 10px corners; hover n3; the active tool is a full verdigris fill with white text and its shortcut key.
- **Tabs (inspector):** text tabs in secondary ink; the active tab is ink with an underline.
- **Status bar:** 32px white strip with an n4 top hairline, secondary-ink figures, snap toggles and unit selects.

### Menus, tooltips, toasts, modals
- **Menus:** 14px corners, 1px n4 border, 6px padding, 34px items with 8px corners, n3 hover, float shadow.
- **Tooltips:** ink face, white text, 8px corners.
- **Toasts:** a tinted card (14px corners, 1px border mixed 35% with the state colour, 6% state tint fill), never a side stripe.
- **Modals:** white, 20px corners, 1px n4 border, 24px side padding, a hairline above the footer, one primary button bottom right.

## Do's and Don'ts

### Do:
- **Do** set every surface on the board (n2) as a white mount panel: 16px corners, 1px n4 hairline, the rest shadow, 12px gutters.
- **Do** make anything pickable a chip: lead with its material swatch, lift it 2px on hover, and give it a teal edge when chosen.
- **Do** keep teal for actions and the current choice, with one teal primary action per surface.
- **Do** take every neutral from the n0 to n9 ramp.
- **Do** build hierarchy from Hanken Grotesk weight (450 / 550 / 650) and the size ramp (11.5 / 12.5 / 13.5 / 16 / 18 / 24 / 34px).
- **Do** keep the disclaimer in a pane foot under the plan, in caption type on n1.
- **Do** code floors with their swatch: walnut below grade, verdigris ground, brass and sage above, slate roof.
- **Do** show focus as a 2px teal outline offset 2px on every interactive element.

### Don't:
- **Don't** add a dark theme or dark surfaces; the product is light only and the plan stays ink on paper.
- **Don't** introduce a second accent colour, or use teal as decoration, emphasis or a heading colour.
- **Don't** use material swatch colours for buttons, panels or text.
- **Don't** put pickers, overlays or the disclaimer on top of the drawing.
- **Don't** build a grey CAD cockpit or a grid of identical SaaS cards; panels are mount boards and choices are chips.
- **Don't** use side-stripe borders on toasts or cards; state is a tinted card with a full hairline.
- **Don't** use uppercase eyebrows, kickers or letter-spaced labels.
- **Don't** float anything at rest; lift is reserved for hover and choice.
