# HMT Restock Radar

HMT Restock Radar watches two HMT Watches listing pages for changes in availability. A collector can leave the dashboard open, hear a repeating alarm when a watch appears in stock, and click its image to check the official listing.

<picture>
  <source media="(max-width: 600px)" srcset="docs/images/restock-signal-compact.svg">
  <img src="docs/images/restock-signal.svg" width="100%" alt="Example scan. The same watch changes from out of stock to in stock, so the dashboard sounds an alarm.">
</picture>

[Run the dashboard](#run-the-dashboard) · [Understand an alert](#what-triggers-an-alert) · [Explore the scanner](index.html)

## What triggers an alert?

Each scan reads the [HMT homepage](https://www.hmtwatches.in/) and [Premium Watches listing](https://www.hmtwatches.in/hmt_premium_watches). The browser matches product cards by **image filename** so that the same watch appearing on both pages counts once. A card containing “out of stock” is marked unavailable. The absence of that text is treated as an in-stock signal.

| Previous inventory | What the scanner sees | Dashboard behavior |
| --- | --- | --- |
| Out of stock | The same watch appears in stock | Sounds the alarm and highlights the watch. |
| No entry for this watch | A new watch appears in stock | Adds the watch and sounds the alarm. |
| In stock | The watch still appears in stock | Updates the inventory quietly. |
| Any saved status | The watch is missing from this scan | Keeps the previous status. |

For example, if a saved **HMT Tareeq Quartz** entry is out of stock and its card appears available on the next scan, the alarm overlay links to the watch. Choose **Dismiss Alarm** to silence it. Availability can change between scans, so confirm stock on HMT before ordering.

## Run the dashboard

You need Python 3, a browser and an internet connection. Clone the repository, then use the commands for your platform.

```sh
git clone https://github.com/lolsico9t5/HMT-RESTOCK-RADAR.git
cd HMT-RESTOCK-RADAR
```

<details open>
<summary><strong>Windows (PowerShell)</strong></summary>

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python -m pip install requests
.\.venv\Scripts\python hmt_proxy.py
```

</details>

<details>
<summary><strong>macOS or Linux</strong></summary>

```sh
python3 -m venv .venv
.venv/bin/python -m pip install requests
.venv/bin/python hmt_proxy.py
```

</details>

1. Open [localhost:8765](http://localhost:8765). Before the first live scan, the dashboard shows this browser’s saved inventory, filled in with bundled watch data.
2. Click **Start Tracking**. This enables browser audio, starts a scan immediately and schedules the next one. The default interval is five minutes. You can also choose one, three, ten or thirty minutes.
3. Leave the terminal and dashboard tab open. Use **Refresh** for an extra scan while tracking. Search and stock filters change the displayed cards while the scanner continues to check both pages.

To change the interval, stop tracking, choose a new interval and restart. Press `Ctrl+C` in the terminal to shut down the server.

## How the pieces fit together

| Component | Responsibility |
| --- | --- |
| [Local Python server](hmt_proxy.py) | Serves the dashboard on localhost and fetches HMT pages with a `requests.Session`. |
| [Browser dashboard](index.html) | Parses product cards, compares stock states, sorts and filters watches, and uses the Web Audio API for alarms. |
| Browser local storage | Persists the inventory between visits. The **Restocked** counter separately tracks distinct watches that triggered an alert since the dashboard loaded. |

A scan can succeed with products from just one page. If the local fetch fails, the browser tries public proxies. If neither listing yields usable cards, the dashboard keeps the saved inventory and reports a failed refresh. **Last** records the most recent attempt. Page layout changes or a new image filename can affect how the scanner recognizes a watch.

HMT Restock Radar is an independent collector project. All purchases take place on HMT’s website.
