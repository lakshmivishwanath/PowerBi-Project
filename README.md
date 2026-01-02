#  Global Fossil Fuel CO₂ Emissions Dashboard

This project is a **Power BI dashboard** that visualizes **global fossil fuel CO₂ emissions** across countries, fuel types, and time.

The dashboard helps understand:
- Which countries emit the most CO₂
- Which fuel type contributes the most
- How emissions changed over time



##  Dashboard Overview

### Key Metrics (Cards)
- **Total Fossil Fuel Emissions**: 33,518 MtCO₂
- **Highest Emitting Country**: China
- **Top Fuel Type**: Coal
- **Year-over-Year Growth**: 1.2%

### Visualizations Used
- **Pie Chart** – Share of emissions by fuel type (Coal, Oil, Gas, Cement)
- **Bar Chart** – Top emitting countries
- **Line Chart** – Global emissions over time (1900–2020)
- **Table** – Country-wise fuel breakdown



##  Tools & Technologies
- **Power BI Desktop**
- **CSV Dataset** (custom-created)
- **DAX** (for measures)



##  Files Included
- `global_fossil_fuel_emissions.csv` → Dataset file
- `README.md` → Project documentation



##  How to Open This in Power BI (Step-by-Step)

1. Download and install **Power BI Desktop**
2. Open **Power BI Desktop**
3. Click **Get Data → Text/CSV**
4. Select `global_fossil_fuel_emissions.csv`
5. Click **Load**

### Create Visuals (Same Like Your Screenshot)
- Use **Card visuals** for totals
- **Pie Chart** → Fuel Type vs Emissions
- **Bar Chart** → Country vs Emissions
- **Line Chart** → Year vs Emissions
- **Table** → Country + Fuel columns



##  Suggested DAX Measures
```DAX
Total Emissions = SUM('Emissions'[Value])

YoY Growth =
DIVIDE(
    [Total Emissions] - CALCULATE([Total Emissions], PREVIOUSYEAR('Emissions'[Year])),
    CALCULATE([Total Emissions], PREVIOUSYEAR('Emissions'[Year]))
)
```

##  Learning Outcome
- Power BI data modeling
- Data visualization best practices
- CO₂ emission analysis


 **This project is resume-ready and interview-ready.**

If you want, I can also:
- Create a **PBIX template layout**
- Write **resume project description**
- Add **Power BI interview questions**

