# OpenRTB DSP Architecture, Campaign Performance & Automated ROAS Guard

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Vectorized_Analytics-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![OpenRTB](https://img.shields.io/badge/Protocol-OpenRTB_Simulation-10B981?style=flat)](#)
[![Google Colab](https://img.shields.io/badge/Environment-Google_Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white)](#)

An end-to-end **Programmatic AdTech & Growth Engineering** case study demonstrating how a Demand-Side Platform (DSP) decouples real-time ad auction execution (**Hot Path**) from automated post-auction ROAS/CPA analytics and budget-leak protection (**Cold Path**).

---

## Executive Summary (STAR Framework)

* **Situation:** In high-frequency programmatic advertising, manual campaign monitoring cannot react fast enough to broken conversion pixels or Invalid Traffic (IVT), resulting in silent budget leaks across live DSP auctions.
* **Task:** Architect a decoupled Python pipeline capable of handling real-time SSP auction payloads (`ad_space_auction`), calculating vectorized performance metrics (CTR, CVR, CPA, ROAS), and executing automated bid-multiplier rules.
* **Action:**
  1. Built an **OpenRTB Hot Path simulator** with pre-bid targeting/IVT filtering and **Bid Shading** (`1.15x` above SSP bid floor).
  2. Integrated **live HTTP POST ingestion** streaming structured JSON auction payloads (`Google_Ad_Manager_Simulated`, `$1.50` bid floor) to a cloud Webhook endpoint.
  3. Engineered a **Pandas Cold Path engine** (`np.select`) to audit attribution health, flag compromised pixels, and output automated bid adjustments (`SCALE_UP +30%` vs. `CRITICAL_PAUSE -100%`).
* **Result:**
  * **2 ms Endpoint Ingestion:** Verified live JSON webhook delivery (`285 bytes`, `0.002 sec` response time).
  * **23.77% Budget Leak Isolated:** Automatically detected and paused `CMP_03_BrokenPixel` (`$0.2719` wasted spend, `0` conversions), lifting healthy-campaign ROAS from **334.91x** (blended) to **439.33x** (healthy-only).

---

## System Architecture & Data Flow

```text
[SSP Ad Space Auction] ──(HTTP POST JSON / 2ms)──> [Webhook Cloud Endpoint]
         │
         ▼
[Hot Path: OpenRTB Engine (<50ms SLA)]
  ├── Pre-Bid Geo / OS Validation
  ├── IVT / Click Fraud Filter
  └── Dynamic Bid Shading (Floor Validation)
         │
         ▼
[Cold Path: Pandas Analytics & Budget Guard]
  ├── Vectorized KPI Engine (CTR, CVR, CPA, ROAS)
  ├── Anomaly Detection (Attribution_Status == 'Compromised')
  └── Automated Action Output -> campaign_report.csv
Campaign Performance & ROAS AnalysisThe table below reflects the actual output exported to data/campaign_report.csv across 4 simulated programmatic campaigns (544 total impressions, 84 clicks, 14 conversions, $1.144 total spend, and $383.14 total revenue):Campaign IDAttribution StatusImpressionsClicksConversionsSpend ($)Revenue ($)CTR (%)CVR (%)CPA ($)ROASAutomated AdsOps ActionCMP_01_ScalerHealthy141185$0.2799$117.8712.77%27.78%$0.06421.11xSCALE_UP (+30% Bid Multiplier)CMP_02_RetargetingHealthy151285$0.3177$144.1718.54%17.86%$0.06453.79xSCALE_UP (+30% Bid Multiplier)CMP_03_BrokenPixelCompromised123200$0.2719$0.0016.26%0.00%$0.270.00xCRITICAL_PAUSE (-100% Bid)CMP_04_HighROASHealthy129184$0.2745$
Key Analytical Takeaways
Mean Performance (All Campaigns): Mean ROAS of 329.02x (std: 219.76), Mean CVR of 16.97%, Mean CPA of $0.115.

Budget Protection Impact: CMP_03_BrokenPixel generated a healthy CTR (16.26%) but 0% CVR due to broken attribution. Without automated rules, it consumed 23.77% of total campaign spend with zero return.

Live API Integration Proof (SSP Auction Webhook)
Real-time HTTP POST payload successfully sent from Google Colab (python-requests/2.32.4) to the cloud Webhook endpoint:

Event: ad_space_auction

SSP Source: Google_Ad_Manager_Simulated

Ad Unit: ad_space_header_01 (728x90, 300x250 banner) | Bid Floor: $1.50 USD
How to Run
Open notebooks/openrtb_dsp_adsops_simulation.ipynb directly in Google Colab.

Replace WEBHOOK_URL with your unique endpoint from Webhook.site and set SEND_LIVE_WEBHOOK = True.

Run all cells to generate fresh auction logs, inspect live POST payloads, and export campaign_report.csv.

Author: Fandy Alfando Yoku — Performance Marketing & Growth Engineering

Execution Latency: 0.002 sec (285 bytes)
<img width="1366" height="741" alt="Screenshot 2026-12-03 18 46 57" src="https://github.com/user-attachments/assets/54ec2217-1261-499b-99fb-4709ee8fe7ac" />
