# Africa Urbanization & Population Insights (2000–2025)

An exploratory demographic data analysis of population growth and urbanization across 54 African countries between 2000 and 2025, with a dedicated focus on Gabon.

The project combines United Nations World Urbanization Prospects 2025 (WUP 2025) data with supplementary World Bank World Development Indicators (WDI).

## Project objectives

- Analyze population growth across 54 African countries.
- Examine the evolution of urban and rural populations.
- Measure changes in urbanization between 2000 and 2025.
- Compare Gabon's demographic trajectory with continental trends.
- Assess data quality and methodological differences between WUP and WDI.

## Key findings

### Africa

| Indicator | 2000 | 2025 | Change |
|---|---:|---:|---:|
| Total population | 829.38 million | 1,548.04 million | +86.65% |
| Urban population | 541.32 million | 1,130.59 million | +108.86% |
| Rural population | 288.07 million | 417.45 million | +44.91% |
| Urban population share | 65.27% | 73.03% | +7.77 percentage points |

### Gabon

- Total population: 1,275,572 (2000) to 2,593,130 (2025), an increase of 103.29%.
- Population compound annual growth rate (CAGR): 2.88%.
- WUP urban population share: 78.21% (2000) to 83.59% (2025).
- Population growth ranking: 15th out of 54 African countries.
- 2025 urban population share ranking: 10th out of 54.
- Increase in urban population share ranking: 33rd out of 54.

These findings use WUP 2025 definitions unless otherwise specified.

## Data sources

### 1. United Nations — World Urbanization Prospects 2025

- Organization: UN DESA, Population Division.
- Dataset: WUP2025-F01.
- Reference: POP/DB/WUP/Rev.2025/F01.
- Geographic coverage: 54 African countries.
- Period: 2000–2025.
- Source file: `WUP2025-F01-Degree-of-Urbanization_Pop_by_category.xlsx`.
- License: CC BY 3.0 IGO.
- [Official dataset download](https://population.un.org/wup/assets/Download/Countries%20and%20Aggregates/WUP2025-F01-Degree-of-Urbanization_Pop_by_category.xlsx).

### 2. World Bank — World Development Indicators

World Bank indicators are used as supplementary demographic data and for consistency comparisons.

Indicators include:
- `SP.POP.TOTL` — Population, total.
- `SP.URB.TOTL` — Urban population.
- `SP.URB.TOTL.IN.ZS` — Urban population (% of total population).
- `SP.RUR.TOTL` — Rural population.

- [World Bank Open Data](https://data.worldbank.org/)
- [World Bank API documentation](https://datahelpdesk.worldbank.org/knowledgebase/topics/125589-developer-information)

Please consult the original source terms and attribution requirements when reusing the data.

## Methodology and data considerations

- The analysis covers 54 African countries over 26 years (2000–2025).
- The integrated dataset contains 1,404 country-year observations.
- WUP urban population is calculated from the Cities and Towns components.
- The WUP `Cities and Towns` category is an aggregate and must not be added again to its components.
- WUP and WDI urbanization indicators can use different definitions. Their values are therefore not treated as directly interchangeable.
- Data quality checks include country-year uniqueness, missing observations, consistency checks and comparisons between sources.
- Urban population growth is not attributed exclusively to rural-to-urban migration. Natural increase, migration and geographic reclassification may all contribute.

## Repository structure

```text
africa-urbanization-population-insights/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/
│   ├── processed/
│   └── metadata/
├── notebooks/
│   ├── 01_data_discovery.ipynb
│   ├── 02_data_preparation_integration.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_data_visualization_storytelling.ipynb
│   └── 05_final_insights_analytical_report.ipynb
└── outputs/
    ├── figures/
    ├── reports/
    └── tables/
```

## Visual highlights

### Population growth across Africa

![Africa population evolution](outputs/figures/01_africa_population_evolution.png)

### Urban and rural population evolution

![Africa urban and rural population](outputs/figures/03_africa_urban_rural_population_evolution.png)

### Gabon compared with Africa

![Gabon population index](outputs/figures/04_gabon_vs_africa_population_index.png)

![Gabon urban share](outputs/figures/05_gabon_vs_africa_urban_share.png)

## Analytical report

The complete report is available in the repository:

- [Final analytical report (PDF)](outputs/reports/africa_urbanization_final_report.pdf)
- [Final analytical report (Markdown)](outputs/reports/africa_urbanization_final_report.md)

## Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- OpenPyXL
- Requests
- Git and GitHub

## Reproducing the analysis

The notebooks are numbered in execution order:

1. `01_data_discovery.ipynb`
2. `02_data_preparation_integration.ipynb`
3. `03_exploratory_data_analysis.ipynb`
4. `04_data_visualization_storytelling.ipynb`
5. `05_final_insights_analytical_report.ipynb`

The raw source files and processed datasets are included in the repository. Run the notebooks in order in a Python environment with the dependencies listed in `requirements.txt`.

The notebooks were developed in Google Colab. Review and adapt any environment-specific file paths when running them outside the original Google Drive environment.

## License

The original code in this repository is released under the MIT License. See [LICENSE](LICENSE).

This license does not replace or modify the licenses and terms applicable to third-party datasets. In particular, the UN WUP 2025 dataset is distributed under CC BY 3.0 IGO. World Bank data remain subject to the World Bank's applicable terms.

## Author

**Paul Allan Junior Meye Sika**  
AI & Data Engineer | Founder of Auralis Technology

GitHub: [@paulallan2206](https://github.com/paulallan2206)
