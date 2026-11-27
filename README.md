# ATM Nexus v1.0 — Functional Prototype

**Creator:** Abdussalam Tahir Malumfashi  
**Organisation:** ATM Digital Solutions & Services  
**Slogan:** One Intelligence. Unlimited Possibilities.

## Included in this prototype
- Responsive web application interface for mobile and desktop.
- Home dashboard and navigation.
- English, Hausa and Arabic label switching (Arabic right-to-left layout).
- Light and dark themes.
- Local project creation and deletion using browser storage.
- Learning-plan starter outline.
- Local rule-based assistant examples (not a connected AI model).
- Service worker and basic offline app-shell caching.

## Important limitations
This is a front-end prototype, not a finished global platform. It does not yet include real user accounts, cloud database synchronisation, live AI/API integration, public profiles, messaging, payments or verified opportunity listings. Projects are stored only in the current browser on the current device. Clearing browser data may remove them.

## Run locally
Open `index.html` in a browser for basic testing. Service-worker offline installation requires serving the folder through localhost or HTTPS.

## Publish with GitHub Pages
1. Create a public repository named `ATM-NEXUS` in account `atm515448`.
2. Upload all files in this folder to the repository root.
3. In repository Settings → Pages, select Deploy from a branch, choose `main` and `/ (root)`, then Save.
4. After deployment, open `https://atm515448.github.io/ATM-NEXUS/`.

## Next engineering milestones
1. Add automated tests and improve accessibility.
2. Design a secure backend and database rules.
3. Connect a real AI provider through a server-side API (never expose secret API keys in browser JavaScript).
4. Add secure authentication and cloud-synced projects.
5. Add collaboration with moderation, reporting and privacy controls.
6. Package a desktop build and validate Android installation.

Do not describe planned capabilities as implemented until they have been built and tested.
