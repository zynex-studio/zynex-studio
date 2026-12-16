# Zynex Design & Token Reference (Synced with Shadcn Preset `b38Bq4SeW`)

## Locked Preset Baseline
- **Style:** Maia | **Radius:** Small (`rounded-sm` / `rounded-md` max)
- **Base Color:** Zinc (`bg-background`, `bg-card`, `border-border`, `text-foreground`, `text-muted-foreground`)
- **Primary Accent:** Violet (`bg-primary`, `text-primary`, `ring-ring`) — active signals, live wires, selected states, and primary CTAs.
- **Telemetry / Chart Accent:** Indigo (`chart-1`) — signal traces, BOM score bars, and secondary data lines.
- **Menu & Navigation:** `Default / Solid` (`bg-popover` / `bg-card`) with `Subtle` hover/active highlight (`hover:bg-accent`).
- **Typography:** `Manrope` (`font-sans`) for UI and headings; `JetBrains Mono` (`font-mono`) strictly for pin labels (`I0.0`, `Q0.0`, `GPIO4`), voltage readouts (`24.0V`, `3.3V`), and part codes.
- **Icons:** `lucide-react` only.

## Strict Anti-Slop Token Rules
1. Never use raw Tailwind palette classes (`bg-slate-*`, `bg-purple-*`) or hardcoded hex values in JSX—always use semantic tokens (`bg-background`, `bg-card`, `bg-primary`, `text-muted-foreground`, `border-border`).
2. Keep menus and dropdowns solid (`Default / Solid`) with subtle hover states (`Menu Accent: Subtle`) so overlays stay readable above dense 2D/3D schematics.
3. Preserve `Radius: Small` across buttons, cards, inputs, and badges.
