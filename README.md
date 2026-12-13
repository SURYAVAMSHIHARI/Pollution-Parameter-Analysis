# 🌊 Water Quality & Pollution Parameter Analysis (2013–2024)

An end-to-end data analytics and business intelligence project exploring water quality trends across ponds, tanks, and water bodies over a multi-year period (2013 and 2016–2024). By transforming raw multi-year PDF reports into structured datasets, applying rigorous Python data cleaning, and building an interactive Power BI dashboard, this project uncovers critical environmental shifts in key water health indicators.

---

## 📁 1. Repository Structure

The repository is organized logically to separate raw data ingestion, Python processing scripts, visual assets, documentation, and the final BI deliverable:

```text
├── Assets/                                      # Custom icons & visual elements for the Power BI UI
│   ├── calendar.jpg
│   ├── Do.jpg
│   ├── map.jpg
│   ├── ph1.jpg
│   ├── pollution image.jpg
│   ├── temperature.jpg1.jpg
│   ├── water body.jpg
│   └── water_body-removebg-preview.png
│
├── Codes/                                       # Jupyter Notebooks for ETL, cleaning & EDA
│   ├── code for data sepration.ipynb            # Extracts and separates tabular data from raw PDFs
│   ├── DA cleaning step wise.ipynb              # Handles missing values, outliers, and schema standardization
│   └── Data Visualization.ipynb                 # Exploratory Data Analysis (EDA) & statistical plotting
│
├── Dashboard/                                   # Interactive Business Intelligence deliverable
│   └── Pollution Parameter Analysis.pbix        # Complete Power BI report file
│
├── Data Collection/                             # Raw multi-year environmental monitoring reports
│   ├── 2013 data.pdf
│   └── Water_pond_tanks_2016.pdf ... 2024.pdf   # Annual water quality datasets (2016–2024)
│
├── KPI/                                         # Metric definitions & business logic
│   └── KPI'S FOR Pollution Parameter Analysis.docx
│
└── README.md                                    # Project documentation
```

---

## 🔄 2. End-to-End Analytics Workflow

To take this project from unstructured annual government/environmental PDFs to an executive-ready dashboard, the data moved through four core stages:

1. **Data Ingestion & Extraction:** Gathered 10 years of water quality monitoring reports (`2013` and `2016–2024`) stored in PDF format. Using Python (`code for data sepration.ipynb`), multi-page tables were parsed, extracted, and separated by parameter and reporting year.
2. **Data Cleaning & Wrangling:** Standardized inconsistent column names, resolved formatting discrepancies across different reporting years, handled null/below-detection-limit (BDL) entries, and unified measurement units (`DA cleaning step wise.ipynb`).
3. **Exploratory Data Analysis (EDA):** Conducted statistical profiling and distribution analysis in Python (`Data Visualization.ipynb`) to spot anomalies, seasonal fluctuations, and long-term correlations between physical and chemical parameters.
4. **BI Modeling & Visualization:** Imported the cleaned master dataset into Power BI (`Pollution Parameter Analysis.pbix`), established a star-schema data model, authored custom DAX measures, and designed a clean, icon-driven interface using custom assets.

---

## 📊 3. KPIs & DAX Measures

The analysis tracks core physicochemical parameters essential for evaluating aquatic ecosystem health and water usability (referenced in `KPI'S FOR Pollution Parameter Analysis.docx`):

* **Temperature ($^\circ\text{C}$):** Monitors thermal variations that directly impact gas solubility and aquatic metabolism.
* **pH Level:** Measures acidity or alkalinity to ensure water remains within safe ecological and regulatory thresholds ($6.5 - 8.5$).
* **Dissolved Oxygen (DO - $\text{mg/L}$):** Tracks oxygen availability critical for sustaining aquatic life; low levels indicate organic pollution or eutrophication.
* **Additional Pollution Indicators:** Evaluates conductivity, Biochemical Oxygen Demand (BOD), and nutrient concentrations across monitored water bodies.

### Core DAX Measures Implemented
* **Average Parameter Values:** `AVERAGE()` aggregations across dynamic date, location, and water-body filters.
* **Year-over-Year (YoY) Variance:** Tracks annual shifts in pollution metrics using `CALCULATE()` and `SAMEPERIODLASTYEAR()` / time-intelligence logic to highlight deteriorating or recovering sites.
* **Safe Limit Compliance %:** Evaluates the proportion of water samples falling within permissible environmental standards.

---

## 💻 4. Codes & Notebooks (`.ipynb`)

All data preparation and preliminary analysis were built in Python using Jupyter Notebooks located in the `Codes/` directory:

| Notebook | Purpose & Key Operations |
| :--- | :--- |
| **`code for data sepration.ipynb`** | Automates the extraction of raw tables from the 10 annual PDF files, splitting mixed records into clean, structured tabular formats ready for transformation. |
| **`DA cleaning step wise.ipynb`** | Executes a step-by-step data hygiene pipeline: stripping whitespace, converting string-encoded numbers to floats, imputing/flagging missing values, and merging yearly files into a single longitudinal dataset. |
| **`Data Visualization.ipynb`** | Generates initial Matplotlib/Seaborn visualizations (boxplots, trend lines, correlation heatmaps) to validate data integrity and uncover early hypotheses prior to dashboarding. |

---

## 📈 5. Dashboard Representation

The Power BI report (**`Pollution Parameter Analysis.pbix`**) translates nearly a decade of environmental data into an intuitive, interactive visual story:

* **Executive KPI Cards:** Highlight real-time averages and min/max ranges for **Temperature**, **pH**, and **Dissolved Oxygen**, enhanced with custom visual icons (`Assets/`).
* **Temporal Trend Analysis:** Multi-year line and area charts tracking parameter trajectories from 2013 through 2024, allowing users to spot long-term degradation or recovery trends.
* **Geospatial & Water Body Breakdown:** Interactive map and categorical visuals comparing pollution levels across specific ponds, tanks, and regions.
* **Dynamic Slicers:** Filter seamlessly by **Year**, **Water Body Type**, and **Location** to drill down from macro trends to localized anomalies.

---

## 💡 6. Key Insights & Takeaways

* **Inverse Relationship Between Temperature & DO:** Consistent with environmental science principles, spikes in water temperature across warmer monitoring periods correspond with noticeable dips in **Dissolved Oxygen (DO)** levels, increasing stress on aquatic habitats.
* **Localized Pollution Hotspots:** While overall pH levels across most monitored tanks remain largely within acceptable regulatory bands, specific high-density or stagnant water bodies exhibit recurring spikes in pollution parameters requiring targeted intervention.
* **Value of Longitudinal Tracking:** Consolidating fragmented PDF reports from 2013–2024 revealed gradual multi-year shifts that single-year snapshots would otherwise miss—demonstrating the importance of automated ETL pipelines for environmental monitoring.

---

### 🚀 How to Use This Repository
1. Clone the repository to your local machine.
2. Explore the `Codes/` folder using Jupyter Notebook or VS Code to review the PDF extraction and cleaning logic.
3. Open `Dashboard/Pollution Parameter Analysis.pbix` in **Microsoft Power BI Desktop** to interact with the visuals and explore the underlying DAX measures.
