# Taiwan Earthquake Tracker 🌋

This project automatically crawls and visualizes Taiwan earthquake reports (including both "Significant Felt Earthquakes" and "Local Felt Earthquakes") from the **Central Weather Administration (CWA) Open Data Platform**. It structures the raw data into a clean, unified JSON payload, updates the project readme table, and serves a premium glassmorphism Single Page Application (SPA) web dashboard for easy browsing.

The tracker is designed for automated data version control using **GitHub and PythonAnywhere scheduled tasks**. By committing data updates directly to `data/earthquake.json`, your GitHub commit history serves as a long-term historical database.

---

## 📂 Project Directory Structure

*   `earthquake_tracker.py` - Core Python CLI (handles fetching, parsing, sorting, updating README, and hosts local HTTP server).
*   `cwa_crawler_pa.py` - Lightweight headless Python crawler designed for periodic runs on **PythonAnywhere**.
*   `config.json` - Shared configurations (containing API Key, dataset IDs, and local server port settings).
*   `index.html` - Web dashboard main SPA structure.
*   `style.css` - Glassmorphism stylesheet featuring a premium dark theme and responsive layout.
*   `app.js` - Dashboard application logic (JSON parsing, live filtering, and rendering shaking intensities).
*   `run_tracker.bat` - Windows launcher script providing a quick interactive console menu.
*   `run_pa_test.bat` - Windows launcher to test the PythonAnywhere crawler locally.
*   `git_sync.sh` - Linux Shell automation script to crawl and push updates to GitHub.
*   `data/` - Created data directory:
    *   `earthquake.json` - Unified data package containing the latest 50 earthquake records.

---

## 📊 Live Earthquake Report

<!-- EARTHQUAKE_START -->

**⏰ Last Updated (Taipei Time)**: `2026-12-12 11:35:16`

### 🚨 Latest Earthquake Report
- **Report ID**: S20261211065948
- **Origin Time**: `2026-12-11T06:59:48+08:00`
- **Magnitude**: `3.8`
- **Focal Depth**: `11.8 km`
- **Epicenter**: 花蓮縣政府南南西方  66.7  公里 (位於花蓮縣卓溪鄉)
- **Max Intensity**: **2級**
- **Report Content**: 12/11-06:59花蓮縣卓溪鄉發生規模3.8有感地震，最大震度花蓮縣萬榮、南投縣玉山、臺東縣利稻2級。

![Earthquake Report Map](https://scweb.cwa.gov.tw/webdata/OLDEQ/202612/2026121106594838_H.png)


### 🗺️ Recent 10 Earthquake Records
| Report ID | Origin Time | Epicenter Location | Mag | Depth (km) | Max Intensity | Type |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| S20261211065948 | 2026-12-11T06:59:48+08:00 | 花蓮縣政府南南西方  66.7  公里 | 3.8 | 11.8 | **2級** | Local |
| S20261207104534 | 2026-12-07T10:45:34+08:00 | 花蓮縣政府南南西方  88.7  公里 | 3.8 | 16.4 | **2級** | Local |
| S20261206213053 | 2026-12-06T21:30:53+08:00 | 臺東縣政府東北東方  50.1  公里 | 3.7 | 13.2 | **2級** | Local |
| S20261204153406 | 2026-12-04T15:34:06+08:00 | 花蓮縣政府西南方  26.2  公里 | 3.4 | 17.0 | **2級** | Local |
| S20261203021600 | 2026-12-03T02:16:00+08:00 | 花蓮縣政府南方  7.2  公里 | 3.9 | 31.1 | **2級** | Local |
| S20261202200337 | 2026-12-02T20:03:37+08:00 | 宜蘭縣政府南南西方  29.8  公里 | 4.1 | 38.5 | **2級** | Local |
| 115082 | 2026-12-02T12:32:19+08:00 | 宜蘭縣政府南南東方  38.8  公里 | 4.5 | 15.9 | **4級** | Significant |
| S20261130080904 | 2026-11-30T08:09:04+08:00 | 宜蘭縣政府東南方  3.7  公里 | 3.9 | 80.5 | **2級** | Local |
| S20261126172453 | 2026-11-26T17:24:53+08:00 | 花蓮縣政府北北東方  29.4  公里 | 3.1 | 11.0 | **2級** | Local |
| S20261126084347 | 2026-11-26T08:43:47+08:00 | 宜蘭縣政府南南東方  35.1  公里 | 3.7 | 46.4 | **1級** | Local |

<!-- EARTHQUAKE_END -->

---

## 📈 Yearly Statistics

<!-- STATS_START -->

### 📈 Yearly General Statistics
| Year | Significant | Local Area | Total |
| :--- | :--- | :--- | :--- |
| 2026 | 50 | 108 | 158 |

### 🏢 Yearly Felt Earthquakes by County (Intensity >= 1)
| Year | County | Significant | Local Area | Total Felt |
| :--- | :--- | :--- | :--- | :--- |
| 2026 | 花蓮縣 | 44 | 73 | 117 |
| 2026 | 南投縣 | 43 | 48 | 91 |
| 2026 | 宜蘭縣 | 29 | 42 | 71 |
| 2026 | 臺中市 | 39 | 25 | 64 |
| 2026 | 臺東縣 | 30 | 32 | 62 |
| 2026 | 彰化縣 | 37 | 18 | 55 |
| 2026 | 雲林縣 | 37 | 17 | 54 |
| 2026 | 嘉義縣 | 35 | 19 | 54 |
| 2026 | 臺南市 | 28 | 14 | 42 |
| 2026 | 新北市 | 19 | 19 | 38 |
| 2026 | 新竹縣 | 21 | 15 | 36 |
| 2026 | 嘉義市 | 27 | 7 | 34 |
| 2026 | 桃園市 | 19 | 12 | 31 |
| 2026 | 高雄市 | 21 | 8 | 29 |
| 2026 | 苗栗縣 | 20 | 8 | 28 |
| 2026 | 臺北市 | 15 | 10 | 25 |
| 2026 | 屏東縣 | 16 | 5 | 21 |
| 2026 | 新竹市 | 10 | 2 | 12 |
| 2026 | 基隆市 | 8 | 0 | 8 |
| 2026 | 澎湖縣 | 4 | 0 | 4 |

<!-- STATS_END -->

---

## 🛠️ Getting Started & Configurations

### 1. Obtain CWA Open Data API Key
Data is retrieved from the Taiwan Central Weather Administration. A free API key is required:
1.  Sign up on the [CWA Meteorological Data Open Platform](https://opendata.cwa.gov.tw/).
2.  Go to **Member Area -> API Key** and copy your personal Authorization code.

### 2. Configure config.json
Edit or create `config.json` in the root folder, pasting your API key:
```json
{
    "cwa_api_key": "YOUR_CWA_API_KEY_HERE",
    "output_dir": "data",
    "datasets": [
        "E-A0015-001",
        "E-A0016-001"
    ],
    "server_port": 8800
}
```

### 3. Running Locally

#### 💡 Windows (Recommended):
Double-click **`run_tracker.bat`** to open the interactive selection menu:
*   **[1] Fetch Earthquake Data**: Pulls latest data from CWA.
*   **[2] Launch Dashboard**: Starts the local server and automatically opens your browser.
*   **[3] Fetch and Launch**: Performs both actions sequentially.

#### 💻 Command Line (CLI):
*   **Fetch latest earthquake data**:
    ```bash
    python earthquake_tracker.py --fetch
    ```
*   **Launch local HTTP dashboard server** (starts on port `8800` by default; automatically searches for the next open port if occupied):
    ```bash
    python earthquake_tracker.py --serve
    ```
*   **Start server on custom port**:
    ```bash
    python earthquake_tracker.py --serve --port 9000
    ```

---

## 📄 License
This codebase is open source under the MIT License. Meteorological and seismological data is owned by the Central Weather Administration of Taiwan and licensed under the Open Government Data License, version 1.0.
