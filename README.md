# iOS 27 — Liquid Glass

A beautiful, fully interactive **browser-based iOS 27 simulator** featuring Apple's Liquid Glass design language.

![Liquid Glass Preview](https://img.shields.io/badge/iOS-27-blue) ![Pure HTML/CSS/JS](https://img.shields.io/badge/Stack-HTML%2FCSS%2FJS-green) ![No dependencies](https://img.shields.io/badge/Dependencies-None-success)

## ✨ Features

- **Liquid Glass** material with live strength slider (Ultra Clear → Fully Tinted)
- Soft SVG app icons (no emojis)
- Dynamic Island — drag left/right to expand and reveal power button
- Full **Control Center** (connectivity, media, brightness, volume, Focus, Orientation, Mirroring, Flashlight + quick actions)
- **Notification Center**
- **Widgets** system (Weather, Clock, Calendar)
- **Settings** with:
  - Wallpaper picker (5 liquid gradients)
  - Face ID & Passcode
  - Liquid Glass strength control
  - Standard iOS settings groups
- Working apps: Calculator, Notes (persistent), Phone, Messages, Safari, Music, Camera, Weather, Clock, Photos + more
- Status bar, Home indicator, multi-page home screen, dock
- Touch + mouse support
- Fully responsive (works on phone & desktop)

## 🚀 Live Demo / Deploy on GitHub Pages

1. Fork or upload this repository to your GitHub account
2. Go to **Settings → Pages**
3. Under **Source**, select **Deploy from a branch**
4. Choose branch `main` and folder `/ (root)`
5. Click **Save**

Your site will be available at:
```
https://YOUR_USERNAME.github.io/REPO_NAME/
```

## 📁 Project Structure

```
ios27-os/
├── index.html      # Main entry
├── styles.css      # Liquid Glass styles + layout
├── app.js          # All logic, apps, gestures, icons
└── README.md
```

No build step. No frameworks. Just open `index.html` or host the folder.

## 🎮 Controls

| Action                    | How                                      |
|---------------------------|------------------------------------------|
| Unlock                    | Click lock screen or swipe up            |
| Dynamic Island            | Drag left or right → expands + power btn |
| Control Center            | Drag from top-right                      |
| Notification Center       | Drag from top-left                       |
| Open app                  | Tap icon                                 |
| Go Home                   | Swipe up from bottom / back button       |
| Lock device               | Power button (side) or Island power btn  |
| Change wallpaper          | Settings → Wallpaper                     |
| Adjust glass strength     | Settings → Liquid Glass Strength         |

## 🛠 Local Development

Just open `index.html` in any modern browser (Chrome, Safari, Firefox, Edge).

Or serve it:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## License

MIT — do whatever you want with it.

---

Built with ❤️ to recreate the iOS 27 Liquid Glass experience in the browser.
