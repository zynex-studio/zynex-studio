---
name: landing-spline-ui
description: Design and implementation rules for the Zynex organization landing page inspired by Spline.design, locked to the Zinc + Violet + Manrope + Small Radius design system.
---

# Landing Page Rules (Spline-Inspired Engineering Aesthetic)

## Token Synchronization (Mandatory)
- Read `docs/design-reference.md` before creating or modifying any UI component.
- Enforce the locked Shadcn preset (`Zinc` base, `Violet` primary, `Indigo` chart, `Manrope` font, `Small` radius, `Solid` menu + `Subtle` accent).
- Never mix `slate` or `gray` with `zinc`—use semantic classes (`bg-background`, `bg-card`, `bg-accent`, `border-border`, `text-foreground`, `text-muted-foreground`, `bg-primary`).

## Interactive Spline-Inspired Structure
1. **Precision Navbar:** Logo Zynex, 4 links (`Features`, `Workflow`, `Panel & BOM`, `Architecture`), monospace version tag, and `Open Studio` (`bg-primary`).
2. **Interactive Hero Stage:** Headline + technical summary paired with a live interactive workbench card (`bg-card border-border rounded-md`) where visitors can toggle `24V MCB`, trigger `PLC I0.0`, and switch between `2D Schematic` and `3D Panel` views.
3. **Capability Bento & 4-Step Workflow:** Varied section layouts with live domain previews (no repeated 3-column generic icon cards).
4. **Panel Layout & AI Smart BOM Split:** DIN-rail clearance/thermal preview alongside spec-matched BOM ranking table.
