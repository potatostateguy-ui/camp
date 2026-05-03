# 🛻 TrailBlazer — Offroad & Camp Finder

A Progressive Web App (PWA) for finding offroad trails, camping spots, overlooks, water sources, and more — with offline map downloading.

---

## 📱 How to Install on Android (like a real app)

1. Open **Chrome** on your Android phone
2. Open the `index.html` file (or host it — see below)
3. Tap the **3-dot menu** (top right)
4. Tap **"Add to Home screen"**
5. Tap **Add** → it now appears on your home screen like a native app!

---

## 🌐 Hosting Options (to use it anywhere)

### Option A — Cloudflare Pages (Free, Recommended)
1. Upload the 3 files (`index.html`, `sw.js`, `manifest.json`) to a GitHub repo
2. Go to [pages.cloudflare.com](https://pages.cloudflare.com)
3. Connect your repo → deploy
4. Share the URL with anyone

### Option B — Open Locally on Android
1. Copy all 3 files to your phone storage
2. Open in Chrome via Files app → tap `index.html`
3. Install to home screen from Chrome menu

### Option C — Local Network (Homelab / ZimaOS)
Serve from your NAS or ZimaOS with any static file server:
```bash
# Python
python3 -m http.server 8080 --directory ./trailblazer

# Or drop into ZimaOS web root
```

---

## 🗺 Features

- **Real trail & camp data** from OpenStreetMap via Overpass API
- **3 map layers**: Topo, Satellite, Street
- **Filter by type**: Trails, Offroad, Camping, Water, Overlooks
- **Location search** — geocoded via Nominatim
- **GPS locate** — find spots near your current location
- **Offline map caching** — download map tiles for an area
- **Save spots** — star your favorites, stored on device
- **Navigate** — opens Google Maps directions
- **Works offline** — service worker caches app + tiles

---

## 📁 Files
| File | Purpose |
|------|---------|
| `index.html` | Full app (map, search, UI) |
| `sw.js` | Service worker (offline support) |
| `manifest.json` | PWA install config |

---

Built with Leaflet.js + OpenStreetMap + Overpass API. No account required.
