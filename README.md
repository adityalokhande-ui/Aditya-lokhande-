<div align="center">

<!-- Animated Banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=IPL%20Dynamic%20Ads%20Integrator&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=35&desc=AI-Powered%20Live%20Stadium%20Ad%20Placement%20System&descAlignY=55&descSize=18"/>

<!-- Badges Row 1 -->
<p>
  <img src="https://img.shields.io/badge/Powered%20By-Gemini%20AI-4285F4?style=for-the-badge&logo=google&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
</p>

<!-- Badges Row 2 -->
<p>
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
  <img src="https://img.shields.io/badge/WebSocket-Real--time-FF6B35?style=for-the-badge&logo=websocket&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge"/>
</p>

<br/>

> **🏏 Revolutionizing IPL advertising with AI — placing the right brand, on the right surface, at the right moment.**

<br/>

</div>

---

## 🎯 What is This?

**IPL Dynamic Ads Integrator** is a full-stack AI system that detects trackable surfaces in live IPL cricket broadcasts — pitch zones, boundary boards, stumps, jerseys — and **seamlessly overlays contextually relevant brand advertisements in real time.**

No interruptions. No overlays blocking the game. Just smart, non-disruptive product placements powered by Google's Gemini AI.

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 🤖 **AI Slogan Generator** | Gemini AI crafts high-energy, match-context-aware ad slogans on the fly |
| 📡 **Real-time WebSocket Engine** | Live telemetry sync between server and client at every video frame |
| 🎯 **Surface Detection Simulation** | Tracks pitch zones, boundary boards, and player surfaces with confidence scoring |
| 📦 **Product & Campaign Manager** | Full CRUD system to manage brands, campaigns, budgets, and bid amounts |
| 📊 **Live Analytics Dashboard** | Impressions, clicks, revenue payout tracking per brand in real time |
| 🔑 **No-Key-in-Code Design** | API key entered securely via the UI — nothing ever committed to GitHub |
| 🌙 **Fallback Mode** | Works without an API key using smart procedural slogan generation |

---

## 🖥️ Tech Stack

```
Frontend          →  React 19 + TypeScript + Tailwind CSS 4 + Vite 6
Backend           →  Node.js + Express + WebSocket (ws)
AI Engine         →  Google Gemini API (@google/genai)
Dev Runtime       →  tsx (TypeScript execution without build step)
Build Tool        →  esbuild (production server) + Vite (frontend)
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v18 or higher — [Download here](https://nodejs.org)
- A free **Gemini API key** — [Get one at Google AI Studio](https://aistudio.google.com/apikey)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/ipl-dynamic-ads-integrator.git

# 2. Navigate into the project
cd ipl-dynamic-ads-integrator

# 3. Install all dependencies
npm install

# 4. Start the development server
npm run dev
```

### Open the App

```
http://localhost:3000
```

> The app runs fully without an API key in **fallback mode**. To unlock live AI slogans, enter your Gemini key in the Settings panel inside the app.

---

## 🔑 API Key Setup

This project is designed to be **100% safe to open-source** — your API key is never stored in any file.

### Option A — Enter via the UI *(Recommended for GitHub)*
1. Open the app at `http://localhost:3000`
2. Go to the **Settings** panel
3. Paste your Gemini API key
4. Click **Save Key** — it's stored in memory only for the session

### Option B — Local `.env.local` file *(For personal local dev)*
Create a `.env.local` file in the project root *(this file is gitignored)*:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

> ⚠️ **Never** put your API key in `.env`, `server.ts`, or any committed file.

---

## 📁 Project Structure

```
📦 ipl-dynamic-ads-integrator
├── 📄 server.ts              # Express + WebSocket backend server
├── 📄 vite.config.ts         # Vite configuration
├── 📄 tsconfig.json          # TypeScript configuration
├── 📄 package.json           # Dependencies and scripts
├── 📄 index.html             # App entry point
├── 📄 .env.local             # ← Your API key goes here (gitignored)
└── 📁 src/
    ├── 📄 main.tsx           # React app entry
    ├── 📄 database.ts        # In-memory database (products, campaigns, logs)
    └── 📁 utils/
        └── 📄 aiSimulatorData.ts   # Simulated frame detection data
```

---

## 🔌 API Reference

### REST Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/set-key` | Set Gemini API key at runtime |
| `GET` | `/api/key-status` | Check if an API key is currently active |
| `GET` | `/api/products` | List all products/brands |
| `POST` | `/api/products` | Add a new product |
| `PUT` | `/api/products/:id` | Update a product |
| `DELETE` | `/api/products/:id` | Delete a product |
| `GET` | `/api/campaigns` | List all campaigns |
| `POST` | `/api/campaigns` | Create a campaign |
| `POST` | `/api/ai/tagline` | Generate AI slogans via Gemini |
| `GET` | `/api/logs` | Fetch ad interaction logs |
| `POST` | `/api/logs/clear` | Clear all logs |

### WebSocket — `ws://localhost:3000/api/ws`

**Send from client:**
```json
{ "type": "sync_broadcast", "time": 42.5, "threshold": 0.70 }
```

**Receive from server:**
```json
{
  "type": "telemetry",
  "timestamp": 42.5,
  "sceneDescription": "Wide angle boundary shot",
  "cameraAngle": "wide",
  "detections": [...]
}
```

---

## 📜 Available Scripts

```bash
npm run dev      # Start development server (tsx + Vite HMR)
npm run build    # Build for production (Vite frontend + esbuild server)
npm run start    # Run production build
npm run lint     # TypeScript type checking
npm run clean    # Remove build artifacts
```

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. **Fork** this repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add: your feature description"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a **Pull Request**

---

## ⚠️ Disclaimer

This project is a **simulation and demonstration system** built for educational and portfolio purposes. It does not connect to real IPL broadcasts or official broadcasting infrastructure. All detection data is simulated.

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute.

---

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer"/>

**Built with ❤️ for IPL Season | Powered by Google Gemini AI**

⭐ *If this project helped you, consider giving it a star!* ⭐

</div>
