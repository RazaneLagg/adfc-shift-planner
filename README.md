# 🏭 ADFC Workforce Scheduling & Shift Planner

> AI-powered shift planning web application for the oil & gas industry — automating workforce scheduling using Genetic Algorithms with hard and soft constraint satisfaction.

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=flat-square&logo=flask)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=flat-square&logo=react)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-336791?style=flat-square&logo=postgresql)
![Genetic Algorithm](https://img.shields.io/badge/AI-Genetic%20Algorithm-green?style=flat-square)

---

## 📌 Overview

Manual shift scheduling across ADFC's multiple bases leads to errors, inefficient communication, and poor workforce visibility. This project automates the entire scheduling process using a **Genetic Algorithm** that respects complex operational and HR constraints — deployed as a full-stack locally hosted web application.

**My contribution:** Genetic Algorithm design, chromosome encoding, fitness function engineering, constraint modelling, and backend integration.

> 🔗 Full project: [github.com/imane-Aissat/adfc-website-2](https://github.com/imane-Aissat/adfc-website-2)

---

## 🎯 Problem Statement

ADFC operates on **4×4 and 6×3 rotation systems** across multiple bases. The scheduling challenges include:
- Room capacity constraints across bases
- Fixed team composition requirements
- Avoiding shift and room conflicts
- Fair workload distribution among employees

---

## ⚙️ Genetic Algorithm — My Core Contribution

### Chromosome Structure
Each chromosome encodes a **9-week schedule per employee**, capturing:
- Team assignment
- Shift type (day/night/off)
- Room allocation

### Fitness Function
```
Fitness = Σ(soft constraint scores) - Σ(hard constraint penalties)
```

The algorithm **maximises** the fitness score by rewarding valid schedules and penalising constraint violations.

### Constraints

**Hard Constraints (must not be violated)**
| Constraint | Description |
|---|---|
| Room uniqueness | One room per employee at a time |
| Reserved rooms | 5 rooms always kept free |
| Room capacity | Max 72 total rooms |
| Team composition | 1 supervisor + 4 team members |
| No conflicts | No room or shift overlaps |

**Soft Constraints (optimised)**
- Fair workload distribution across employees
- Stable team composition across rotations

### Results
- **40% reduction** in scheduling conflicts vs manual process
- Validated on real ADFC operational data

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Scheduling Algorithm** | Genetic Algorithm (Python) |
| **Backend** | Flask (Python) |
| **Frontend** | React |
| **Database** | PostgreSQL via Supabase |

---

## 📁 Project Structure

```
adfc-shift-planner/
├── GA_ADFC.ipynb          # Genetic Algorithm — core implementation
├── backend/               # Flask API
│   ├── app.py
│   └── ...
├── frontend/              # React app
│   └── ...
└── README.md
```

---

## ▶️ How to Run the Algorithm

```bash
git clone https://github.com/RazaneLagg/adfc-shift-planner
cd adfc-shift-planner
pip install -r requirements.txt
jupyter notebook GA_ADFC.ipynb
```

---

## 🔑 Key Design Decisions

- **Genetic Algorithm over exact solvers** — chosen for its flexibility with large, complex constraint spaces where exact methods (e.g. ILP) become intractable
- **Chromosome encoding** — 9-week window captures full rotation cycles for both 4×4 and 6×3 systems
- **Penalised fitness** — hard constraints carry heavy penalties to ensure feasibility, soft constraints guide optimisation toward fair schedules

---

## 👩‍💻 Author

**Razane Lagagna** — Genetic Algorithm design & implementation, constraint modelling  
Industrial project in collaboration with ADFC SPA — ENSIA, 2024–2025  
Team: Razane Lagagna, Imane Aissat, Billel Khiri, Feriel Rouania, Yani Ameziane
