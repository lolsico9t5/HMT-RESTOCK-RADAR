# HMT Restock Radar

A local watch tracker for HMT collectors. Set a scan interval, leave the dashboard open and listen for a stock change. When an alarm sounds, select the watch to check its official HMT listing.

[Run locally](#run-the-dashboard) · [Try a search](#try-a-search) · [Watch a restock](#see-a-restock) · [Read the scanner](index.html)

<picture>
  <source media="(max-width: 600px)" srcset="docs/images/dashboard-utsav-mobile.webp">
  <img src="docs/images/dashboard-utsav.webp" width="100%" alt="HMT Restock Radar before its first scan. Searching Utsav shows photographed watch cards with stock ribbons and prices. The full inventory counters read 46 tracked, 14 in stock, 32 out of stock and zero restocked.">
</picture>

*Actual dashboard with the search set to Utsav. Prices and availability in this preview come from the bundled 29 April 2026 snapshot.*

## Try a search

On a fresh launch, type **Utsav** into **Search watches**. The bundled inventory has **eight matches**. Select **In Stock** to narrow those to three, or **Out of Stock** to see the other five. The search also accepts an image filename. Clear the search and choose **All Watches** to return to the full list.

| Watch in the bundled snapshot | Listed price | Saved status |
| --- | ---: | --- |
| HMT Utsav BLN 01 IPL | ₹2,100 | In stock |
| HMT Utsav BLS 80 White | ₹2,326 | In stock |
| HMT Utsav BLS 80 Blue | ₹2,326 | Out of stock |

**Why the counters still say 46.** Search and tabs narrow the cards on screen. The counters describe the entire saved inventory, including watches outside the current view. In this snapshot, 14 in stock plus 32 out of stock accounts for all 46. **Restocked** counts distinct watches that triggered an alarm during this page session. A watch already available when the dashboard opens can appear in stock with the restock count still at zero.

## See a restock

<details>
<summary><strong>Play the dashboard walkthrough</strong> — Tareeq Quartz returns to stock</summary>

![Recorded dashboard walkthrough showing Tareeq Quartz out of stock, the Back In Stock alarm, and then one restocked watch after dismissal.](docs/images/restock-walkthrough.gif)

This recording uses the running dashboard with a simulated listing response. The saved Tareeq Quartz card starts out of stock. Starting tracking detects the change, opens the alarm and updates the counters. After **Dismiss Alarm**, the card shows its new status. The recording has no audio.

</details>

## What triggers an alert?

Each scan reads the [HMT homepage](https://www.hmtwatches.in/) and [Premium Watches listing](https://www.hmtwatches.in/hmt_premium_watches). The browser matches product cards by **image filename** so that the same watch appearing on both pages counts once. A card containing “out of stock” is marked unavailable. The absence of that text is treated as an in-stock signal.

| Previous inventory | What the scanner sees | Dashboard behavior |
| --- | --- | --- |
| Out of stock | The same watch appears in stock | Sounds the alarm and highlights the watch. |
| No entry for this watch | A new watch appears in stock | Adds the watch and sounds the alarm. |
| In stock | The watch still appears in stock | Updates the inventory quietly. |
| Any saved status | The watch is missing from this scan | Keeps the previous status. |

Select the watch image in the alarm to open the official listing. **Dismiss Alarm** silences the repeating sound. Stock can change between scans, so confirm availability on HMT before ordering.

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

### Reading a partial or failed scan

A scan can succeed with products from just one page. If the local fetch fails, the browser tries public proxies. If neither listing yields usable cards, the dashboard keeps the saved inventory and reports a failed refresh. If the dashboard says **live refresh failed**, check that the terminal is still running and that the official listing opens. Then use **Refresh** during tracking. **Last** records the most recent attempt, including failed ones. Page layout changes or a new image filename can affect how the scanner recognizes a watch.

HMT Restock Radar is an independent collector project. All purchases take place on HMT’s website.
