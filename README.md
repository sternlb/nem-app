# 💊 NEM Cheatsheet – Nahrungsergänzungsmittel App

A Progressive Web App (PWA) for tracking dietary supplements — dosages, interactions, food sources, a daily schedule, and personal intake logging with overdose warnings.

> **No dependencies. No build step. No backend. Pure HTML + CSS + JavaScript.**  
> Open one file in a browser and you're done.

**Live App:** [https://sternlb.github.io/supplement_tool/nahrungsergaenzung_app.html](https://sternlb.github.io/supplement_tool/nahrungsergaenzung_app.html)  
**Repository:** [https://github.com/sternlb/supplement_tool](https://github.com/sternlb/supplement_tool)

---

## 📋 Table of Contents

1. [Features](#features)
2. [Installation on Android](#installation-on-android)
3. [Installation on Desktop / iOS](#installation-on-desktop--ios)
4. [Running Locally](#running-locally)
5. [Project Structure](#project-structure)
6. [Developer Guide – Adding New Things](#developer-guide--adding-new-things)
   - [Add a new supplement](#add-a-new-supplement)
   - [Add a new supplement mix (Fertigpräparat)](#add-a-new-supplement-mix-fertigpräparat)
   - [Add a new screen / tab](#add-a-new-screen--tab)
   - [Modify dosage targets or UL values](#modify-dosage-targets-or-ul-values)
7. [Data Sources](#data-sources)
8. [Requirements](#requirements)
9. [License](#license)

---

## Features

### 📖 Supplement Reference
- **13 supplements** covered: Omega-3 (DHA/EPA), Vitamin C, D3, K1/K2, B12, Folsäure, Eisen, Zink, Selen, Magnesium, Jod, CoQ10, Kurkuma/Curcumin
- Per supplement: dosage, tolerable upper level (UL), food sources with amounts per 100 g, optimal intake timing, interaction warnings (red/orange/green coded)

### 👤 Profiles
- Five profiles: **Mann**, **Frau**, **Schwanger**, **Stillend**, **Kind/Jugendlich**
- For children, four age subgroups: 1–3 J., 4–6 J., 7–12 J., 13–17 J.
- All dosages update live when the profile is changed

### 🗓️ Tagesplan (Daily Schedule)
- Five time slots: nüchtern (fasted), Frühstück, Mittagessen, Abendessen, vor dem Schlafen
- Each slot explains *why* that timing is optimal (fat-soluble vitamins with fat, iron fasted, magnesium at night, etc.)
- Tap any supplement in the plan to open its full detail sheet

### 🔍 Search
- Live search across all supplements by name, subtitle, and category

### ✅ Meine Supplemente (Personal Log)
- Add daily intake entries: choose a supplement or a preset mix, enter amount and time
- **Preset mixes** with automatic nutrient breakdown:
  - *Femibion 3 Stillzeit* (10 nutrients auto-logged)
  - *Floradix Kräuterblut* (iron)
- **Dashboard** with per-nutrient progress bars (green / yellow / red)
- **Overdose warnings** shown prominently when intake exceeds the tolerable upper level
- Shows how much of each nutrient is still missing for the day
- Data persists via **localStorage** (survives app close / restart)

### 📱 PWA / Android
- Installable as a home screen app (standalone, no browser chrome)
- Works **offline** after first load (Service Worker caches all assets)
- Smooth Material Design 3 UI with bottom navigation, bottom sheets, ripple effects, and safe-area handling

---

## Installation on Android

The app is a **Progressive Web App (PWA)**. It does not go through the Play Store — you install it directly from the browser in 30 seconds.

### Step 1 – Open the app in Chrome

Navigate to:
```
https://sternlb.github.io/supplement_tool/nahrungsergaenzung_app.html
```
in **Google Chrome** on your Android phone.

### Step 2 – Install

Chrome will show a banner at the bottom: **"App zu Startbildschirm hinzufügen"**. Tap it.

If the banner doesn't appear automatically:
1. Tap the **⋮** menu (top right)
2. Tap **"Zum Startbildschirm hinzufügen"** or **"App installieren"**
3. Confirm

### Step 3 – Done

The app icon appears on your home screen. Tap it to open the app in full-screen standalone mode (no browser address bar). It works completely offline after the first load.

> ⚠️ Opening the HTML file directly (`file:///...`) will work in the browser but **cannot** be installed as a PWA and the Service Worker will not register.

---

## Installation on Desktop / iOS

**Desktop (Chrome / Edge):**  
Visit the [live URL](https://sternlb.github.io/supplement_tool/nahrungsergaenzung_app.html) → look for the install icon (⊕) in the address bar → click "Install".

**iOS (Safari):**  
1. Open the [live URL](https://sternlb.github.io/supplement_tool/nahrungsergaenzung_app.html) in **Safari** (not Chrome — iOS PWA install only works in Safari)
2. Tap the **Share** button (rectangle with arrow)
3. Tap **"Zum Home-Bildschirm"**

> Note: iOS PWAs have limited offline support compared to Android/Chrome.

---

## Running Locally

No build tools required. You need only a simple HTTP server (because Service Workers require HTTP, not `file://`).

```bash
# Clone the repo
git clone https://github.com/sternlb/supplement_tool.git
cd supplement_tool

# Option 1 – Node.js (npx, no install needed)
npx serve .

# Option 2 – Python
python3 -m http.server 8080

# Option 3 – VS Code
# Install the "Live Server" extension, right-click nahrungsergaenzung_app.html -> "Open with Live Server"
```

Then open `http://localhost:8080/nahrungsergaenzung_app.html` in your browser.

> **Note for local development:** The `start_url` in `manifest.json` points to `/supplement_tool/...` (for GitHub Pages). When running locally, the PWA install banner may not appear — this is expected. The app still works fully in the browser.

---

## Project Structure

```
supplement_tool/
├── nahrungsergaenzung_app.html        <- Main PWA app (single file, all logic inside)
├── nahrungsergaenzung_cheatsheet.html <- Static desktop reference cheatsheet
├── manifest.json                      <- PWA manifest (name, icons, theme color, shortcuts)
├── sw.js                              <- Service Worker (offline caching, cache-first)
├── icon-192.png                       <- App icon 192x192 (home screen, task switcher)
├── icon-512.png                       <- App icon 512x512 (splash screen)
├── setup_github.ps1                   <- One-time GitHub setup script (gitignored)
└── README.md                          <- This file
```

### Inside `nahrungsergaenzung_app.html`

The entire app lives in one file, structured in three blocks:

```
<style>          <- All CSS (Material Design 3 tokens + components)
<body>           <- App shell HTML (screens, bottom nav, sheets)
<script>         <- All data + all logic
  |
  +-- supplements[]        <- Supplement definitions (13 entries)
  +-- schedule[]           <- Daily plan time slots (5 entries)
  +-- nutrientTargets{}    <- Numeric RDA + UL per nutrient + profile
  +-- mixPresets[]         <- Preset products (Femibion 3, Floradix, ...)
  +-- profiles[]           <- User profile definitions (5 profiles)
  |
  +-- Navigation           <- navTo(), goBack()
  +-- Home screen          <- renderHome(), setFilter()
  +-- Plan screen          <- renderPlan()
  +-- Search screen        <- doSearch()
  +-- Profile screen       <- renderProfile(), setProfile(), setAge()
  +-- Meine screen         <- renderMeine(), buildProgressCard()
  +-- Bottom sheet         <- openSheet(), closeSheet(), switchSheetDose()
  +-- Add-entry sheet      <- openAddEntrySheet(), selectAddItem(), saveEntry()
  +-- localStorage log     <- loadLog(), saveLog(), addLogEntry(), deleteLogEntry()
```

---

## Developer Guide – Adding New Things

### Add a new supplement

In [`nahrungsergaenzung_app.html`](nahrungsergaenzung_app.html), find the `supplements` array and add a new object following this template:

```javascript
{
  id: 'biotin',                   // unique ID (lowercase, no spaces)
  name: 'Biotin',                 // display name
  subtitle: 'Vitamin B7',        // shown below the name
  icon: '💅',                    // emoji icon
  category: 'Vitamin',           // 'Vitamin' | 'Mineralstoff' | 'Spurenelement' | 'Fettsäuren' | 'Sonstige'
  catColor: '#1d4ed8',           // badge text color (hex)
  catBg: '#eff6ff',              // badge background color (hex)
  timing: 'Frühstück',          // short timing label shown on the card
  timingIcon: '☀️',

  dosage: {
    mann:       { amount: '30–100 µg', unit: '/Tag', note: '' },
    frau:       { amount: '30–100 µg', unit: '/Tag', note: '' },
    schwanger:  { amount: '30–100 µg', unit: '/Tag', note: '' },
    stillen:    { amount: '35–100 µg', unit: '/Tag', note: '' },
    kind_1_3:   { amount: '20 µg',     unit: '/Tag', note: '' },
    kind_4_6:   { amount: '25 µg',     unit: '/Tag', note: '' },
    kind_7_12:  { amount: '25–35 µg',  unit: '/Tag', note: '' },
    kind_13_17: { amount: '30–60 µg',  unit: '/Tag', note: '' },
  },

  ul: 'Kein UL festgelegt',      // string shown in detail sheet
  overdoseThreshold: 'Keine Toxizität bekannt',
  overdoseSymptoms: [
    'Sehr selten: Akne-ähnliche Reaktionen',
  ],

  foods: [
    { name: 'Rinderleber', amount: '100 µg/100 g' },
    { name: 'Hühnerei',    amount: '25 µg/100 g'  },
    { name: 'Erdnüsse',    amount: '18 µg/100 g'  },
  ],
  foodNote: 'Hitzeempfindlich; roh höher bioverfügbar',

  interactions: [
    { level: 'ok',      text: 'Zink: kann Biotin-Aufnahme unterstützen' },
    { level: 'warning', text: 'Rohe Eier (Avidin): blockiert Biotin-Aufnahme' },
    // level: 'danger' | 'warning' | 'ok'
  ]
}
```

**To also make it trackable in "Meine Supplemente"**, add entries in two more places:

```javascript
// 1. In nutrientTargets{}:
biotin: {
  label: 'Biotin (B7)', icon: '💅', unit: 'µg',
  rda: { mann:40, frau:40, schwanger:40, stillen:45,
         kind_1_3:20, kind_4_6:25, kind_7_12:35, kind_13_17:40 },
  ul: 99999   // use 99999 if no established UL
},

// 2. In suppToNutrient{}:
biotin: 'biotin',
```

---

### Add a new supplement mix (Fertigpräparat)

Find the `mixPresets` array in [`nahrungsergaenzung_app.html`](nahrungsergaenzung_app.html) and add:

```javascript
{
  id: 'vitamineral',
  name: 'VitaMineral Pro',
  icon: '🏥',
  brand: 'Hersteller GmbH',
  defaultDose: '2 Kapseln',        // pre-fills the amount field in the add-entry sheet
  timing: '08:00',                 // default time (HH:MM)
  note: 'Enthält zusätzlich Kupfer 1mg, Mangan 2mg',
  nutrients: {
    vitd:      20,    // µg  -- keys must match keys in nutrientTargets
    vitc:      80,    // mg
    zink:      10,    // mg
    selen:     55,    // µg
    magnesium: 150,   // mg
  }
},
```

The `nutrients` object maps nutrient keys (from `nutrientTargets`) to numeric amounts in the native unit of that nutrient. Any key not in `nutrientTargets` is ignored for the dashboard but still shown in the log entry.

---

### Add a new screen / tab

**1.** Add the HTML screen inside `<div class="screens">`:
```html
<div class="screen" id="screen-myscreen">
  <!-- your content -->
</div>
```

**2.** Add a nav button inside `<nav class="bottom-nav">`:
```html
<button class="nav-item ripple-container" data-screen="myscreen" onclick="navTo('myscreen')">
  <div class="nav-indicator"></div>
  <span class="nav-icon">🔬</span>
  <span class="nav-label">Mein Tab</span>
</button>
```

**3.** Register the screen title in `screenTitles`:
```javascript
const screenTitles = {
  // existing entries ...
  myscreen: 'Mein neuer Tab',
};
```

**4.** Add a render function and call it in `init()`:
```javascript
function renderMyScreen() { /* build your HTML here */ }

// Inside init():
renderMyScreen();
```

---

### Modify dosage targets or UL values

All numeric dosage targets (RDA) and overdose thresholds (UL) live in the `nutrientTargets` object:

```javascript
const nutrientTargets = {
  vitc: {
    label: 'Vitamin C',   // display name in dashboard
    icon: '🍋',
    unit: 'mg',           // appended to all numeric values
    rda: {
      mann: 110,          // mg/day -- edit here to update the target
      frau: 95,
      schwanger: 105,
      stillen: 125,
      kind_1_3: 20,
      kind_4_6: 30,
      kind_7_12: 65,
      kind_13_17: 105,
    },
    ul: 2000,             // tolerable upper level; use 99999 if none established
  },
  // ...
};
```

> When updating values, note the source and date in a comment. See [Data Sources](#data-sources) below.

---

## Data Sources

| Source | Used for |
|--------|----------|
| [DGE Referenzwerte 2025](https://www.dge.de/wissenschaft/referenzwerte/) | RDA values for all nutrients and all age groups |
| [EFSA Tolerable Upper Intake Levels](https://www.efsa.europa.eu/en/topics/topic/dietary-reference-values) | UL (overdose thresholds) |
| [NIH Office of Dietary Supplements](https://ods.od.nih.gov/) | Food sources, interaction reference |
| [Femibion.de – Femibion 3](https://www.femibion.de/produkte/femibion-3-stillzeit) | Femibion 3 Stillzeit ingredient list |
| [Sparmedo.de – Floradix](https://www.sparmedo.de/produktinfo/salus-kraeuterblut-floradix-mit-eisen-tonikum-00382102/) | Floradix Kräuterblut ingredient list |

---

## Requirements

| Requirement | Detail |
|-------------|--------|
| **Runtime** | Any modern browser (Chrome 90+, Firefox 90+, Safari 14+, Edge 90+) |
| **Build tools** | None |
| **Dependencies** | None (no npm, no frameworks, no CDN) |
| **Backend** | None — all data is local |
| **Hosting** | Any static file host (GitHub Pages, Netlify, Vercel, local server) |
| **HTTPS** | Required for PWA install + Service Worker on Android |
| **localStorage** | Required for "Meine Supplemente" persistence — supported by all browsers |

The PWA install prompt requires **Chrome on Android** or **Safari on iOS**.

---

## License

MIT — free to use, modify, and distribute.  
Data (dosages, interactions) is for informational purposes only and does not constitute medical advice.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           