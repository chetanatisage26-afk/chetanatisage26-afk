# Chetana — Beyond the Code

A responsive 3D-inspired developer portfolio for **Chetana Tisage**, built with HTML, CSS, JavaScript, and Three.js.

## Features
- Interactive Three.js starfield with pointer and scroll response
- Purple/cyan galaxy visual direction
- Responsive navigation and layouts
- Animated skill orbit and project presentation cards
- GitHub stats cards
- Reduced-motion accessibility support
- GitHub Pages deployment ready

## Run locally
This project uses ES modules, so run it through a local server (not by opening `index.html` directly).

### Option 1: VS Code
1. Open this folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` → **Open with Live Server**.

### Option 2: Python
```bash
python -m http.server 5500
```
Then open `http://localhost:5500`.

## Publish with GitHub Pages
1. Create a repository, for example `chetana-3d-universe`.
2. Upload all files and folders from this project to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. Your site will be published at `https://YOUR-USERNAME.github.io/chetana-3d-universe/`.

## Add it to your GitHub profile
In your profile README, add:
```md
## 🌌 My Digital Universe
[![Explore my 3D portfolio](https://img.shields.io/badge/ENTER_MY_3D_UNIVERSE-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white)](https://YOUR-USERNAME.github.io/chetana-3d-universe/)
```

## Personalize before publishing
- Replace `assets/chetana-portrait.webp` with the portrait you want to display (keep the same filename).
- Verify every project description and technology list matches the current state of your repositories.
- Add live demo links only when the projects are deployed.
- The GitHub stats images use the username `chetanatisage26-afk`; change it in `index.html` if needed.

## Notes
- Three.js and Google Fonts are loaded from CDNs, so an internet connection is needed for those enhancements.
- GitHub stats images are served by external services and may occasionally be unavailable.
