# VoltRide: Orchestrated Conversion Efficiency
> **A Data-Driven Strategy for EV Fleet Optimization**

| | |
|---|---|
| **Project Name** | VoltRide: Orchestrated Conversion Efficiency |
| **Hackathon** | DecodeX 2026 (NL Dalmia Synapse) |
| **Organizer** | NLD Synapse / Apna |
| **Hackathon URL** | [Event Page](https://apna.co/contests/nl-dalmia-synapse-decodex-2026) |
| **Live Demo** | [View Report](docs/VoltRide_Business_Case_Report.pdf) |
| **Team Lead** | Divyanshu Patel |

[![Stress Heatmap](assets/task1_stress_heatmap.png)](assets/task1_stress_heatmap.png)

## 📌 Executive Summary
VoltRide faces a critical challenge: skyrocketing demand coupled with declining customer satisfaction. Our analysis identifies the root cause not as a shortage of vehicles or chargers, but as a **temporal mismatch** between charging schedules and peak demand—a phenomenon we call the **"EV Operational Trap."**

We propose a data-driven strategy to synchronize charging with demand patterns. Our key findings indicate that **Smart-Charging Incentives** offer the highest impact-to-effort ratio (2.67), potentially reducing peak-hour cancellations by **20-30% within 60-90 days**.

## 🚨 The Problem: "The EV Operational Trap"
Unlike traditional ride-hailing services, EV fleets operate under a strict temporal constraint: charging downtime.
- **The Trap**: Introducing more vehicles without synchronizing schedules exacerbates inefficiency.
- **The Reality**: Vehicles are often charging exactly when customer demand peaks.
- **The Impact**: A **29.6% cancellation rate** across 2,500 transactions, driven by structural inefficiency.

## 📊 Data Analysis & Key Insights

### 1. Demand-Supply Stress Mapping
We analyzed the supply-demand gap across all city-zone-hour combinations.
- **Highest Risk**: Mumbai Zone 1 at **10:00 AM** with an **83.3% fulfillment gap**.
- **Insight**: The morning commute rush aligns perfectly with a lack of charge-ready vehicles. The fleet is simply not ready when it's needed most.

### 2. Cancellation Driver Decomposition
We broke down cancellation sources to prioritize interventions.
- **Rider-Initiated**: **45.3%** (Primary driver: long wait times)
- **Driver-Initiated**: 34.0%
- **System-Initiated**: 20.7%

**Conclusion**: Rider and Driver cancellations together account for **79.3%** of all failures, confirming that service unavailability is the core issue.

[![Pareto Analysis](assets/task2_pareto_cancellations.png)](assets/task2_pareto_cancellations.png)

### 3. Idle Asset Opportunities
- **opportunity**: Bengaluru Zone 4 shows an **idle ratio of 31.6**, presenting an immediate opportunity for redeployment to high-demand zones.

## 📂 Repository Structure
```
/
├── assets/          # Project visualizations and charts
├── docs/            # Full business case reports and supplementary notes
├── data/            # Original datasets used for analysis
└── README.md        # Project overview (this file)
```

## 🚀 Key Recommendations
1.  **Smart-Charging Incentives**: Shift charging times to low-demand hours.
2.  **Temporal Optimization**: Align fleet deployment schedules with predicted demand peaks (e.g., morning rush).
3.  **Strategic Redeployment**: Move idle assets from low-utilization zones (e.g., Bengaluru Zone 4) to high-stress areas.
