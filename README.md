# 🌍 Wordly
<img width="2137" height="736" alt="Wordly_ A Virtual Expedition" src="https://github.com/user-attachments/assets/47a2725c-104a-43b7-9a11-172e02d4a99b" />

**Turn your daily steps into a virtual expedition.** Wordly is an Android step-destination tracker that transforms everyday walking into guided journeys toward sacred landmarks, world wonders, mountain summits, and historic sites across the globe.

[📦 View APK Releases](https://github.com/riyazweb/worldly/releases) · [🐛 Report a Bug](https://github.com/riyazweb/worldly/issues)

---

## ✨ Core Features

## 📱 App Screenshots

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/f7ac5f8c-afad-422d-a585-8f552f64a2b4" width="250" alt="Wordly Screenshot 1"/>
    </td>
    <td align="center">
       <img src="https://github.com/user-attachments/assets/bdb1911f-70ae-4853-b462-452a343a6082" width="250" alt="Wordly Screenshot 3"/>
    </td>
    <td align="center">
       <img src="https://github.com/user-attachments/assets/a40387b8-8709-4665-88e7-c55245c37b88" width="250" alt="Wordly Screenshot 2"/>
     </td>
  </tr>
</table>

Wordly is organized around three main views — **Dashboard**, **Steps Map**, and **Routes** — designed to make daily step goals feel like an interactive adventure.

### 🗺️ Steps Map (Focused Live Map View)
- **Interactive MapLibre Vector Map:** Explore real streets, waterways, parks, landcover, and **3D extruded buildings** (`3d-game-buildings-layer`) powered by MapLibre and VersaTiles Colorful vector tiles.
- **Game Map & Satellite Toggle:** Switch instantly between stylized 3D **Game Map** palettes and real-world **Satellite Imagery** (ArcGIS World Imagery).
- **Smooth Animated Cloud Fog Overlay:** Toggle a drifting, animated cloud-fog effect over the map to give expeditions an atmospheric fog-of-war feel.
- **Live Route Visualization:** Tracks your traveled path vs. remaining route distance, milestone markers, start point, and destination pins directly on the map.
- **Real-Time Walk Session Controls:** Built-in **Start Walk**, **Pause**, **Resume Walk**, and **Stop** controls alongside remaining steps, calories burned (`kcal`), and a **Rainbow Step Progress Bar**.
- **Walk Timer & Open Walk Mode:** Set a custom walk duration (in minutes) with the **Set Walk Timer** dialog, or go free-form with **Open Walk (No Limit)**.
- **Step Sensor & Simulation Support:** Reads your phone's hardware step counter / step detector (`ACTIVITY_RECOGNITION`) with a foreground tracking service (`StepTrackingService`), and includes a simulation toggle for testing walks without moving.
🛠️ Tech Stack
<h3 align="center">💻 Languages & Formats</h3> <table align="center"> <tr> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/kotlin/kotlin-original.svg" width="48" height="48" alt="Kotlin"><br><sub>Kotlin</sub></td> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/gradle/gradle-original.svg" width="48" height="48" alt="Gradle"><br><sub>Gradle</sub></td> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/xml/xml-original.svg" width="48" height="48" alt="XML"><br><sub>XML</sub></td> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/javascript/javascript-original.svg" width="48" height="48" alt="JavaScript"><br><sub>JavaScript</sub></td> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/nodejs/nodejs-original.svg" width="48" height="48" alt="Node.js"><br><sub>Node.js</sub></td> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/json/json-original.svg" width="48" height="48" alt="JSON"><br><sub>JSON</sub></td> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/markdown/markdown-original.svg" width="48" height="48" alt="Markdown"><br><sub>Markdown</sub></td> </tr> </table> <h3 align="center">📱 Android & Architecture</h3> <table align="center"> <tr> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/android/android-original.svg" width="48" height="48" alt="Android"><br><sub>Android</sub></td> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/jetpackcompose/jetpackcompose-original.svg" width="48" height="48" alt="Compose"><br><sub>Compose</sub></td> <td align="center" width="96"><img src="https://github.com/material-components.png?size=96" width="48" height="48" alt="Material 3"><br><sub>Material 3</sub></td> <td align="center" width="96"><img src="https://github.com/google.png?size=96" width="48" height="48" alt="Hilt"><br><sub>Hilt</sub></td> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/sqlite/sqlite-original.svg" width="48" height="48" alt="Room"><br><sub>Room</sub></td> <td align="center" width="96"><img src="https://github.com/square.png?size=96" width="48" height="48" alt="Retrofit"><br><sub>Retrofit</sub></td> <td align="center" width="96"><img src="https://github.com/square.png?size=96" width="48" height="48" alt="Moshi"><br><sub>Moshi</sub></td> <td align="center" width="96"><img src="https://github.com/coil-kt.png?size=96" width="48" height="48" alt="Coil"><br><sub>Coil</sub></td> </tr> </table> <h3 align="center">🗺️ Maps</h3> <table align="center"> <tr> <td align="center" width="96"><img src="https://github.com/maplibre.png?size=96" width="48" height="48" alt="MapLibre"><br><sub>MapLibre</sub></td> <td align="center" width="96"><img src="https://github.com/openstreetmap.png?size=96" width="48" height="48" alt="OpenStreetMap"><br><sub>OpenStreetMap</sub></td> <td align="center" width="96"><img src="https://github.com/Project-OSRM.png?size=96" width="48" height="48" alt="OSRM"><br><sub>OSRM</sub></td> <td align="center" width="96"><img src="https://github.com/versatiles-org.png?size=96" width="48" height="48" alt="VersaTiles"><br><sub>VersaTiles</sub></td> <td align="center" width="96"><img src="https://github.com/Esri.png?size=96" width="48" height="48" alt="ArcGIS"><br><sub>ArcGIS</sub></td> </tr> </table> <h3 align="center">☁️ Cloud & Testing</h3> <table align="center"> <tr> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/firebase/firebase-original.svg" width="48" height="48" alt="Firebase"><br><sub>Firebase</sub></td> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/google/google-original.svg" width="48" height="48" alt="Google Sign-In"><br><sub>Google Sign-In</sub></td> <td align="center" width="96"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/junit/junit-original.svg" width="48" height="48" alt="JUnit"><br><sub>JUnit</sub></td> <td align="center" width="96"><img src="https://github.com/robolectric.png?size=96" width="48" height="48" alt="Robolectric"><br><sub>Robolectric</sub></td> </tr> </table>



### 📊 Dashboard
- **Daily Step Goal & Custom Targets:** Track daily progress toward your step goal (default **7,000 steps**) and adjust it anytime with presets or custom step targets via the **Daily Goal Setter** dialog.
- **Walking Streak & Active Burn:** Monitors your consecutive goal-hitting **Walking Streak** and active calorie burn.
- **History & Previous Records:** Stores daily step logs (`DayStepRecord` by date) so you can review or delete past entries.
- **Quick Navigation & Theme Controls:** Jump directly to **Steps Map**, **Browse All Routes**, or cycle through map themes from the dashboard.
🛠️ Tech Stack

### 🧭 Routes Explorer
- **Famous Places Tab:** Browse curated real-world routes grouped by **Tier**, **Category**, and **Day Challenges** with expandable filters and landmark photography.
- **Custom Route Builder Tab:** Search any two places in the world via **OpenStreetMap Nominatim**, calculate real pedestrian walking paths with **OSRM**, and walk your own custom start-to-destination expedition.

---

## 🎨 Map Themes (21 Stylized 3D Palettes + Satellite)

Wordly includes **21 built-in 3D Game Map themes** (`Map3DThemeCustomizer`) that dynamically recolor water, land, parks, forests, sand/beaches, glaciers, roads, footpaths, residential/commercial areas, and 3D buildings — plus a toggleable **Satellite Mode** and **Cloud Fog** layer.


<h2 align="center">🎨 Theme Gallery</h2>
<p align="center"><b>21 handcrafted themes. Pick your vibe.</b></p>

<table align="center">
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/d1cb7714-b57e-4f2f-ac8a-502c11f0dcfd"><img src="https://github.com/user-attachments/assets/d1cb7714-b57e-4f2f-ac8a-502c11f0dcfd" width="250" alt="GTA Vice City (Vercetti)"></a><br>
      <b>🌴 GTA Vice City (Vercetti)</b><br>
      <sub>Retro neon coastal city</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/85ea2b21-c800-480c-b57c-24a5af36721c"><img src="https://github.com/user-attachments/assets/85ea2b21-c800-480c-b57c-24a5af36721c" width="250" alt="Tokyo Sakura Blossom"></a><br>
      <b>🌸 Tokyo Sakura Blossom</b><br>
      <sub>Cherry-blossom pinks, crisp urban tones</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/313a87e2-7aac-4790-96bf-a04f202c0872"><img src="https://github.com/user-attachments/assets/313a87e2-7aac-4790-96bf-a04f202c0872" width="250" alt="Neon Synthwave 80s"></a><br>
      <b>🌆 Neon Synthwave 80s</b><br>
      <sub>Electric magenta and cyan glow</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/818c1027-97f3-4f95-979d-8ab8b9c377a6"><img src="https://github.com/user-attachments/assets/818c1027-97f3-4f95-979d-8ab8b9c377a6" width="250" alt="Desert Dunes Oasis"></a><br>
      <b>🏜️ Desert Dunes Oasis</b><br>
      <sub>Golden sands, cool oasis teal</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/2282c528-2527-438d-a36a-9a5dddf35153"><img src="https://github.com/user-attachments/assets/2282c528-2527-438d-a36a-9a5dddf35153" width="250" alt="Berry Citrus Punch"></a><br>
      <b>🍓 Berry Citrus Punch</b><br>
      <sub>Playful berry and citrus accents</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/a3e5352c-436f-4762-9162-b2d722636482"><img src="https://github.com/user-attachments/assets/a3e5352c-436f-4762-9162-b2d722636482" width="250" alt="Nordic Alpine Moss"></a><br>
      <b>🌿 Nordic Alpine Moss</b><br>
      <sub>Scandinavian greens and slate</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/a893659d-ffa5-40ec-ac40-9ad1edd780fa"><img src="https://github.com/user-attachments/assets/a893659d-ffa5-40ec-ac40-9ad1edd780fa" width="250" alt="Miami Sunset Glow"></a><br>
      <b>🌇 Miami Sunset Glow</b><br>
      <sub>Coral, peach, pastel twilight</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/2841cc28-98e8-48b0-a282-b065a4da6ddd"><img src="https://github.com/user-attachments/assets/2841cc28-98e8-48b0-a282-b065a4da6ddd" width="250" alt="Arctic Aurora Borealis"></a><br>
      <b>🌌 Arctic Aurora Borealis</b><br>
      <sub>Polar night blues, aurora glow</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/f5714252-bfba-4049-a477-e89d3cab4db7"><img src="https://github.com/user-attachments/assets/f5714252-bfba-4049-a477-e89d3cab4db7" width="250" alt="Lavender Fields"></a><br>
      <b>💜 Lavender Fields</b><br>
      <sub>Calm purple and lilac</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/c40cdcd8-add9-42f1-826f-29c53503b150"><img src="https://github.com/user-attachments/assets/c40cdcd8-add9-42f1-826f-29c53503b150" width="250" alt="Autumn Amber Woods"></a><br>
      <b>🍂 Autumn Amber Woods</b><br>
      <sub>Amber and rustic earth tones</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/9d1b1104-ce46-42d6-a8a3-1f17f602af7d"><img src="https://github.com/user-attachments/assets/9d1b1104-ce46-42d6-a8a3-1f17f602af7d" width="250" alt="Deep Atlantis Coral"></a><br>
      <b>🪸 Deep Atlantis Coral</b><br>
      <sub>Ocean blues, coral highlights</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/5fd80528-e32a-4b1d-b113-61218a747824"><img src="https://github.com/user-attachments/assets/5fd80528-e32a-4b1d-b113-61218a747824" width="250" alt="Emerald Paris"></a><br>
      <b>🌳 Emerald Paris</b><br>
      <sub>Lush green, Parisian contrast</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/2f2dd303-b73e-49c5-824e-74a9070362c6"><img src="https://github.com/user-attachments/assets/2f2dd303-b73e-49c5-824e-74a9070362c6" width="250" alt="Paris Sunlit Gold"></a><br>
      <b>✨ Paris Sunlit Gold</b><br>
      <sub>Gilded, sunlit avenues</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/48537539-78fe-4bce-b7a2-c8dbc081d683"><img src="https://github.com/user-attachments/assets/48537539-78fe-4bce-b7a2-c8dbc081d683" width="250" alt="Sunset Terracotta"></a><br>
      <b>🏺 Sunset Terracotta</b><br>
      <sub>Mediterranean clay and warm dusk</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/44cef192-74ef-4e34-b069-0ae6d7a0fb05"><img src="https://github.com/user-attachments/assets/44cef192-74ef-4e34-b069-0ae6d7a0fb05" width="250" alt="Pacific Turquoise"></a><br>
      <b>🌊 Pacific Turquoise</b><br>
      <sub>Coastal turquoise, breezy neutrals</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/b3192e7a-51e7-4a3b-bbfd-8aa9bb39f2ec"><img src="https://github.com/user-attachments/assets/b3192e7a-51e7-4a3b-bbfd-8aa9bb39f2ec" width="250" alt="Cyber Cobalt Blue"></a><br>
      <b>⚡ Cyber Cobalt Blue</b><br>
      <sub>Futuristic cobalt and electric blue</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/a1f45e6e-bc7f-4118-b076-7425e50f2eb8"><img src="https://github.com/user-attachments/assets/a1f45e6e-bc7f-4118-b076-7425e50f2eb8" width="250" alt="Royal Sapphire &amp; Gold"></a><br>
      <b>👑 Royal Sapphire &amp; Gold</b><br>
      <sub>Deep sapphire with gold trim</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/ed565a39-bf40-4a07-9c3e-f26700840802"><img src="https://github.com/user-attachments/assets/ed565a39-bf40-4a07-9c3e-f26700840802" width="250" alt="Kyoto Bamboo Forest"></a><br>
      <b>🎋 Kyoto Bamboo Forest</b><br>
      <sub>Bamboo greens, natural timber</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/cb35cde8-add3-4a60-8d3d-4a6b391853ce"><img src="https://github.com/user-attachments/assets/cb35cde8-add3-4a60-8d3d-4a6b391853ce" width="250" alt="Golden Dubai Horizon"></a><br>
      <b>🏙️ Golden Dubai Horizon</b><br>
      <sub>Desert gold, gleaming skyline</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/user-attachments/assets/2f072556-e95e-4817-810d-aed68417428a"><img src="https://github.com/user-attachments/assets/2f072556-e95e-4817-810d-aed68417428a" width="250" alt="Cosmic Nebula Violet"></a><br>
      <b>🪐 Cosmic Nebula Violet</b><br>
      <sub>Indigo and violet nebula</sub>
    </td>
    <td align="center" width="33%">
      <i>Screenshot coming soon</i><br>
      <b>🖤 Monochrome Slate Minimal</b><br>
      <sub>Clean grayscale slate</sub>
    </td>
  </tr>
</table>


---

**Additional visual modes & typography:**
- **Satellite Mode:** Real aerial imagery tiles via ArcGIS `World_Imagery`.
- **Cloud Fog Animation:** Optional animated cloud overlay on top of the active map view.
- **Bundled Fonts:** Uses **Figtree** for clean readable UI copy and **Fugaz One** for bold, energetic display headings.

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
