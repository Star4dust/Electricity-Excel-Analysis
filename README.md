# Electricity generation analysis in Excel

An Excel workbook comparing electricity generation by source, coal dependence and wind and solar share for 20 countries from 2000 to 2025, with a focus on South Africa.

**Tools:** Microsoft Excel (formulas, Tables, charts, data validation, conditional formatting)

## What's in the workbook
| Sheet | Purpose |
|---|---|
| Country Explorer | Pick a country and year from drop-downs to see generation, coal share, wind and solar share, generation per person and a stacked chart of generation by source. |
| Compare | Compare all 20 countries for any year, with data bars, a coal share rank and South Africa highlighted. |
| Data | The full dataset as an Excel Table (`tblEnergy`) with calculated columns for coal share, wind and solar share, kWh per person and region. |
| Regions | Country to region lookup used by the formulas. |
| About | How to use the workbook, a legend and the data source. |

## Excel features used
- `SUMIFS` for multi-criteria totals by country and year
- `INDEX` and `MATCH` for lookups that work in every version of Excel
- `RANK`, `IF` and `IFERROR` for rankings and clean handling of missing data
- Data validation drop-downs for the country and year inputs
- Conditional formatting (data bars and row highlighting)
- Excel Tables for structured data
- Charts: stacked area and bar

## Key results (2025)
- South Africa generated 242.8 TWh, with 81.4% from coal, the highest coal share of the 18 countries with 2025 data.
- Wind and solar supplied 12.7% of South Africa's electricity.
- South Africa generated about 3,749 kWh per person.
- Its coal share is 11.7 percentage points lower than in 2000.

## Notes
- Electricity is in terawatt-hours (TWh). The "other" source combines oil, biofuel and other renewables.
- Missing values for a source were treated as zero where a country reports a total.
- Indonesia and Saudi Arabia have no 2025 data in the source, so they show zeros for that year.
- The region groups were made for this project and are not an official classification.

## Data source
Our World in Data energy dataset: https://github.com/owid/energy-data. It compiles data from Ember, the Energy Institute and other sources. Credit Our World in Data if you reuse the data, and check the source repository for its current licence terms.


