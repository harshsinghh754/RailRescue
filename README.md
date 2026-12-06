# 🚆 RailRescue — Fire Brigade Train (FBT) Control Room

> **Rapid Response, Safe Railways** — A real-time emergency dispatch, fleet telemetry, and incident command center concept designed for Indian Railways Fire Brigade Train (FBT) operations.

---

## 📌 Problem Statement
During high-severity railway fire incidents (such as coach fires on long-distance express routes), control room operators must simultaneously track incident severity, locate the nearest standby Fire Brigade Train (FBT), calculate track-based ETAs, monitor site weather conditions, and coordinate live with onboard commanders. Fragmented communication slows down dispatch decisions during the critical golden hour.

**RailRescue** unifies incident triage, automated nearest-unit recommendation, live geospatial tracking, and direct crew communication into a single high-contrast command console.

---

## 🎯 Key Features & Modules

### 1. Command Header & Global Alert Bar
* **System Health & Telemetry Status:** Real-time operational status indicator (`All Systems Normal`), synchronized IST clock, and authenticated station identifier (`Control Room 01`).
* **Persistent Emergency Trigger:** High-visibility `EMERGENCY ALERT` button accessible across all views for immediate escalation.

### 2. Overview View (Triage & Dispatch)
* **Active Incident Card:** Displays incident classification (e.g., `Coach Fire (B1)`), affected train (`12431 Rajdhani Express`), corridor location (`Between Viramgarh & Luni`), exact kilometer post (`Km. 322/14`), severity badge (`HIGH`), and live visual incident snapshot.
* **Nearest FBT Unit Recommendation:** Automatically surfaces the closest response unit (`FBT-02` departing `Luni Junction`), displaying distance (`15 km`), live speed (`78 km/h`), calculated ETA (`05:30 AM IST`), and one-click map tracking.
* **Active FBT Fleet Readiness:** Compares `En Route` and `Standby` units (`FBT-02`, `FBT-03`, `FBT-01`) sorted by proximity and ETA.
* **Site Environmental Telemetry:** Live temperature (`36°C`), humidity (`28%`), wind speed/direction (`12 km/h`), and visibility (`8 km`) to assess fire-spread risk.
* **Quick Actions & Audit Ticker:** One-tap execution for `Raise Emergency`, `Dispatch FBT`, `Contact Crew`, `Update Status`, and `View Reports`, paired with a chronological `Recent Activity` log.

### 3. Live Operations View (Geospatial & Field Execution)
* **Live Tracking Map:** Interactive corridor map plotting FBT unit position, speed, intermediate railway junctions, and the exact incident marker (`Km. 322/14`).
* **Route & Progress Linear Tracker:** Station-by-station progress bar showing distance covered, remaining distance, live speed, and countdown ETA.
* **Passenger & Severity Context:** Surfaces onboard passenger count (`988`) and active incident state alongside live visual verification.
* **Crew Communication Console:** Direct real-time messaging channel between Control Room operators and the `FBT-02 Commander`.

---

## 🛠️ Design & Product Artifacts
* **UI/UX Wireframes & High-Contrast Console Design:** Designed in **Figma** with high-visibility color coding (Red for active alerts, Green for en-route/ready status, Yellow high-contrast panels for rapid control room readability).
* **Product Requirements Document (PRD):** Complete functional specifications, user personas, dispatch logic, telemetry requirements, and success metrics included in [`RailRescue_PRD.pdf`](./RailRescue_PRD.pdf).

---

## 🚀 Future Roadmap
* **Resources Module:** Real-time inventory tracking for water/foam tank levels, firefighting equipment readiness, and crew shift rosters per FBT unit.
* **Automated Kavach / Signaling Integration:** Direct telemetry ingestion from railway signaling blocks to auto-trigger incident alerts without manual reporting lag.
* **Predictive ETA Engine:** Dynamic ETA recalculation factoring in track congestion, speed restrictions, and loop-line clearances.

---

## 👤 Author
**Harsh Singh**  
*B.S. in Data Science & Applications (IIT Madras) | B.Sc. (Hons.) Electronics (University of Delhi)*  
* Focus Areas: Product Management, UI/UX Systems Design, Data Analytics & Railway Operations Tech
