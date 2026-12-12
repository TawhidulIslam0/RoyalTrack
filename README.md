# RoyalTrack — Clash Royale Companion

[![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=flat&logo=Flutter&logoColor=white)](https://flutter.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-%23404d59.svg?style=flat&logo=express&logoColor=%white)](https://expressjs.com/)
[![Dio](https://img.shields.io/badge/Dio-5.7.0-%232563EB.svg?style=flat)](https://pub.dev/packages/dio)

RoyalTrack is a RoyaleAPI-inspired mobile companion app built with Flutter and a secure Node.js backend proxy. It connects directly to the official Clash Royale API, allowing players to look up detailed statistics, review battle logs, inspect clan rosters, browse card catalogs, build and manage custom decks, and view global leaderboards.

## ✨ Features

- **Home Dashboard:** Quick shortcuts and saved favorite player/clan tags for fast access.
- **Player Lookup:** Deep player stats lookup including trophies, current battle deck, associated clan, and a recent battle log.
- **Clan Lookup:** Inspect clan descriptions, badges, war trophies, and full member rosters.
- **Card Catalog:** Comprehensive card database searchable and filterable by name, rarity, evolutions, champions, and tower troops.
- **Local Deck Builder:** Construct custom 8-card decks with real-time average elixir calculation, local storage saving/loading, and manual text sharing.
- **Favorites Management:** Star/bookmark favorite player and clan tags locally using `SharedPreferences`.
- **Rankings:** Browse regional player and clan leaderboards.
- **Settings & Diagnostics:** Configure the proxy backend URL, test API connection health on the fly, toggle dark/light themes, and clear local cache.
- **Robust Error Handling:** Clean loading indicators, clear error banners, retry flows, and empty state handlers.

---

## 📚 Tech Stack

### Mobile App (Flutter)
- **Framework:** Flutter (`>=3.4.0 <4.0.0`)
- **HTTP Client:** `dio` for high-performance API requests with timeouts.
- **Local Persistence:** `shared_preferences` for themes, favorite tags, and saved deck configurations.
- **Utilities:** `intl`, `url_launcher`, `cupertino_icons`.

### Backend Proxy (Node.js)
- **Runtime:** Node.js (ES Modules, `--watch` dev mode)
- **Framework:** Express.js
- **Middleware:** CORS enabled, JSON parsing with strict payload limits.
- **Security:** Keeps the Supercell API token server-side (`.env`), shielding it from client exposure.

---

## 📁 Project Structure

```text
RoyalTrack_Flutter_Project/
├── android/                 # Android platform scaffolding & build configuration
├── backend/                 # Express.js API proxy server
│   ├── server.js            # Main proxy router & upstream token injector
│   ├── package.json         # Backend dependencies & scripts
│   └── .env.example         # Template for Supercell API credentials
├── lib/
│   ├── app/                 # Root app widget & theme definitions
│   ├── screens/             # Feature screens (Home, Player, Clan, Cards, Deck Builder, Rankings, Settings)
│   ├── services/            # API client wrapper & local app settings controller
│   ├── utils/               # Formatting and data helpers
│   ├── widgets/             # Reusable UI components (AppHeader, AsyncState views, SectionTitle)
│   └── main.dart            # Application entry point
├── test/                    # Unit and widget tests
└── pubspec.yaml             # Flutter dependencies and asset configuration
```

---

## 🚀 Installation & Setup

### Prerequisites
- [Flutter SDK](https://flutter.dev/) installed on your system.
- [Node.js (LTS)](https://nodejs.org/) installed for running the backend proxy.

### 1) Backend Proxy Setup
1. Navigate into the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Copy the environment variables template and configure your Supercell API token:
   ```bash
   cp .env.example .env
   ```
4. Open `.env` and set your `CR_API_TOKEN`. 
   *(Note: If using RoyaleAPI's official proxy base `https://proxy.royaleapi.dev`, create a key at the official Clash Royale Developer Portal and whitelist IP address `45.79.218.79`)*.
5. Start the backend server:
   ```bash
   npm start
   ```
   *The server runs by default on `http://localhost:3000`.*

### 2) Flutter Mobile App Setup
1. Navigate back to the root project folder:
   ```bash
   cd ..
   ```
2. Generate Android platform scaffolding (if not already present):
   ```bash
   flutter create --platforms=android --org com.royaltrack .
   ```
3. Fetch dependencies:
   ```bash
   flutter pub get
   ```
4. Run the application:
   ```bash
   flutter run
   ```

---

## ▶️ Usage Notes

- **Android Emulator:** By default, the app connects to `http://10.0.2.2:3000` to reach the local backend server running on your host machine.
- **Physical Device:** Update the Backend URL in the app's **Settings** screen to your development machine's local network IP address (e.g., `http://192.168.1.50:3000`) and ensure your firewall permits incoming connections on port `3000`.

---

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome! Feel free to open an issue or submit a pull request.

---

## 📝 License

No license file was detected in this repository. All rights reserved by the author.
