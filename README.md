# HMT Restock Radar

A collector waiting for a Tareeq Quartz can leave this dashboard running while doing something else. It checks two HMT listing pages, compares the results with saved inventory, and sounds a repeating alarm when a watch appears available.

[Take the dashboard tour](#dashboard-tour) · [Run it locally](#run-the-dashboard) · [Inspect the detection rules](#how-a-scan-becomes-an-alert)

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/images/tareeq-restock-mobile.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/tareeq-restock.webp">
  <source media="(max-width: 600px)" srcset="docs/images/restock-scan-mobile.webp">
  <img src="docs/images/restock-scan.webp" width="100%" alt="Simulated scan of an HMT Tareeq Quartz. Its saved status is out of stock, the scanner detects availability, and the alarm indicator rings.">
</picture>

*Simulated restock. Inventory and prices in the tour come from the bundled 29 April 2026 snapshot. [Tareeq Quartz photograph from HMT Watches](https://www.hmtwatches.in/storage/app/public/image/all_images/2409251730240620.jpg).*

## Dashboard tour

Open a step to see what a collector sees. The first two steps use the saved inventory. The last uses a controlled listing response to show the alarm.

<details>
<summary><strong>Search for Utsav</strong> · eight matching watches</summary>

<picture>
  <source media="(max-width: 600px)" srcset="docs/images/dashboard-utsav-mobile.webp">
  <img src="docs/images/dashboard-utsav.webp" width="100%" alt="The actual dashboard with Utsav in the search box and matching watch cards underneath.">
</picture>

Type **Utsav** in **Search watches**. Eight cards match. The counters still show **46 tracked**, **14 in stock** and **32 out of stock** because they describe the full saved inventory. **No scan yet** tells you these are the starting values. Searching by image filename also works.

</details>

<details>
<summary><strong>Compare the stock filters</strong> · three available, five unavailable</summary>

Choose **In Stock** with the search still set to Utsav. The three saved matches are **BLN 01 IPL** at ₹2,100 and **BLS 80 White** and **Yellow** at ₹2,326 each.

![In Stock tab selected with three matching photographed Utsav models.](docs/images/filter-available.webp)

Switch to **Out of Stock** to see the other five matches. The first row is shown below. Clear the search and select **All Watches** to restore the full view. Filters only change the displayed cards, so an alert can still arrive for a watch outside the search.

![Out of Stock tab selected with the first row of unavailable Utsav models.](docs/images/filter-unavailable.webp)

</details>

<details>
<summary><strong>Follow a Tareeq restock</strong> · from the saved card to the alarm</summary>

![Recorded demonstration of a Tareeq Quartz changing from out of stock to in stock, opening the alarm, and appearing in the updated dashboard.](docs/images/restock-walkthrough.gif)

Here the saved Tareeq Quartz is out of stock. **Start Tracking** initiates a scan and the example response lists it as available. The dashboard opens **Back In Stock!** and the **Restocked** counter becomes one. Select the watch image to visit HMT or **Dismiss Alarm** to silence the repeating sound. The recording is silent.

</details>

## How a scan becomes an alert

The [local Python server](hmt_proxy.py) serves the dashboard and retrieves the [HMT homepage](https://www.hmtwatches.in/) and [Premium Watches listing](https://www.hmtwatches.in/hmt_premium_watches). The [browser parser](index.html#L824) reads product cards and uses each image filename as a key, so a watch listed on both pages counts once. A card containing “out of stock” is marked unavailable. Other matching cards are treated as in stock.

| Stored state | Current scan | Result |
| --- | --- | --- |
| Out of stock | In stock | Update the watch and sound the alarm. |
| No entry yet | In stock | Add the watch and sound the alarm. |
| In stock | In stock again | Update quietly. |
| Any saved state | Watch absent | Keep the last known state. |

Inventory persists in this browser’s local storage. **Restocked** counts distinct watches that triggered an alarm since the dashboard loaded. Page layout changes or a new image filename can affect matching. Confirm availability on the official listing before ordering.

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

<details>
<summary><strong>Live refresh failed or the inventory looks stale</strong></summary>

Check that the local server is running and the HMT pages open in your browser. Then use **Refresh** during tracking. The browser tries public proxy services when its local fetch fails. One page returning usable products is enough for a partial scan. If both yield no usable cards, the dashboard retains its saved values. **Last** records the latest attempt, including a failed one.

</details>

HMT Restock Radar is an independent collector project. All purchases take place on HMT’s website.
