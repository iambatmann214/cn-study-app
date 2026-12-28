# NetCraft — Computer Networks Mobile Study App (PWA)

A clean, eye-friendly **dark-mode** Progressive Web App (PWA) built to help you learn **Computer Networks** in **simple, easy-to-understand English** — during college breaks, commutes, or late-night study!

It is zero-build (pure HTML, CSS, JavaScript, and SVG), so it hosts effortlessly on **GitHub Pages** and installs directly on your **Android** or **iPhone** home screen with **full offline support**.

## ✨ Key Features

- **Starts Right Where You Stopped** — Automatically saves the exact topic and scroll position when you switch apps or close the browser, and reopens right there next time!
- **Simple, Clear English** — All 4 volumes (Chapters 1–10) rewritten for effortless reading with everyday analogies, comparison tables, common mistakes, cloud & AI notes, and tap-to-reveal interview Q&As.
- **Eye-Friendly Dark Mode** — Soft Slate dark theme by default, plus **Midnight** (OLED) and **Warm** (reduced blue light) shades and adjustable text size (`14px`–`20px`).
- **Crisp Dark-Mode Diagrams** — Clean SVG visuals for Client–Server vs P2P, Network Topologies, OSI Encapsulation, Stop-and-Wait vs Sliding Window, DHCP DORA, DNS Hierarchy, TCP 3-Way/4-Way Handshake, TLS Handshake, and a complete Cloud Request Journey.
- **Interactive Tools & Quizzes** — Offline CIDR/Subnetting Calculator (including AWS `-5` usable IPs), Port Number cheat sheet, instant Search, Bookmarks, and Chapter Quizzes.
- **Works Offline** — Service Worker caches everything so you can read even without mobile data or Wi-Fi.

## 🚀 Deploy Free to GitHub Pages (3 Minutes)

1. Go to [github.com](https://github.com) and create a **new public repository** (e.g., `cn-study-app`).
2. Upload all files from this folder (preserving `css/`, `js/`, `icons/`, `index.html`, `manifest.json`, `sw.js`, `.nojekyll`), **or** push via Git:
   ```bash
   git init
   git add .
   git commit -m "Initial NetCraft CN study app"
   git branch -M main
   git remote add origin https://github.com/<your-username>/cn-study-app.git
   git push -u origin main
   ```
3. In your repository on GitHub, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, pick **Deploy from a branch**.
5. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
6. Wait ~60 seconds. Your app will be live at:
   `https://<your-username>.github.io/cn-study-app/`

## 📲 Install on Your Mobile Phone

- **Android (Chrome / Edge / Brave):** Open your GitHub Pages link → tap the **Install** banner (or tap `⋮` menu → **Install app / Add to Home screen**).
- **iPhone (Safari):** Open your GitHub Pages link in Safari → tap the **Share** button (`□↑`) → **Add to Home Screen**.

Once installed, it launches full-screen like a real mobile app, works offline, and opens straight back to where you stopped reading!
