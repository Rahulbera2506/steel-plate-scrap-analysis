# Steel Plate Scrap Analysis

> **Note:** This project uses **simulated data** created for analysis practice.

## Business Problem
A steel plate plant runs 5 machines across 3 shifts. Scrap has been high in 2025, which wastes material and costs money. Management does not know which machine, shift or defect causes it.

## Dashboard
![Dashboard](dashboard/dashboard_screenshot.png)

## Key Findings
- 161,900 plates produced, 8,592 scrapped: scrap rate of **5.31%**.
- **Machine M03** has the highest scrap rate (**7.29%**) and is the only machine above the plant average.
- **Scratch** causes about **34%** of all scrapped plates.
- **Night shift** has the highest shift scrap rate (**5.89%**).
- Scrap cost: about **₹68 lakh** (some rows had no cost recorded, so this is a minimum).

## Why (clues, not proof)
The data suggests M03 is the main source of scrap. The exact cause must be confirmed on the shop floor.

## Recommendations
1. Inspect and calibrate M03 first.
2. Add a surface check for scratches.
3. Review night shift inspection steps.

## Process
1. **Clean** in Power Query: standardised machine, shift and defect names, fixed text and number formats, and handled blank values.
2. **Analyse** in PostgreSQL (`sql/steel_analysis.sql`).
3. **Visualise** in Power BI (`dashboard/`).

## Tools
Power Query, PostgreSQL, SQL, Power BI, DAX, Excel

## Notes
- The data is simulated.
- Blank dates, shifts, defect types and costs were not guessed. They appear as "Unknown" or are left out of the monthly trend.
- There is no area or region column, so location is measured by machine.

## Author
Rahul Bera | [LinkedIn](https://www.linkedin.com/in/rahul-bera-17b9423ab)
