## Summary

Describe the purpose of this pull request and link any related issues (e.g. `Closes #1`).

## Changes Made

- ...

## Scope & Modalities Touched

- [ ] Frontend Core Spec / SafeTensors / Graph (`spec.ts`, `mapping.ts`, `tensors.ts`, `api.ts`)
- [ ] Semantic 2D Engine (`engine/semantic/*`)
- [ ] Three.js WebGL2 3D & Flow Simulation (`Scene3DCanvas.tsx`, `scene3dModels.ts`, `flowSimulation.ts`)
- [ ] Application UI & Styles (`App.tsx`, `DiagramView.tsx`, `style.css`, `Icons.tsx`)
- [ ] Backend Parity (`backend/app/*`)
- [ ] Documentation / Build / Tests / CI

## Verification Checklist

- [ ] `npm run check` passes locally (hygiene, typecheck, `vitest run`, `vite build`, bundle budget, backend `compileall`/`pytest`)
- [ ] `npm run check:all` passes when UI, 3D WebGL2 shaders, or camera flow changed (`e2e_webgl_smoke.py`)
- [ ] Zero fabricated parameter counts or masks (verified vs config estimate provenance preserved)
- [ ] Zero Unicode emojis in `frontend/src/**` and `backend/app/**`
