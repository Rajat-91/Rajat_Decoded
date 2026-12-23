# Rajat / Decoded
React + TypeScript + Vite portfolio. Node.js 20+ recommended.

Run `npm install`, then `npm run dev`. Production: `npm run build`, deploy `dist` to Vercel (Vite preset).

Features: interactive technology-to-project filtering, Decode annotations, theme toggle, project dialogs, keyboard navigation palette (Ctrl/Cmd+K), responsive layout, profile links and resume viewer.

Content is based on supplied resumes and earlier project descriptions. Statistics are static resume snapshots, not live API data. Project diagrams are conceptual illustrations, not verified deployment diagrams. No photo or actual project screenshots were supplied. Edit `src/main.tsx` to update project details and links; edit `src/style.css` for visual design. Review `public/resume.pdf` before publishing: it contains an older email address and should be replaced with your current public resume. No backend or credentials needed.

## V2: Decode Lab
Enable Decode Mode and scroll below the hero metrics. The five explorer tabs provide project context, selectable conceptual architecture stages, timed illustrative simulations, technology filtering, and a real portfolio source excerpt. Project repository code is not included or verified. No external API calls are made by simulations.

## V3.0
Decode Mode now includes a DOM-region inspector with pin/clear, simulation play/pause/speed controls, animated links, and a telemetry section. GitHub public API data is cached locally for 15 minutes; refresh can encounter public API rate limits. LeetCode is a profile link and clearly labeled resume snapshot, not a live API integration. Architecture simulations remain illustrative. The inspector uses authored region descriptions, not React runtime internals.

## V4
Native CSS motion, session-only skippable intro, scroll progress and reveals, animated schematic, project hover states and case-study overlays with direct repository links. No additional packages. Case studies are based on supplied descriptions and prior project information; diagrams are conceptual, not source-audited. No live demo URLs or screenshots invented. RaftLab is included as an exploratory project. Test locally with npm run dev and npm run build.

## V5 signature experience
Native CSS/SVG and React, no new packages. Identity particle interaction, conceptual exploded layer stack, five illustrative project sequences with replay, scroll circuit and local command terminal. These are not live project executions. Build and browser verification required locally.

## V5.1 identity refinement
Restores the original V4 SVG identity, orbit and scanner. Decode Mode retains conceptual exploded layers. Project sequences, circuit and terminal are unchanged. No new dependencies.

## V6
Hash-addressable project pages (`#build/EventPulse` etc.), interactive conceptual node explorer, searchable keyboard command palette. No new dependencies. Architecture is illustrative, not source-audited. V5.1 identity retained unchanged. Screenshots and live LeetCode data not included.

## V7
Dependency atlas uses existing portfolio stack mappings (not repository analysis). GitHub explorer retrieves up to 100 public repositories, caches for 15 minutes, supports search and hiding forks. Decode inspector shows viewport coordinates and dimensions; pinned values are snapshots. Local diagnostics display viewport, pixel ratio and motion preference. LeetCode remains a profile link and resume snapshot. No added dependencies.

## V8.0
Adds active-section navigation, engineering timeline, keyboard focus styles, mobile refinements, frame-throttled pointer effects, favicon and SEO metadata. Copy the complete source (including index.html and public/favicon.svg). Live LeetCode, real screenshots, absolute social preview image URL and browser audit remain pending. No new dependencies.

## V9 deployment
Import the repository into Vercel as Vite. Run npm install and npm run build locally first. The /api/leetcode serverless function is available on Vercel (or via Vercel CLI dev), not plain Vite dev. LeetCode uses an unofficial public GraphQL endpoint which may block requests; the UI falls back to the labelled résumé snapshot. Add project screenshots using public/screenshots/README.txt. Architecture and case studies remain description-based, not source-audited. After deployment, add the actual canonical URL and absolute social image URL to index.html. No credentials required.
