# 🌍 DisasterWatch

> **Real-time disaster response dashboard** — live satellite data, AI risk analysis, WebSocket updates, and NGO coordination in one platform.

![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-React%2018%20%2B%20Node.js%20%2B%20TypeScript-blue?style=flat-square)
![Map](https://img.shields.io/badge/Map-Leaflet%20%2B%20CartoDB-green?style=flat-square)
![AI](https://img.shields.io/badge/AI-Claude%20Sonnet-purple?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-Vercel%20%2B%20Railway-black?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

---

## 📸 Screenshots

> _Coming soon — dashboard, event detail panel, NGO coordination panel._

---

## 🚀 What is DisasterWatch?

DisasterWatch is a **production-ready, real-time disaster monitoring platform** that aggregates live public disaster data from NASA, USGS, GDACS, and OpenWeatherMap — streams events via WebSocket — and uses **Claude AI** to generate instant risk assessments. NGO teams can coordinate rescue operations directly in the app and export PDF situation reports.

### ✨ Key Features

- 🗺️ **Interactive dark map** — Leaflet + CartoDB dark tiles, 6 overlay types
- 🌋 **Live disaster data** — NASA wildfires, USGS earthquakes, GDACS multi-hazard, OpenWeatherMap
- ⚡ **Real-time WebSocket** — events sync across all connected clients instantly
- 🔁 **Auto-refresh every 60 seconds** — node-cron polling loop
- 🤖 **Claude AI risk analysis** — per-event risk summaries cached in Redis
- 🔔 **Push notifications** — Web Push API + service worker on Critical events
- 📍 **Geolocation alerts** — notifies when a disaster is within 100km of your location
- 🏥 **NGO Coordination Panel** — add rescue teams, assign zones, see pins live on map
- 📄 **PDF situation reports** — export team + event data as jsPDF report
- 📱 **PWA** — installable on mobile, offline cached map

---

## 🗂️ Project Structure

```
disasterwatch/
├── client/                         # React 18 + TypeScript + Vite + Tailwind
│   ├── public/
│   │   ├── manifest.json           # PWA manifest
│   │   ├── sw.js                   # Service worker (push notifications)
│   │   └── icons/                  # wildfire, flood, earthquake, cyclone icons
│   ├── src/
│   │   ├── components/             # MapView, SidebarPanel, FilterBar, EventDetailPanel...
│   │   ├── overlays/               # 6 Leaflet overlay components
│   │   ├── hooks/                  # useDisasterFeed (WebSocket), useGeolocation
│   │   ├── store/                  # Zustand: disasterStore, ngoStore, uiStore
│   │   ├── services/               # riskAnalysisService (Claude), alertService (Push)
│   │   ├── modules/ngo/            # reportExporter (jsPDF)
│   │   ├── types/                  # DisasterEvent, SeverityLevel, RiskSummary, RescueTeam
│   │   └── App.tsx                 # Routes: / (map), /alerts, /ngo
│   └── stitch-exports/             # Google Stitch UI prototypes (4 screens)
│
├── server/
│   ├── ingestion/
│   │   ├── firmsService.ts         # NASA FIRMS wildfire CSV
│   │   ├── usgsService.ts          # USGS GeoJSON earthquakes
│   │   ├── gdacsService.ts         # GDACS RSS XML
│   │   ├── weatherService.ts       # OpenWeatherMap extreme weather
│   │   └── dataIngestionService.ts # Normalize all → DisasterEvent[]
│   ├── websocket.ts                # WS server: NEW_EVENT, UPDATE_EVENT, CLEAR_EVENT
│   └── index.ts                    # Express + node-cron 60s loop
│
├── CLAUDE.md                       # Architecture reference (for Claude Code)
├── .env.example
├── docker-compose.yml
└── README.md
```

---

## 🛰️ Data Sources

| Source | Data | Auth |
|--------|------|------|
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/api) | 🔥 Wildfire satellite data (CSV) | Free API key |
| [USGS Earthquake API](https://earthquake.usgs.gov/fdsnws/event/1) | 🌋 Real-time earthquakes | **No key needed** |
| [GDACS RSS](https://gdacs.org/xml/rss.xml) | 🌊 Multi-hazard events (XML) | **No key needed** |
| [OpenWeatherMap](https://openweathermap.org/api) | 🌀 Extreme weather / cyclones | Free tier |
| [OpenStreetMap Overpass](https://overpass-api.de) | 🏥 Hospitals + evacuation routes | **No key needed** |

> ✅ **All disaster data is 100% public.** No personal data is collected or tracked.

---

## 🤖 AI Risk Analysis

DisasterWatch uses **Anthropic Claude** (`claude-sonnet-4-6`) to generate structured risk summaries for every disaster event:

- Overall risk level: **Critical / High / Medium / Low**
- Plain-text risk summary
- Recommended public actions
- Cached in **Redis (Upstash)** per `eventId` with 24-hour TTL — never calls the API twice for the same event.

---

## 🗺️ Map Overlays (6 Types)

| Overlay | Style | Data Source |
|---------|-------|-------------|
| 🔴 Wildfire | Red CircleMarkers, radius = brightness/100 × 20 | NASA FIRMS |
| 🟠 Earthquake | Orange circles, radius = magnitude × 8 | USGS |
| 🔵 Flood | Blue polygon fill, 35% opacity | GDACS |
| 🟢 Hospital | Green cross DivIcon | OSM Overpass |
| 💚 Evacuation Route | Dashed green Polyline 3px | OSM Routing |
| ⚪ Rescue Team | White pin DivIcon with team initials | NGO Store |

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + TypeScript + Tailwind CSS |
| Map | **Leaflet + react-leaflet** (CartoDB dark tiles — free!) |
| State | **Zustand** (`disasterStore`, `ngoStore`, `uiStore`) |
| Backend | Node.js 20 + Express.js + TypeScript |
| WebSocket | `ws` library |
| Scheduling | `node-cron` (60-second polling loop) |
| XML Parsing | `fast-xml-parser` (GDACS RSS) |
| AI | Anthropic Claude API (`@anthropic-ai/sdk`) |
| Cache | **Redis via Upstash** (free, 10K req/day) |
| Database | PostgreSQL + PostGIS (Railway) |
| Push Alerts | Web Push API + VAPID keys |
| PDF Export | `jsPDF` |
| Build | Vite |
| Deploy FE | **Vercel** |
| Deploy BE | **Railway** (Node + WebSocket + PostgreSQL + Redis) |

---

## ⚙️ Local Setup

### Prerequisites
- Node.js 20+
- An [Upstash Redis](https://upstash.com) account (free tier)
- [NASA FIRMS API key](https://firms.modaps.eosdis.nasa.gov/api) (free)
- [OpenWeatherMap API key](https://openweathermap.org/api) (free tier)
- [Anthropic API key](https://console.anthropic.com) (paid)

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/disasterwatch.git
cd disasterwatch
```

### 2. Install dependencies

```bash
# Install client deps
cd client && npm install

# Install server deps
cd ../server && npm install
```

### 3. Set up environment variables

```bash
cp .env.example .env
```

Fill in your `.env`:

```env
# Server
PORT=3001
ANTHROPIC_API_KEY=sk-ant-...
NASA_FIRMS_API_KEY=your_firms_key
OPENWEATHER_API_KEY=your_owm_key
REDIS_URL=rediss://...upstash.io:PORT
REDIS_TOKEN=your_upstash_token
VAPID_PUBLIC_KEY=your_vapid_public
VAPID_PRIVATE_KEY=your_vapid_private

# Client (Vite)
VITE_API_URL=http://localhost:3001
VITE_WS_URL=ws://localhost:3001
```

> 💡 Generate VAPID keys with: `npx web-push generate-vapid-keys`

### 4. Run locally

```bash
# Terminal 1 — Start backend
cd server && npm run dev

# Terminal 2 — Start frontend
cd client && npm run dev
```

Open [http://localhost:5173](http://localhost:5173) 🎉

---

## 🌐 Deployment

### Frontend → Vercel

```bash
cd client && vercel --prod
# Set env var: VITE_WS_URL=wss://your-railway-backend.railway.app
```

### Backend → Railway

1. Connect your GitHub repo to [Railway](https://railway.app)
2. Add **PostgreSQL** + **Upstash Redis** add-ons (one-click)
3. Set all server env vars in Railway dashboard
4. Deploy — WebSocket support is included out of the box

---

## 🧪 Testing

```bash
# Run all Jest tests
cd server && npm test

# TypeScript check (client)
cd client && npx tsc --noEmit

# Lighthouse audit (production build)
cd client && npm run build && npx serve dist
# Open Chrome DevTools → Lighthouse → Run audit (target: 90+)
```

---

## 📋 Manual Test Checklist

- [ ] All 6 map overlays toggle on/off with FilterBar
- [ ] Click event → EventDetailPanel opens → AI risk summary loads
- [ ] AI summary cached on 2nd click (instant, no API call)
- [ ] WebSocket: 2 browser tabs sync simultaneously
- [ ] NGO panel: add team → pin appears on map → assign disaster zone
- [ ] PDF export downloads with correct timestamp + event data
- [ ] Push notification fires on **Critical** severity event
- [ ] Geolocation alert triggers within 100km
- [ ] Data auto-refreshes every 60 seconds (check browser console)
- [ ] Lighthouse Performance **90+**
- [ ] PWA installable (Install button in Chrome address bar)
- [ ] Offline mode: cached map still loads

---

## 🗓️ Build Plan

| Phase | Days | Hours | Focus |
|-------|------|-------|-------|
| 1 — Foundation | Day 1–8 | ~14h | Stack · Architecture · Stitch UI screens · Scaffold |
| 2 — Core Build | Day 9–22 | ~26h | Leaflet map · 6 overlays · 5 data sources · WebSocket |
| 3 — AI Layer | Day 23–28 | ~11h | Claude API · Redis cache · Push alerts · Geolocation |
| 4 — NGO + Polish | Day 29–35 | ~13h | NGO panel · PDF export · Error handling · Mobile |
| 5 — Testing | Day 36–39 | ~7h | Jest · Lighthouse 90+ · PWA · Offline |
| 6 — Launch | Day 40–42 | ~5h | Deploy · README · Demo video · NGO outreach |
| **Total** | **42 days** | **~75h** | |

---

## 🤝 NGO Partners (Outreach Target)

- NDRF (National Disaster Response Force, India)
- Red Cross India
- iSAR India

---

## 📄 License

MIT — see [LICENSE](LICENSE).

---

## 🙏 Credits

| Resource | Credit |
|----------|--------|
| Wildfire data | NASA FIRMS / EOSDIS |
| Earthquake data | U.S. Geological Survey (USGS) |
| Multi-hazard alerts | GDACS / JRC European Commission |
| Weather data | OpenWeatherMap |
| Hospital locations | OpenStreetMap contributors |
| AI analysis | Anthropic Claude |
| Map tiles | CartoDB / CARTO (free dark theme) |

---

> 💬 *Built with Google Antigravity · Claude Code · Google Stitch*  
> ⭐ Star this repo if you find it useful!
