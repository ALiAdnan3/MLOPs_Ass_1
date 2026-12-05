---
version: 1
slug: "src-renderer-src-workspace-workspace-tsx"
primary_target: "src/renderer/src/workspace/Workspace.tsx"
related_targets: ["src/renderer/src/screens/Dashboard.tsx","src/renderer/src/styles/app.css"]
---

# HomeForge AI app shell (whole app redesign)

Scope: the whole desktop app, an Operate surface. It covers the title bar and navigation, the dashboard (home), the wizard, designs, the workspace (plan, sketch, 3D, materials, interior, exterior, walkthrough, drone, present), Home Showcase, dialogs and the status bar. Light only.

Audience and job: homeowners, architects, builders and mixed households, served equally. Every journey (plot to design, edit plan with 3D, see and share, drawings and cost) must feel effortless.

Constraints: keep every feature reachable; the disclaimer stays; no dark theme; the 2D plan stays ink on paper; no fake controls.

## Direction contract

THESIS: The house is designed on an architect's finish sample board: every pickable thing (a floor, a room, a finish, a design option) is a physical chip you lift and pin. It refuses the category default of a grey CAD cockpit, and of a SaaS dashboard of identical cards.

OWN-WORLD: Board-white ground #F6F5F2 with white mount panels and hairlines #E4E2DD. Ink #1E2124. Every neutral snaps to one ten-step ramp. One action colour, verdigris teal #1F6F68, used only where something can be done or is selected. Material chip colours (Ziarat white, Botticino beige, walnut #5B3A29, sage #7E9A86, brass #B8913A) mark floors, finishes and categories. Hanken Grotesk carries one size and weight ramp. Radii 10 / 12 / 16.

STORY: The visitor sees their house at once (plan and 3D), knows where they are (the project, the mode, the floor) and what they can do next. They change a room or a finish by picking a chip, and the house updates.

FIRST VIEWPORT: A 60px white top bar holds the brand, a project chip, the mode switch as one segmented control and one teal primary action. Below it, on the board ground: a slim floor stack of sample tiles (the active one lifted and teal-edged), the plan and the 3D view as two white mount panels side by side, and an inspector column of chip cards (selection with dimensions, finish chips, the AI assistant). A quiet 30px status strip runs along the bottom.

FORM: Sample Board (an architect's material sample board), candidate 3 of 7 on my ordered list; seed:f49c6ad6dbe5048e.
Raises from declined challengers:
- Exposure Record: one strict tonal ramp.
- Garden Guide Map: the plot outline as the recurring shape.
- Ticket Wallet: state marked on the item itself.
- Star Atlas: hierarchy from one ramp, not colour.
- Event Catalog: cells linked to their place on the plan.

Signature move: the chip. Pickable items are chips with a swatch strip. Selecting one lifts it 2px, gives it a teal edge and pins it.

ADAPTATIONS (cited, from finish review round 1):
- **Bottom dock.** It starts closed, so the plan and 3D take the full height (product principle 3: the house is the hero). It reopens from its tab.
- **Floors.**
  - In plan mode, the floor stack is a row of swatch chips in the plan header; narrow panes fall back to a select. That keeps it off the drawing.
  - In 3D modes, the stack is a slim tile column below the view bar.
- **Finish chips and the AI assistant stay out of the inspector.** The inspector's tabs are selection-specific (Details, Layers, Issues, Areas, Versions, Cost), and finishes already have Materials mode and the dock. The assistant is the title-bar button. Moving them would duplicate a working panel that the end-to-end suites exercise.
- **The disclaimer** sits in a pane foot under the plan, never on the drawing.
- **The Home journeys** are the nav's four groups, not a footer of cards.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
