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

**⏰ Last Updated (Taipei Time)**: `2027-01-02 16:35:14`

### 🚨 Latest Earthquake Report
- **Report ID**: S20270102044931
- **Origin Time**: `2027-01-02T04:49:31+08:00`
- **Magnitude**: `4.9`
- **Focal Depth**: `47.1 km`
- **Epicenter**: 花蓮縣政府東北東方  90.7  公里 (位於臺灣東部海域)
- **Max Intensity**: **2級**
- **Report Content**: 01/02-04:49臺灣東部海域發生規模4.9有感地震，最大震度花蓮縣鹽寮、雲林縣斗六市2級。

![Earthquake Report Map](https://scweb.cwa.gov.tw/webdata/OLDEQ/202701/2027010204493149_H.png)


### 🗺️ Recent 10 Earthquake Records
| Report ID | Origin Time | Epicenter Location | Mag | Depth (km) | Max Intensity | Type |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| S20270102044931 | 2027-01-02T04:49:31+08:00 | 花蓮縣政府東北東方  90.7  公里 | 4.9 | 47.1 | **2級** | Local |
| S20270101210917 | 2027-01-01T21:09:17+08:00 | 嘉義市政府西南西方  3.4  公里 | 3.3 | 9.3 | **2級** | Local |
| S20261231222807 | 2026-12-31T22:28:07+08:00 | 臺東縣政府南南東方  69.5  公里 | 4.3 | 22.8 | **3級** | Local |
| S20261231193552 | 2026-12-31T19:35:52+08:00 | 花蓮縣政府北北東方  32.3  公里 | 3.6 | 14.6 | **3級** | Local |
| 115084 | 2026-12-31T05:41:19+08:00 | 宜蘭縣政府南南東方  38.3  公里 | 4.2 | 11.0 | **4級** | Significant |
| S20261230000914 | 2026-12-30T00:09:14+08:00 | 宜蘭縣政府東北東方  22.5  公里 | 3.7 | 8.4 | **2級** | Local |
| S20261228060309 | 2026-12-28T06:03:09+08:00 | 花蓮縣政府西南方  31.0  公里 | 3.5 | 23.9 | **2級** | Local |
| S20261228053203 | 2026-12-28T05:32:03+08:00 | 臺北市政府北方  15.0  公里 | 3.1 | 1.5 | **1級** | Local |
| S20261227215610 | 2026-12-27T21:56:10+08:00 | 花蓮縣政府西南方  37.3  公里 | 3.5 | 14.6 | **3級** | Local |
| S20261225021351 | 2026-12-25T02:13:51+08:00 | 臺東縣政府東北方  24.8  公里 | 3.7 | 22.5 | **2級** | Local |

<!-- EARTHQUAKE_END -->

---

## 📈 Yearly Statistics

<!-- STATS_START -->

### 📈 Yearly General Statistics
| Year | Significant | Local Area | Total |
| :--- | :--- | :--- | :--- |
| 2027 | 0 | 2 | 2 |
| 2026 | 52 | 120 | 172 |

### 🏢 Yearly Felt Earthquakes by County (Intensity >= 1)
| Year | County | Significant | Local Area | Total Felt |
| :--- | :--- | :--- | :--- | :--- |
| 2027 | 雲林縣 | 0 | 2 | 2 |
| 2027 | 臺南市 | 0 | 2 | 2 |
| 2027 | 嘉義縣 | 0 | 2 | 2 |
| 2027 | 花蓮縣 | 0 | 1 | 1 |
| 2027 | 臺東縣 | 0 | 1 | 1 |
| 2027 | 臺北市 | 0 | 1 | 1 |
| 2027 | 臺中市 | 0 | 1 | 1 |
| 2027 | 桃園市 | 0 | 1 | 1 |
| 2027 | 新竹縣 | 0 | 1 | 1 |
| 2027 | 新北市 | 0 | 1 | 1 |
| 2027 | 彰化縣 | 0 | 1 | 1 |
| 2027 | 宜蘭縣 | 0 | 1 | 1 |
| 2027 | 嘉義市 | 0 | 1 | 1 |
| 2027 | 南投縣 | 0 | 1 | 1 |
| 2026 | 花蓮縣 | 46 | 81 | 127 |
| 2026 | 南投縣 | 44 | 53 | 97 |
| 2026 | 宜蘭縣 | 31 | 47 | 78 |
| 2026 | 臺中市 | 40 | 27 | 67 |
| 2026 | 臺東縣 | 30 | 36 | 66 |
| 2026 | 彰化縣 | 37 | 19 | 56 |
| 2026 | 雲林縣 | 37 | 17 | 54 |
| 2026 | 嘉義縣 | 35 | 19 | 54 |
| 2026 | 臺南市 | 28 | 14 | 42 |
| 2026 | 新北市 | 20 | 22 | 42 |
| 2026 | 新竹縣 | 22 | 15 | 37 |
| 2026 | 嘉義市 | 27 | 7 | 34 |
| 2026 | 桃園市 | 20 | 12 | 32 |
| 2026 | 高雄市 | 21 | 8 | 29 |
| 2026 | 苗栗縣 | 20 | 8 | 28 |
| 2026 | 臺北市 | 16 | 11 | 27 |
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
