# 🗺️ SafeRoute AI — Smart Urban Mobility Intelligence System

> An AI-powered micro-solution that helps urban commuters make faster, safer, and smarter travel decisions using real-time route analysis, safety alerts, and congestion prediction.

---

## 📌 Problem Statement

Urban commuters often face **unpredictable delays, unsafe routes, and inefficient travel decisions** due to a lack of real-time, personalized insights.

This project addresses **route optimization and safety** — providing commuters with:
- The safest route based on live traffic data
- Real-time safety alerts specific to current conditions
- Congestion prediction to help users decide *when* to leave
- Personalized, time-aware commute tips

---

## 🚀 Features

### 1. 🕐 Real-Time Context Bar
Displays live commute context at the top of the page:
- **Live clock** — updates every minute
- **Day of week** — weekday vs weekend detection
- **Peak-hour indicator** — Rush Hour 🔴 / Moderate 🟡 / Off-Peak 🟢
- **Simulated weather** — changes by hour to simulate real conditions

### 2. 🚗 Travel Mode Selector
Users can choose their mode of transport before analyzing:
| Mode | Icon | Description |
|------|------|-------------|
| Drive | 🚗 | Car/bike via Google Maps Directions |
| Transit | 🚌 | Bus/metro route |
| Walk | 🚶 | Pedestrian route |
| Cycle | 🚴 | Bicycle route |

### 3. 📍 Origin & Destination Input
Plain text inputs (no autocomplete overlay) to enter:
- Starting location (e.g. *MG Road, Bengaluru*)
- Ending location (e.g. *Whitefield, Bengaluru*)

### 4. 🤖 Gemini AI Recommendation
After route data is fetched, Google Gemini 1.5 Flash analyzes all routes and produces a **2-sentence actionable recommendation** citing travel time, congestion, and safety score.

### 5. 📊 Route Comparison Table
Side-by-side comparison of up to 3 routes:

| Column | Description |
|--------|-------------|
| Route | Route name / road taken |
| Distance | Total distance in km |
| ETA | Estimated time including live traffic |
| Congestion | Low / Medium / High badge |
| Safety Score | Visual score bar (0–100) |
| vs Worst | Time saved vs slowest route |

The **best route** (highest safety score) is highlighted in green.

### 6. ⚠️ Safety Alerts Panel
Contextual alerts generated for the best route:
- 🚨 **High-risk route** — if any route has dangerously low safety score
- ⚠️ **Rush-hour warnings** — elevated accident risk during 7–10 AM and 5–8 PM
- 🌙 **Night travel advisory** — low visibility and reduced signals after 10 PM
- 🌧️ **Rain alert** — simulated wet road condition warnings
- ✅ **Best route confirmation** — safety score and congestion summary

### 7. 🚦 Congestion Forecast — *"When Should You Leave?"*
Shows predicted congestion levels across 5 time slots:

| Slot | Description |
|------|-------------|
| Now | Current conditions |
| +30 min | Near-term forecast |
| +1 hr | Medium-term forecast |
| +1.5 hrs | Best window highlighted 🏆 |
| +2 hrs | Off-peak prediction |

This directly answers: *"Should I leave now or wait?"*

### 8. 💡 Smart Commute Tip
A personalized tip that adapts to the time of day:
- **Rush hour** → Suggests waiting to save travel time
- **Off-peak** → Confirms good conditions
- **Night** → Safety advisory for low visibility
- **Weekend** → Lighter traffic message

### 9. ▶ Demo Mode
Fully functional demo that bypasses all API calls — useful for:
- Presentations and demonstrations
- Testing UI without API keys
- Offline usage

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Page structure and semantic markup |
| **CSS3** (Vanilla) | Styling, animations, responsive layout |
| **JavaScript (ES6+)** | All application logic |
| **Google Maps Directions API** | Live route data with traffic |
| **Google Gemini 1.5 Flash API** | AI-generated route recommendation |
| **Inter (Google Fonts)** | Typography |

> No frameworks, no build tools, no dependencies — runs as a single HTML file.

---

## 🔑 API Keys Required

### Google Maps JavaScript API
- Go to [Google Cloud Console](https://console.cloud.google.com/)
- Enable: **Maps JavaScript API** + **Directions API**
- Create an API key and restrict it to your domain

### Google Gemini API
- Go to [Google AI Studio](https://aistudio.google.com/)
- Generate an API key for Gemini 1.5 Flash

### Setup in Code
Open `index.html` and find the `CONFIG` object (inside the `<script>` tag):

```javascript
const CONFIG = {
    MAPS_KEY:   'YOUR_GOOGLE_MAPS_API_KEY',
    GEMINI_KEY: 'YOUR_GEMINI_API_KEY'
};
```

Replace the placeholder values with your actual keys.

---

## ▶️ How to Run

### Option 1 — Direct Browser (No Server)
1. Download / clone this repository
2. Double-click `index.html`
3. It opens in your default browser instantly

### Option 2 — Local Server (Recommended for API calls)
```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .
```
Then visit: `http://localhost:8080`

> **Note:** Some browsers block API calls from `file://` URLs due to CORS. A local server fixes this.

---

## 📁 Project Structure

```
Teckflix/
│
├── index.html          # Single-file application (HTML + CSS + JS)
└── README.md           # This documentation file
```

---

## 🔄 Application Flow

```
User Opens Page
      │
      ▼
Real-Time Context Bar loads (clock, peak-hour, weather)
      │
      ▼
User selects Travel Mode → Enters Origin & Destination
      │
      ├─── [Demo Mode] ──────────────────────────────────────┐
      │                                                       │
      ▼                                                       ▼
[Get Safe Route] clicked                            Simulated data loads
      │                                             instantly (no API)
      ▼
Google Maps JS API loads lazily (on-demand)
      │
      ▼
Directions API → fetches up to 3 route alternatives
      │
      ▼
Routes processed → congestion ratio & safety score calculated
      │
      ▼
Gemini AI → generates 2-sentence recommendation
      │
      ▼
Safety Alerts generated (time-of-day + route analysis)
      │
      ▼
Congestion Forecast generated (5 time slots)
      │
      ▼
Results rendered to DOM (table + alerts + forecast + tip)
```

---

## 🧮 Safety Score Algorithm

The safety score (0–100) is calculated from the **congestion ratio**:

```
congestion_ratio = travel_time_with_traffic / base_travel_time

safety_score = 100 − (congestion_ratio − 1) × 120

Capped between 0 and 100.
```

| Congestion Ratio | Congestion Level | Typical Safety Score |
|------------------|-----------------|----------------------|
| < 1.1 | Low | 88–100 |
| 1.1 – 1.3 | Medium | 64–87 |
| > 1.3 | High | 0–63 |

---

## ⚡ Performance Optimizations

| Optimization | How |
|---|---|
| Instant page load | Google Maps script is **lazy-loaded** only when user clicks "Get Safe Route" |
| No Places library | `libraries=places` is excluded — removes the blocking autocomplete overlay |
| Font preconnect | `<link rel="preconnect">` reduces Inter font load time |
| No framework | Zero JS framework overhead — pure vanilla JS |

---

## ♿ Accessibility

- All interactive elements have `aria-label` attributes
- Error messages use `role="alert"` for screen reader announcement
- Forms use semantic `<label for="...">` associations
- Colour contrast meets **WCAG AA** standards
- Keyboard navigable (Tab through all controls)

---

## 🔒 Security

- **Content Security Policy (CSP)** header restricts script/style sources
- All user inputs are **sanitized** before API calls (`sanitizeForAPI`)
- All API output is **sanitized** before DOM insertion (`sanitizeForDisplay`)
- No user data is stored or sent to any third party beyond Google APIs

---

## 📱 Responsive Design

| Screen Size | Layout |
|-------------|--------|
| Desktop (>860px) | Full two-column input row, 6-column table |
| Tablet (541–860px) | Full-width inputs, scrollable table |
| Mobile (<540px) | Stacked inputs, card-style table rows |

---

## 🧪 Testing Without API Keys

Click **▶ Demo Mode** on the page. This simulates:
- 3 Bengaluru route alternatives (MG Road → Whitefield)
- Full safety alert set
- Congestion forecast for all 5 time slots
- Gemini AI recommendation text

No internet connection or API keys required for Demo Mode.

---

## 👥 Team / Credits

| Role | Details |
|------|---------|
| Project | SafeRoute AI — Smart Mobility Intelligence |
| Event | Teckflix Hackathon |
| APIs | Google Maps Directions API, Google Gemini 1.5 Flash |
| Fonts | Inter via Google Fonts |

---

## 📄 License

This project was built for the **Teckflix Hackathon** as a functional prototype.
For educational and demonstration purposes only.
