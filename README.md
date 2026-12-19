# EcoTrace — Scope 1–3 Carbon Calculator Studio

Interactive carbon footprint accounting and decarbonization planning studio for **Personal** and **Enterprise (GHG Protocol Scope 1, Scope 2, Scope 3)** emissions, calibrated to **EPA 2024** and **UK DEFRA 2024** conversion factors.

## Features

- **Dual-Mode Carbon Engine (`src/engine/carbonMath.ts` & `backend/carbon_engine.py`)**
  - **Personal Footprint**: Daily commute distance & drivetrain (`EV`, `Hybrid`, `Petrol`, `Diesel`, `Transit`, `Active`, or custom `kg CO2e/km`), short-haul & long-haul flight hours, grid electricity & renewable share, natural gas heating, dietary profile, local produce share, retail goods spend, and circular waste/composting.
  - **Enterprise Scope 1–3**: Corporate headcount, Scope 1 fleet fuel & natural gas, Scope 2 facility electricity & renewable PPA coverage, Scope 3 employee commute, cloud/AI compute spend, and supply chain procurement.
  - **Custom Emission & Offset Builder**: Add custom line items (`+tCO2e/yr` emissions or `-tCO2e/yr` verified offsets).
- **Synchronized Sliders & Direct Numeric Inputs**: Every parameter supports both fluid range sliders and direct numeric entry.
- **LOW / MODERATE / HIGH Carbon Diagnostics**: Evaluates each parameter, emission category, and overall footprint against the Paris 2030 recommended safe threshold (`≤ 2.30 tCO2e/yr` Personal; `≤ 1.90 tCO2e/employee/yr` Enterprise).
- **Executive Carbon Audit PDF Report**: Built-in print-ready PDF audit dossier with overall carbon verdict, KPI summary cards, category threshold breakdown table, and prioritized decarbonization action plan.

## Project Structure

```text
ecotrace/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── public/
│   ├── favicon.svg
│   └── assets/
│       └── bg-hero.jpg
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── index.css
│   ├── vite-env.d.ts
│   ├── components/
│   │   ├── EcoTraceLogo.tsx
│   │   ├── Skiper40Components.tsx
│   │   └── SvgGauges.tsx
│   └── engine/
│       └── carbonMath.ts
└── backend/
    └── carbon_engine.py
```

## Getting Started

### Run the React + Vite Development Server

```bash
npm install
npm run dev
```

### Run the Python Reference Engine & Unit Tests

```bash
python3 backend/carbon_engine.py
```
