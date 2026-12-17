# AI GUARD — Prototype v0.1.0

Created & founded by **Arijit**.

A mobile-friendly, installable static web prototype for digital-safety awareness.

## Features that work in this prototype
- URL heuristic checker (offline pattern checks; not a live malware scan)
- Scam-message wording checker
- Local file metadata inspection and SHA-256 hash where Web Crypto is available
- Local incident notes stored in this browser's localStorage
- JSON export of saved notes
- Responsive layout and basic PWA service worker

## Important limitations
This is **not** a production deepfake detector. It does not use trained image/video/audio models, live URL reputation feeds, user accounts, a remote database, automatic reporting, or enforcement/takedown features. Results are not proof of authenticity, fraud, or wrongdoing. Never treat a low-risk result as proof of safety.

## Run locally
Open `index.html` in a modern browser. For PWA/service-worker testing, serve the folder over localhost or HTTPS.

## Free static hosting with GitHub Pages
1. Create a GitHub account and a new public repository named `ai-guard`.
2. Upload the contents of this folder to the repository root (not the ZIP file itself).
3. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish. The URL will be shown in Settings → Pages.
5. On iPhone Safari, open the published URL → Share → Add to Home Screen.

GitHub's interface and availability may change. A custom domain is optional and is not included in the free setup.

## Production roadmap
- Add a secure backend and database with access controls.
- Integrate licensed image/video/audio detection APIs behind server-side secrets.
- Add live URL reputation checks using services whose terms allow the intended public use.
- Add rate limits, file size limits, malware-safe file handling, retention/deletion controls, privacy policy, abuse prevention and human review.
- Independently evaluate false positives/negatives before public launch.

## Branding
The About section and footer identify Arijit as creator/founder. Use the exact name/brand you want published before launching publicly.
