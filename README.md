# GME plus — Visual Analytics for the Italian Electricity Market

**GME plus** is an interactive tool that helps energy analysts and market operators detect pricing inefficiencies, forecast errors, and grid congestion across Italian electricity market zones — turning raw auction data into actionable visual insights.

---

## The Problem

Energy analysts working on the Italian electricity market need to compare planned and actual trading outcomes across multiple daily auction sessions to spot inefficiencies, infrastructure bottlenecks, or anomalous pricing in specific geographic zones. Today, this means manually cross-referencing scattered tables from the GME portal — a slow, error-prone process that makes it hard to catch patterns across time and geography.

---

## The Solution

GME plus brings all that data into a single two-page interface, built around the questions analysts actually ask: *"Why are prices higher in Sicily during summer? How accurate were the day-ahead forecasts for that zone?"*

### Map Page — Energy Flows Between Zones

Select an energy exchange between two areas, a time aggregation level (hourly, daily, weekly, monthly), and a date range. The page shows:

- **Interactive map of Italy** with animated flows between zones — line thickness and color reflect exchange intensity
- **Transit time series** to spot peaks or plateaus in a specific exchange
- **Prices & quantities summary table**, dynamically updated to the hovered date

### Lineplot Page — Comparative Metrics

Select a metric and compare multiple geographic areas on a line chart. Alongside raw GME data, three custom composite indices are available:

| Index | Description |
|-------|-------------|
| **IIP** — Price Instability Index | Average price volatility between day-ahead and intraday sessions. High values signal significant divergence between planned and actual outcomes. |
| **ICE** — Energy Correction Index | Ratio of intraday traded volumes to day-ahead scheduled volumes. Measures how much the market had to "correct" its initial forecasts. |
| **ISP** — PUN Deviation Index | Absolute distance between a zone's day-ahead price and the national average price. Highlights zones structurally out of sync with the rest of the system. |

The **Highlight** feature fills the area between two selected curves, making divergence between zones immediately visible over time.

---

## Who It's For

- **Energy analysts** building periodic reports on market performance who need fast, contextual exploration of auction data
- **Market operators** looking to evaluate the accuracy of their day-ahead price and volume forecasts
- **Researchers and regulators** investigating grid congestion patterns or anomalous pricing behaviour in specific zones

---

## Example Workflow

> An analyst wants to understand why Sicily sees higher electricity prices in summer. On the Map page, they select the Calabria–Sicily flow with monthly aggregation over all of 2024 and spot a transit peak in summer. Narrowing to July–September at daily granularity, a systematic gap between day-ahead and intraday volumes emerges. Switching to the Lineplot, they compare the **IIP** for Sicily and Calabria and activate Highlight — Sicily shows significantly higher price volatility across the quarter. Checking the **ISP** confirms Sicily is structurally more expensive than the national average in the same period. The conclusion: an infrastructure bottleneck on the Calabria–Sicily corridor is driving inaccurate day-ahead forecasts and consistently higher prices on the island.

---

## Data

Datasets are sourced from the official [GME electricity market portal](https://www.mercatoelettrico.org/it-it/Home/Esiti/Elettricita/MGP/Esiti/PUN) and cover the full year **2024**. They include prices and traded volumes per session and geographic zone (daily granularity), and planned inter-zone transits (hourly granularity).

Italian region geometries are sourced from the open-source [geojson-italy](https://github.com/openpolis/geojson-italy) repository.

---

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd) 
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

## Authors

Michele Velardita - Paolo Andriani