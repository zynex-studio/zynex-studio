# Zynex Studio — Project Guidelines

## Monorepo Structure
- `apps/web`: React + TypeScript + Vite + Shadcn UI (Organization portal & `/studio` 2D/3D workspace).
- `packages/ui`: Shared Shadcn UI primitives and dark-mode design tokens.
- `apps/api`: Go backend service (REST/WebSocket, project persistence, BOM & panel engine).
- `packages/parts-library`: Standardized hardware definitions (pin coordinates, specs, 2D/3D metadata).

## Design & Anti-Slop Rules
- Always use design tokens and primitives from `packages/ui`. Never hardcode random colors.
- Visual hierarchy comes from typography, spacing, surface elevation, and hairline `1px` borders—avoid decorative glow blobs or heavy drop shadows.
- Write concise, technical, domain-accurate copy (IoT, PLC, 24VDC, Ladder, BOM, DIN rail). Avoid generic SaaS marketing clichés.
- Keep organization/marketing pages strictly separated from `apps/web/src/studio/` simulation state.

## Engineering Rules
- Separate component visual rendering (SVG) from pin coordinate & electrical metadata (`packages/parts-library`).
- Verify changes with `pnpm --filter web build` and `go test ./...` inside `apps/api`.
