# Project Specification: Her Garden

Status: FINALIZED

## Goal
Create a working replica of [`Argupta99/creative-code-reels/her-garden`](https://github.com/Argupta99/creative-code-reels/tree/main/her-garden) in `D:\her-garden` ("enchanted-bloom-valley") with all three modes (`/?reel&code`, `/?reel`, and `/`), keeping `"for you"` and `"she loves flowers…"` unchanged and replacing `@arpita_techai` with `@Subhajit_mondal`.

## Architecture & Tech Stack
- **Build tool**: Vite (`vite` ^5.4.21, `@vitejs/plugin-react`, `vite-plugin-singlefile`)
- **Framework / 3D**: React 18, Three.js (`three` ^0.169.0), `@react-three/fiber` v8, `@react-three/drei` v9, `@react-three/postprocessing` v2 + `postprocessing`
- **State & Animation**: `zustand` ^5.1.0, `gsap` ^3.15.1
- **Fonts**: `@fontsource/cormorant-garamond`, `@fontsource/great-vibes`, `@fontsource/jetbrains-mono`, `@fontsource/manrope`
- **Optional Export**: `render.py`

## Customizations
- Firefly sky text: `"for you"` (unchanged)
- Reel POV text: `"she loves flowers…"` / `"so I coded her a garden that never wilts"` (unchanged)
- Watermark & status bar handle: `@Subhajit_mondal` (in `src/night/Reel.jsx` and `src/night/CodeEditor.jsx`)

## Verification Criteria
1. `npm install` succeeds cleanly in `D:\her-garden`.
2. `npm run build` succeeds cleanly with zero errors.
3. All three modes (`/`, `/?reel`, `/?reel&code`) load in the browser without console/page errors and render the 3D scene and `@Subhajit_mondal` watermark.
