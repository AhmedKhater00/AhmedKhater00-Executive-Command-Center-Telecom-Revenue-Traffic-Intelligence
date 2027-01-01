<div align="center">

# 📊 Executive Command Center

### Every revenue stream. One decisive view.

A unified telecom performance dashboard for **Incoming, Transit, Outgoing and Roaming** business lines, packed into a single HTML file.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![No install](https://img.shields.io/badge/Setup-Zero%20install-2ea44f)

<img src="screenshots/01-overview.png" alt="Executive overview" width="100%">

</div>

> [!NOTE]
> All figures shown here are **sample data** for demonstration only.

The overview above puts total revenue, profit, blended margin and voice traffic side by side, followed by the revenue mix and one card per business line.

## ✨ Highlights

- **Four dashboards, one file:** switch between business lines instantly.
- **Month-over-month analysis:** trends, movers, scorecards and an auto-generated executive summary.
- **Interactive filtering:** slice by month, region, country, destination, carrier, operator and more.
- **Bring your own data:** load your files and start from the provided templates.
- **Runs in the browser:** no server, build step or installation.

## 📸 Tour

### 📥 Incoming Traffic (INC)
<img src="screenshots/02-incoming.png" alt="Incoming traffic overview" width="100%">

Traffic, revenue, cost, profit and margin at a glance, each compared with the previous month. The side panel names the top carrier and operator and summarizes what changed.

### 🏆 Performance Ranking
<img src="screenshots/03-ranking.png" alt="Carrier performance ranking" width="100%">

Carriers ranked by revenue with share, cumulative share, ABC class, margin, monthly change and a trend line. The same table can be viewed by region, country, destination or operator.

### 🌍 World Map
<img src="screenshots/04-map.png" alt="World map of incoming traffic" width="100%">

Geographic view of traffic, revenue, cost or profit, with a month-by-month playback and a top countries list.

### 🔀 Transit Drivers
<img src="screenshots/05-transit.png" alt="Transit revenue drivers" width="100%">

Explains *why* revenue moved: a revenue bridge, customer mix, top gainers and decliners, and a concentration (Pareto) chart.

### 📤 Outgoing Scorecard (OG)
<img src="screenshots/06-outgoing.png" alt="Outgoing traffic scorecard" width="100%">

A month-over-month scorecard next to a supplier heatmap, so spikes and drops stand out immediately.

### 📶 Roaming
<img src="screenshots/07-roaming.png" alt="Roaming dashboard" width="100%">

Roaming revenue, cost and profit with operator and country KPIs, filterable by Data, SMS or MOC.

### 🧮 Profit Check
<img src="screenshots/08-profit.png" alt="Roaming profit check by service" width="100%">

A transparent `Profit = Revenue − Cost` breakdown per service, showing where money is made and lost.

## 🚀 Getting Started

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

Then open `index.html` in a modern browser and click **Enter Dashboard**.

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Enter` | Enter the dashboard from the overview |
| `Alt` + `1`–`4` | Switch business line |
| `Alt` + `←` / `→` | Move between sections |

## 📂 Using Your Own Data

1. Open one of the four dashboards.
2. Download its **CSV template** / **Template** to see the expected columns.
3. Use **Load CSV**, **Load CSV / Excel** or **Add files**, depending on the dashboard.
4. Adjust column mapping or file cleaning if needed.

## 🗂️ Project Structure

```
.
├── index.html      # The whole application
├── screenshots/    # Images used in this README
└── README.md
```
