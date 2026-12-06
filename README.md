<p align="center"><img src="docs/images/radar.gif" alt="Animated radar scanning for HMT watch restocks" width="100%"></p>

<h1 align="center">HMT Restock Radar</h1>
<p align="center"><strong>A little more time admiring watches. A little less time refreshing listings.</strong></p>
<p align="center">A local dashboard that watches HMT listings and sounds an alert when a watch appears to return to stock.</p>
<p align="center"><a href="#quick-start">Quick start</a> · <a href="#how-it-works">How it works</a> · <a href="#limitations">Limitations</a></p>

<p align="center"><img src="https://img.shields.io/badge/Python-3-3776AB?logo=python&amp;logoColor=white" alt="Python 3"> <img src="https://img.shields.io/badge/Frontend-HTML%20%2B%20CSS%20%2B%20JavaScript-E8AA75" alt="HTML CSS and JavaScript"> <img src="https://img.shields.io/badge/Alerts-Browser%20audio-2E9B74" alt="Browser audio alerts"></p>

> Independent community project. It is not affiliated with HMT, and it cannot reserve or purchase a watch. Always confirm availability on the official listing.

## The idea

Popular watches can disappear quickly, and checking product pages over and over is easy to forget. Restock Radar brings the listings into one searchable dashboard, compares scans, and draws your attention to a possible restock with a repeating sound.

| Discover | Track | Act |
| --- | --- | --- |
| Browse and filter watches from two HMT listing pages. | Scan immediately and repeat at your chosen interval. | Hear an alert and open the original listing to verify stock. |

## Quick start

**You need:** Python 3, a browser and an internet connection. The local server uses the `requests` Python package.

```bash
git clone https://github.com/lolsico9t5/HMT-RESTOCK-RADAR.git
cd HMT-RESTOCK-RADAR
```

<details open>
<summary><strong>Windows · PowerShell</strong></summary>

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python -m pip install requests
.\.venv\Scripts\python hmt_proxy.py
```
</details>

<details>
<summary><strong>macOS / Linux</strong></summary>

```bash
python3 -m venv .venv
.venv/bin/python -m pip install requests
.venv/bin/python hmt_proxy.py
```
</details>

Open **[localhost:8765](http://localhost:8765)** and keep the terminal running. Select an interval and click **Start Tracking**. Keep the dashboard tab open for sound alerts. Press `Ctrl+C` in the terminal to stop the server.

## How it works

```mermaid
flowchart LR
    A[HMT listing pages] --> B[Local Python proxy]
    B --> C[Browser parses product cards]
    C --> D[Compare with saved inventory]
    D --> E[Searchable dashboard]
    D -->|Newly available| F[Repeating audio alert]
    E --> G[Open official listing]
```

1. The dashboard checks the [HMT homepage](https://www.hmtwatches.in/) and [Premium Watches](https://www.hmtwatches.in/hmt_premium_watches).
2. It reads product cards, identifies watches by image filename and compares stock with saved browser data.
3. A change from out of stock to in stock, or a newly found in-stock watch, triggers an alarm. Click **Dismiss Alarm** to silence it.
4. Search and filters affect the visible list; the scanner still considers all watches it finds.

Choose 1, 3, 5, 10 or 30 minutes between scans; the default is 5. **Refresh** starts an immediate check. Stop tracking before changing the interval.

## Built with

- **Python + `requests`** — serves the dashboard and fetches listing pages through a local proxy.
- **HTML, CSS and JavaScript** — dashboard, parsing, filters and audio alerts.
- **Browser local storage** — retains the latest inventory for later visits and failed live checks.

## Limitations

- Stock is inferred from listing text; an HMT page change can break parsing, and availability can change before you visit.
- The tab must remain open. There are no background, email or WhatsApp notifications.
- A watch missing from a scan retains its previous saved status. **Last** records the latest attempt, including failures. **Restocked** counts distinct watches that triggered an alert during the current dashboard session.
- If live refresh fails, saved data may be shown. Check that the local server is running and HMT is reachable, then refresh. The app also tries public proxy services if its local request fails.

## Project structure

```text
hmt-restock-radar/
├── index.html       # dashboard and browser-side tracking
├── hmt_proxy.py     # local server and fetch proxy
└── docs/images/     # README artwork
```

<p align="center">Made for watch collectors · <a href="https://github.com/lolsico9t5/HMT-RESTOCK-RADAR/issues">Report an issue</a></p>
