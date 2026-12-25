# Project Specification: Her Garden

Status: FINALIZED

## Goal
Create a working replica of [`Argupta99/creative-code-reels/her-garden`](https://github.com/Argupta99/creative-code-reels/tree/main/her-garden) in `D:\her-garden` ("enchanted-bloom-valley") with all three modes (`/?reel&code`, `/?reel`, and `/`), keeping `"for you"` and `"she loves flowers…"` unchanged, replacing `@arpita_techai` with `@Subhajit_mondal`, and ensuring smooth mobile performance and responsive layout.

## Architecture & Tech Stack
- **Build tool**: Vite (`vite` ^5.4.21, `@vitejs/plugin-react`, `vite-plugin-singlefile`)
- **Framework / 3D**: React 18, Three.js (`three` ^0.169.0), `@react-three/fiber` v8, `@react-three/drei` v9, `@react-three/postprocessing` v2 + `postprocessing`
- **State & Animation**: `zustand` ^5.1.0, `gsap` ^3.15.1
- **Fonts**: `@fontsource/cormorant-garamond`, `@fontsource/great-vibes`, `@fontsource/jetbrains-mono`, `@fontsource/manrope`
- **Optional Export**: `render.py`

## Customizations & Mobile Optimizations
- Firefly sky text: `"for you"` (unchanged), scaled cleanly for narrow portrait screens
- Reel POV text: `"she loves flowers…"` / `"so I coded her a garden that never wilts"` (unchanged)
- Watermark & status bar handle: `@Subhajit_mondal`
- Auto-detected mobile quality (`low` preset on phones with `multisampling={0}`, capped DPR, tuned grass/sprite/particle counts, `preserveDrawingBuffer` only during `?render`)
- Responsive `SCENE_H`, `CodeEditor`, and `ReelOverlay` sizing for mobile screens
- Multi-touch-safe `CameraDirector` (1-finger look/tap, 2-finger walk) and `100dvh` mobile viewport

## Verification Criteria
1. `npm run build` succeeds cleanly with zero errors.
2. Desktop and mobile viewport sizes (`390x844`) for `/`, `/?reel`, and `/?reel&code` load cleanly in browser with zero console/page errors.
