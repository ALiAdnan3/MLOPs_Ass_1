# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

(A Windows desktop app built with Electron; the interface is web technology: React, HTML, CSS.)

## Users

Four groups, served equally (user, 2026-12-05):

- **Homeowners**: Pakistani families planning their own house on a marla or kanal plot. Not architects; they need guidance, plain words and clear next steps.
- **Architects and designers**: they draft precisely and present to clients; they need dense tools, shortcuts and exact dimensions.
- **Builders and contractors**: they need dimensioned drawings, quantities and cost estimates for construction.
- **Mixed households**: a family member working with a professional on the same project.

## Product Purpose

HomeForge AI designs a house from a plot and a list of needs, and lets people refine, visualise and document it:

- the plot and requirements generate several real floor-plan designs (A–E), each with a "Why this design?" explanation;
- one is picked and refined in a 2D CAD editor, with the 3D house updating alongside;
- materials, interiors and exteriors are styled;
- the house is walked through or flown over, presented as brochure pictures, and exported as drawings, a cost estimate and 3D files.

Success: every user can go from an empty plot to a design they trust, then to pictures they can share and drawings they can build from, without feeling lost.

## Positioning

Built for Pakistani plots and building practice: marla/kanal presets, local room programmes (drawing room, TV lounge, servant quarter, dirty kitchen), Qibla direction, LDA/DHA compliance, local materials (marble, gutka brick) and Pakistani cost rates. One structured house model drives everything: 2D, 3D, elevations, sections, walkthrough, drone, measurements and exports all derive from it, so nothing is a mock-up.

## Operating Context

- **Journeys, all equally important:**
  1. Plot to finished design: the wizard or the dashboard, generated designs, compare, pick.
  2. Edit plan, see 3D: the 2D plan and the 3D view side by side.
  3. See and share: walkthrough, drone, Home Showcase brochure pictures, AI photos, presentation mode.
  4. Drawings and cost: drawing sheets, cost and quantity estimate, exports.
- Desktop use on Windows laptops and desktops, often for long sessions; projects are autosaved, versioned and saved as `.homeforge` files.
- A first-run choice of Create, Open or Try Demo.

## Capabilities and Constraints

Every existing capability must stay reachable; the redesign may reorganise them and add sections or pages:

- **Modes:** Plan, Sketch, 3D, Materials, Interior, Exterior, Walkthrough, Drone, Present.
- **Design:** the 7-step wizard, the dashboard, the designs list, Home Showcase.
- **Plan editing:** 14 CAD tools, snapping, layers, beginner and advanced modes, floors (basement to roof).
- **AI:** the AI assistant (natural-language edits), sketch and image recognition.
- **Materials:** a material library and uploads.
- **Output:** the cost estimate, versions, exports (PNG/JPG/PDF/SVG/DXF/OBJ/GLTF/GLB, video, project file), 3D quality presets, photoreal renders and AI photos.

Constraints:
- The disclaimer must remain: designs are conceptual and preliminary, to be reviewed by a qualified architect and structural engineer.
- **Light theme only** (user, 2026-12-05): the dark theme is removed. The 2D plan stays ink on paper.
- No fake functionality: every control does what it says.

## Brand Commitments

- Name: **HomeForge AI**. Tagline: "Design. Generate. Customize. Experience Your Home."
- The user asked for a modern, premium, simple, smooth, efficient and comfortable experience, designed at the level of a top architect and designer (2026-12-05).

## Evidence on Hand

- Reference images the user supplied earlier: `docs/reference/dashboard-reference.png`, `dashboard-reference-v2.png` and `workspace-reference.png`.
- Real renders come from the app itself (3D engine pictures, plan drawings).
- No testimonials, customers or press exist; none may be invented.

## Product Principles

1. The next step is always obvious: every screen says what it is for and what to do next.
2. Simple first, full power one step away: beginners are never overwhelmed and professionals are never slowed.
3. The house is the hero: the plan, the 3D model and the pictures get the space; the interface recedes.
4. One model, many views: switching between plan, 3D, drawings and pictures feels like turning the same house in your hands.
5. Honest output: estimates and generated designs say what they are, with the disclaimer.

## Accessibility & Inclusion

- Readable type and comfortable targets for non-technical users.
- Visible keyboard focus and full keyboard shortcuts for professionals.
- Plain English labels; units in ft-in or metres.
