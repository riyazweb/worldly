# 🌍 Wordly

**Turn your daily steps into a virtual expedition.** Wordly is an Android step-destination tracker that transforms everyday walking into guided journeys toward sacred landmarks, world wonders, mountain summits, and historic sites across the globe.

[📦 View APK Releases](https://github.com/riyazweb/worldly/releases) · [🐛 Report a Bug](https://github.com/riyazweb/worldly/issues)

---

## ✨ Core Features

Wordly is organized around three main views — **Dashboard**, **Steps Map**, and **Routes** — designed to make daily step goals feel like an interactive adventure.

### 🗺️ Steps Map (Focused Live Map View)
- **Interactive MapLibre Vector Map:** Explore real streets, waterways, parks, landcover, and **3D extruded buildings** (`3d-game-buildings-layer`) powered by MapLibre and VersaTiles Colorful vector tiles.
- **Game Map & Satellite Toggle:** Switch instantly between stylized 3D **Game Map** palettes and real-world **Satellite Imagery** (ArcGIS World Imagery).
- **Smooth Animated Cloud Fog Overlay:** Toggle a drifting, animated cloud-fog effect over the map to give expeditions an atmospheric fog-of-war feel.
- **Live Route Visualization:** Tracks your traveled path vs. remaining route distance, milestone markers, start point, and destination pins directly on the map.
- **Real-Time Walk Session Controls:** Built-in **Start Walk**, **Pause**, **Resume Walk**, and **Stop** controls alongside remaining steps, calories burned (`kcal`), and a **Rainbow Step Progress Bar**.
- **Walk Timer & Open Walk Mode:** Set a custom walk duration (in minutes) with the **Set Walk Timer** dialog, or go free-form with **Open Walk (No Limit)**.
- **Step Sensor & Simulation Support:** Reads your phone's hardware step counter / step detector (`ACTIVITY_RECOGNITION`) with a foreground tracking service (`StepTrackingService`), and includes a simulation toggle for testing walks without moving.

### 📊 Dashboard
- **Daily Step Goal & Custom Targets:** Track daily progress toward your step goal (default **7,000 steps**) and adjust it anytime with presets or custom step targets via the **Daily Goal Setter** dialog.
- **Walking Streak & Active Burn:** Monitors your consecutive goal-hitting **Walking Streak** and active calorie burn.
- **History & Previous Records:** Stores daily step logs (`DayStepRecord` by date) so you can review or delete past entries.
- **Quick Navigation & Theme Controls:** Jump directly to **Steps Map**, **Browse All Routes**, or cycle through map themes from the dashboard.

### 🧭 Routes Explorer
- **Famous Places Tab:** Browse curated real-world routes grouped by **Tier**, **Category**, and **Day Challenges** with expandable filters and landmark photography.
- **Custom Route Builder Tab:** Search any two places in the world via **OpenStreetMap Nominatim**, calculate real pedestrian walking paths with **OSRM**, and walk your own custom start-to-destination expedition.

---

## 🎨 Map Themes (21 Stylized 3D Palettes + Satellite)

Wordly includes **21 built-in 3D Game Map themes** (`Map3DThemeCustomizer`) that dynamically recolor water, land, parks, forests, sand/beaches, glaciers, roads, footpaths, residential/commercial areas, and 3D buildings — plus a toggleable **Satellite Mode** and **Cloud Fog** layer.

| # | Theme Name | Style Vibe |
| :- | :--- | :--- |
| 1 | **GTA Vice City (Vercetti)** | Retro neon coastal city inspired by Vice City |
| 2 | **Tokyo Sakura Blossom** | Soft cherry-blossom pinks and crisp urban tones |
| 3 | **Neon Synthwave 80s** | Electric magenta, cyan, and glowing 80s synth aesthetic |
| 4 | **Desert Dunes Oasis** | Warm golden sands paired with cool oasis teal |
| 5 | **Berry Citrus Punch** | Bright, playful berry and citrus accents |
| 6 | **Nordic Alpine Moss** | Cool Scandinavian greens, slate, and alpine air |
| 7 | **Miami Sunset Glow** | Tropical coral, peach, and pastel twilight hues |
| 8 | **Arctic Aurora Borealis** | Polar night blues illuminated by aurora glow |
| 9 | **Lavender Fields** | Calm purple, lilac, and soft meadow colors |
| 10 | **Autumn Amber Woods** | Warm fall foliage, amber, and rustic earth tones |
| 11 | **Deep Atlantis Coral** | Oceanic blues accented with bright coral highlights |
| 12 | **Emerald Paris** | Lush emerald parks with classic Parisian street contrast |
| 13 | **Paris Sunlit Gold** | Warm gilded architecture and bright sunlit avenues |
| 14 | **Sunset Terracotta** | Mediterranean clay, terracotta orange, and warm dusk |
| 15 | **Pacific Turquoise** | Bright coastal turquoise waters and breezy neutrals |
| 16 | **Cyber Cobalt Blue** | High-contrast futuristic cobalt and electric blue |
| 17 | **Royal Sapphire & Gold** | Regal deep sapphire balanced with gold trim |
| 18 | **Kyoto Bamboo Forest** | Serene deep bamboo greens and natural timber tones |
| 19 | **Golden Dubai Horizon** | Luxury desert gold and gleaming skyline contrast |
| 20 | **Cosmic Nebula Violet** | Deep-space indigo and vibrant violet nebula accents |
| 21 | **Monochrome Slate Minimal** | Clean, distraction-free grayscale slate palette |

**Additional visual modes & typography:**
- **Satellite Mode:** Real aerial imagery tiles via ArcGIS `World_Imagery`.
- **Cloud Fog Animation:** Optional animated cloud overlay on top of the active map view.
- **Bundled Fonts:** Uses **Figtree** for clean readable UI copy and **Fugaz One** for bold, energetic display headings.

---

## 🏆 Curated Challenges, Tiers & Destinations

### Difficulty & Step Tiers
Routes are organized into four tiers so you can pick a quick stroll or a multi-day trek:
1. **Tier 1: Quick 1-Day Walks** (`5,500 – 7,500 steps`)
2. **Tier 2: Standard 1-Day Quests** (`8,000 – 9,500 steps`)
3. **Tier 3: Intense 1-Day & Easy 2-Day Treks** (`10,000 – 12,500 steps`)
4. **Tier 4: Summit Finales & Multi-Day Expeditions** (`13,000 – 22,000 steps`)

### Daily 7k Challenges
Built-in themed daily challenges include:
- **Day 1 Challenge:** The Sacred Hajj Walk (Mina to Kaaba)
- **Day 2 Challenge:** Mount Sinai Sacred Sunrise Summit
- **Day 4 Challenge:** Jerusalem Old City & Al-Aqsa Walk
- **Day 5 Challenge:** Makkah Jabal al-Nour & Cave Hira
- **Day 6 Challenge:** Delhi Independence Walk (Gandhi Memorial / Raj Ghat to India Gate)
- **Day 7 Challenge:** Agra Heritage Walk to Taj Mahal
- **Day 8 Challenge:** Amritsar Freedom Memorial to Golden Temple
- **Day 9 Challenge:** The Great Wall of China Pass
- **Day 10 Challenge:** Petra Rose Canyon Walk

*(Additional curated trails include **Madinah: Thaniyyat al-Wada' → The Green Dome & Rawdah ash-Sharifah** and **Mumbai Freedom: Gateway of India to Marine Drive**.)*

### Destination Groups & Highlights
Destinations span a wide range of categories — **Sacred Islamic Pilgrimage**, **Sacred Holy Cities**, **Sacred Mountains**, **World & Ancient Wonders**, **Indian Independence & History**, **Iconic Megacities & Harbours**, **Historic Capitals & Fortresses**, **Arctic & Antarctic Frontiers**, and **World Record Summits**:
- **Sacred & Pilgrimage:** The Holy Kaaba (Masjid al-Haram), Al-Aqsa Mosque & Dome of the Rock, The Prophet's Mosque (Madinah), Jabal al-Nour, Mount Sinai, Mount Kailash Kora (Tibet), Meiji Jingu Sacred Shrine (Tokyo).
- **Wonders & Heritage:** Taj Mahal (Agra), Great Wall of China, Petra (Jordan), Great Pyramids & Sphinx (Cairo), The Colosseum (Rome), Eiffel Tower & Champ de Mars (Paris), Machu Picchu Sun Gate (Peru), Gateway of India (Mumbai), Raj Ghat & India Gate (Delhi), Golden Temple (Amritsar).
- **Peaks & Extreme Frontiers:** Mount Everest Summit (8,848.86m), K2 Summit (Pakistan), Mount Fuji (Japan), Mount Kilimanjaro — Uhuru Peak (Tanzania), Mount Vinson (Antarctica), Grand Canyon South Rim (Arizona), Antarctica (Blood Falls & Taylor Valley), North Sentinel Island Perimeter Roam, Erg Chebbi Camel Caravan Trail.

*Bundled offline landmark images are included for the Kaaba, Dome of the Rock, Prophet's Mosque, Jabal al-Nour, and Mount Sinai, while global destinations load photos over the network.*

---

## 🌐 Map Data, Routing & APIs

- **Map Rendering:** MapLibre GL Native (`libmaplibre.so`) for Android
- **Vector Tiles & 3D Buildings:** [VersaTiles Colorful](https://tiles.versatiles.org/assets/styles/colorful/style.json)
- **Satellite Imagery:** ArcGIS World Imagery tile service
- **Walking Route Geometry:** [OSRM](https://router.project-osrm.org/) pedestrian routing API
- **Place Search & Geocoding:** [OpenStreetMap Nominatim](https://nominatim.openstreetmap.org/)

---

## 📱 Requirements & Permissions

- **Minimum OS:** Android 7.0 (API 24)
- **Target / Compile SDK:** Android 16 (API 36)
- **Package ID:** `com.aistudio.wordly.stepdest`

| Permission | Why It Is Used |
| :--- | :--- |
| `ACTIVITY_RECOGNITION` | Reads hardware step-counter / step-detector sensors for live walking progress. |
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | Supports location-aware map positioning and routes. |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_HEALTH` | Keeps active walk tracking running via `StepTrackingService`. |
| `POST_NOTIFICATIONS` | Displays ongoing walk-tracking notifications and updates. |
| `INTERNET` / `ACCESS_NETWORK_STATE` / `ACCESS_WIFI_STATE` | Loads map tiles, satellite imagery, place search, walking routes, and landmark photos. |
| `WAKE_LOCK` | Helps keep ongoing step-tracking sessions reliable while walking. |

*(Hardware step sensors are marked optional so the app remains installable on devices without dedicated step counters.)*

---

## 🧑‍💻 Project Status & Repository Contents

This checkout contains the Android packaging wrapper, manifest, metadata, resources, and a prebuilt debug APK artifact (`.build-outputs/app-debug.apk`), rather than the full editable Kotlin source tree. Feature details, theme palettes, challenges, APIs, and permissions documented above are verified directly from the manifest, resources, and compiled app binary in this repository.

- **Note on APKs:** Check [Wordly Releases](https://github.com/riyazweb/worldly/releases) for official published builds and avoid downloading APKs from untrusted third-party sources.

## 🤝 Feedback

Found a bug or want to suggest a new destination or map theme? [Open an issue](https://github.com/riyazweb/worldly/issues) with details and your Android version.
