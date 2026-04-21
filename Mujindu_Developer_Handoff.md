# Mujindu Project - Developer Handoff

Welcome to the Mujindu Farm & Resort project repository. This document serves as a guide to help you rapidly onboard, understand the existing files, and see the capacity of what we have built so far.

## 1. Project Context & Business Logic
**File:** `Mujindu_Business_Plan.md` (Located in the root project folder)

This markdown document is the single source of truth for the venture. It outlines:
- The regional economic context (Manganese mining, Luapula River access).
- The "Ghost Investor" 5-Hectare VIP Enclave structure.
- The agriculture and livestock logistics hub (Cassava/Beans, Bream fishing).
- Future roadmap and master planning for the resort.

*Action:* Read this first to understand the "why" and "what" before diving into the code.

## 2. Interactive Map Dashboard & Website
**Directory:** `frontend/`

We have built a high-fidelity, investor-facing React dashboard to visually allocate and map the property.
- **Tech Stack:** React, Vite, TypeScript, Deck.gl (for geographic 3D contour mapping), MapLibre.
- **Main Layout File:** `frontend/src/App.tsx`. Inside you will find:
  - Exact coordinates for the farm boundary outline (`FARM_OUTLINE`).
  - Coordinates for the 5ha VIP Enclave (`VIP_ENCLAVE`).
  - The map layers rendering the path from Chembe to the land.
  - The UI code rendering our website structure, statistics, and business model pitch.

### How to Run the Dashboard Locally:
1. Open your terminal and navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
4. Open your browser to the local URL (usually `http://localhost:5173`) to view the interactive 3D map and site layout.

## 3. Uploaded Assets & Styles
- **Styles:** We are utilizing raw CSS for targeted precision. Check `frontend/src/App.css` and `frontend/src/index.css`.
- **Assets:** Any logos, placeholder images, or iconography uploaded so far will be located in the `frontend/src/assets/` or `frontend/public/` directories.

## 4. Next Steps for Development
As the incoming developer, you are tasked to:
1. **Flesh out the File Structure:** Move the inline Deck.gl layer logic and React components from the monolithic `App.tsx` into an organized `src/components/` and `src/layers/` folder structure.
2. **Asset Integration:** Replace the placeholder asset brackets (e.g. `[Local Portrait 1]`) in the React code with finalized graphical assets.
3. **Continue Iteration:** Work with the business owner to finalize the investor interactions (pitch deck buttons, contact forms) and prepare the application for a live production deployment.

---
*Created automatically to facilitate seamless developer handoff.*
