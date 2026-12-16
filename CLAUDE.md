# Zynex Studio — Project Guidelines

## Monorepo Structure

- `src/`: React + TypeScript + Vite + Shadcn UI (Organization portal in `src/sections/` & `/studio` workspace in `src/studio/`).
- `packages/ui`: Shared dark-mode design tokens (`packages/ui/src/styles/tokens.css`) synced with Shadcn preset `b38Bq4SeW`.
- `packages/parts-library`: Standardized hardware definitions (pin coordinates, specs, 2D/3D metadata).
- `services/api`: Go backend service (REST/WebSocket, project persistence, BOM & panel engine).

## Modular Skills & References (Read Before Acting)

- When building or editing the organization landing page (`src/sections/`, `Navbar`, `Hero`): read `.claude/skills/landing-spline-ui/SKILL.md` and `docs/design-reference.md` first.
- When building or editing the 2D hardware canvas (`src/studio/`): read `.claude/skills/hardware-canvas-2d/SKILL.md` first.

## Design & Anti-Slop Rules

- Use only semantic tokens from `packages/ui` (`bg-background`, `bg-card`, `bg-primary`, `border-border`, `text-foreground`, `text-muted-foreground`). Never hardcode random colors.
- Visual hierarchy comes from typography (`Manrope` + `font-mono`), spacing, surface elevation, and `1px` hairline borders—avoid decorative glow blobs or heavy drop shadows.
- Keep organization/marketing pages strictly separated from `src/studio/` simulation state.

## Verification

- Frontend: `pnpm build`
- Backend: `cd services/api && go vet ./... && go test ./...`
