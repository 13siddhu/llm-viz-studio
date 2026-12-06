## Summary

Describe the purpose of this pull request and link any related issues.

## Changes Made

- ...

## Scope & Modalities Touched

- [ ] Frontend Core Spec / SafeTensors / Graph (`spec.ts`, `mapping.ts`, `tensors.ts`, `api.ts`)
- [ ] Semantic 2D Engine (`engine/semantic/*`)
- [ ] Three.js WebGL2 3D & Flow Simulation (`Scene3DCanvas.tsx`, `scene3dModels.ts`, `flowSimulation.ts`)
- [ ] Application UI & Styles (`App.tsx`, `DiagramView.tsx`, `style.css`, `Icons.tsx`)
- [ ] Backend Parity (`backend/app/*`)
- [ ] Documentation / Build / Tooling

## Verification Checklist

- [ ] `npm --prefix /home/harsh/coding/llm-viz-studio test` passes (`vitest run`)
- [ ] `npm --prefix /home/harsh/coding/llm-viz-studio run build` passes (`tsc -b && vite build`)
- [ ] `pytest` passes in `backend/` (when backend files are touched)
- [ ] Zero fabricated parameter counts or masks (verified vs config estimate provenance preserved)
- [ ] Zero Unicode emojis in `frontend/src/**` and `backend/app/**`
