# 🌀 NHC Tropical Cyclone Monitor

**American Red Cross — Disaster Operations / National Command**

A self-updating tropical cyclone monitoring app built on the ArcGIS JS API 4.x and Calcite Design System, hosted on GitHub Pages and registered as a Web Mapping Application in ArcGIS Online.

---

## Features

- Auto-discovers active NHC storms by querying the NHC/Esri live FeatureServer directly
- One storm entry per active system — no manual updates needed
- Map layers: Observed Track, Forecast Track, Cone of Uncertainty, Watches & Warnings, Wind Radii, Wind Probabilities
- All layers filter to the selected storm automatically
- Text product sidebar: Public Advisory, Forecast/Advisory, Forecast Discussion, Wind Speed Probabilities, Tropical Weather Outlook
- OAuth2 sign-in for ArcGIS Online org layers
- Auto-refreshes every 30 minutes

---

## Data Sources

| Layer | Source | Auth Required |
|-------|--------|--------------|
| Storm track, cone, warnings, wind probs | NHC/Esri FeatureServer (`Active_Hurricanes_v1`) | None (public) |
| Text products (advisories, discussions) | nhc.noaa.gov via CORS proxy | None |
| Org layers | Your AGOL org | OAuth2 |

**Verified NHC FeatureServer:**
`https://services9.arcgis.com/RHVPKKiFTONKtxq3/arcgis/rest/services/Active_Hurricanes_v1/FeatureServer`

| Layer ID | Name |
|----------|------|
| 0 | Observed Track |
| 1 | Observed Position (used for storm list query) |
| 2 | Forecast Track |
| 3 | Forecast Points |
| 4 | Forecast Cone of Uncertainty — `STORMNAME`, `BASIN` fields |
| 5 | Watches & Warnings — `STORMNAME`, `TCWW` fields |
| 6 | Wind Radii |
| 7 | Wind Prob 34kt+ |
| 8 | Wind Prob 50kt+ |
| 9 | Wind Prob 64kt+ (Hurricane Force) |

---

## Deployment

### 1. Fork or create repo at github.com/CyoungARC/tropical-monitor

### 2. Enable GitHub Pages
- Repo Settings → Pages → Source: `main` branch, `/ (root)`
- Your app will be live at: `https://cyoungarc.github.io/tropical-monitor/`

### 3. Register in ArcGIS Online
1. AGOL → Content → New Item → Web Mapping Application
2. URL: `https://cyoungarc.github.io/tropical-monitor/`
3. After saving, go to item Settings → App Registration → OAuth 2.0
4. Copy the **App ID**
5. Add `https://cyoungarc.github.io/tropical-monitor/` as a **Redirect URI**

### 4. Add App ID to index.html
In `index.html`, find the CONFIG block near the top and replace:
```javascript
appId: "YOUR_APP_ID_HERE",
```
with your actual App ID.

### 5. Commit and push
GitHub Pages will deploy automatically. The app will be live within ~60 seconds.

---

## Off-Season Behavior

When no active storms exist, the app displays a "No active tropical systems" message and continues to auto-refresh every 30 minutes. As soon as NHC adds a system to the FeatureServer, it will appear automatically on next refresh.

---

## Maintenance

No seasonal maintenance required. The NHC/Esri FeatureServer is updated by Esri and NHC jointly throughout the season. Layer IDs and field names (`STORMNAME`, `BASIN`, `TCWW`) are stable across seasons.

If text products stop loading, the CORS proxy (`api.allorigins.win`) may be rate-limited. The app will display a direct link to the NHC product as a fallback.
