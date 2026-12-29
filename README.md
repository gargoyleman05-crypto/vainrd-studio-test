# Vainrd Studio — GitHub Pages phone test

Static preview only: full-screen 3D Studio garage scene for testing look/feel on a phone.
No save editing, no Xbox sign-in, no Cloud PC. Those stay in the local Vainrd app.

Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage)
Vainrd is a modified, unofficial fork. Garage scene is original (Blender-scripted, no Rockstar assets).

## Publish (needs Rondo's GitHub account + approval)
1. Create repo (suggested: `vainrd-studio-test`), public for free Pages
   (private-repo Pages needs a paid GitHub plan).
2. Push this folder to `main`.
3. Repo Settings → Pages → Source: GitHub Actions (workflow included),
   or Deploy from branch `main` / root.
4. Open `https://<username>.github.io/vainrd-studio-test/` on phone.

## Local test
`python3 -m http.server 8000` in this folder, open http://localhost:8000
