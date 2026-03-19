# 2025–2029 Auto Tariff & Supply Chain Executive Decision Lab Professor Ravi Sarathy 3 2026

This Streamlit web application simulates a US automaker’s strategic decision-making over a **5-year horizon (20 quarters)** under evolving tariffs, competitive dynamics, and supply chain reconfiguration choices.

---

## 🎯 Purpose

The simulation is designed for:
- MBA and undergraduate strategy courses
- Executive education programs
- Corporate strategy workshops

Participants make **quarterly decisions** on pricing, sourcing, and capacity investments while navigating:
- Tariff uncertainty
- Competitive pricing behavior
- Demand elasticity
- Capacity constraints

---

## ⚙️ Core Model Features

### 🕒 Time Horizon
- **20 quarters (Q1 2025 → Q4 2029)**

---

### 🌍 Tariff Dynamics (Path-Dependent)

- Tariffs evolve each quarter using:

τₜ = τₜ₋₁ × (1 + Δ)
Δ ∈ {-15%, -5%, +5%, +15%, +25%, +35%}


#### Starting Tariffs (Q1 2025)
- Canada/Mexico value-added: **0%**
- EU parts: **10%**
- China parts: **25%**
- Imported finished vehicles: **10% (floor)**
- US exports: **10%**

#### Important Constraint
- Imported vehicle tariffs have a **minimum floor of 10%**

---

### 🏭 Supply Chain & Cost Structure

Baseline cost composition:
- **30% US value-added**
- **50% Canada/Mexico value-added**
- **20% imported parts (EU/China split)**

---

### 📈 Demand Model (Elasticity Enabled)

- Demand responds to price via elasticity (default = **–0.6**)
- **Key Fix:** Demand is now separated from capacity
- Base demand = % of capacity (default 90%)
- Ensures price changes visibly affect unit sales

---

### 🏗️ Capacity Investment

Each investment decision:
- Cost: **$2 billion**
- Adds: **+125,000 units/quarter (at full capacity)**
- Ramp: **8 quarters (2 years)** using an **S-curve**

#### Additional realism:
- **Operational drag:** +0.5% cost per ramping plant
- **Staged capex:** spent over ramp period
- **Capital charge:** applied to cumulative invested capital

---

### 🧠 Competitive Dynamics

Each quarter, foreign competitors:

1. Experience tariff impact
2. Pass through **40%, 50%, or 60%** of tariffs
3. Make an independent pricing decision:
 - Raise prices (+3%)
 - Keep prices constant
 - Lower prices (–3%)

Outputs include:
- Competitor price
- Competitor sales
- Competitor reaction

---

### 📊 Outputs Each Quarter

- Your price and unit sales
- Competitor price and sales
- Unit cost and profit per car
- Quarterly and cumulative profit
- Capacity and capacity utilization
- “Capacity constrained?” indicator
- Tariffs in force and next-period tariff changes

---

### 📉 Visualization

Interactive chart shows (by quarter):
- Your price
- Your sales
- Cumulative profit

---

### 📦 Team Submissions

The app generates a downloadable **submission ZIP** containing:
- CSV of all quarterly decisions and results
- Board memo (text or uploaded file)
- Run metadata (seed, elasticity, settings)

---
