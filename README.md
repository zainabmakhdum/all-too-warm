# All Too Warm
## Heat vulnerability and street tree planting equity in NYC

This project examines whether new street trees are being planted equitably across NYC neighborhoods, particularly in areas that are most vulnerable to extreme heat. 

Specifically, this project asks: **how has street tree planting changed across NYC neighborhoods with varying levels of heat vulnerability, existing canopy coverage, and what might the planted species of trees mean for future shade?** 

Using recorded street tree plantings from November 2022 through October 2026 and street canopy coverage from 2021 as a baseline, the analysis explores whether planting activity has shifted toward more heat-vulnerable neighborhoods, whether areas with less existing canopy experienced greater increases in planting, and how the types of trees planted vary across vulnerability levels.

Lastly, the project identifies neighborhoods that may warrant further investigation for future planting opportunities.

## Methodology

This section goes over the data extraction, cleaning, and processing implementation for this project. 

### 1. Data extraction

| Dataset | Extraction method and filters |
|---|---|
| Forestry Tree Points | NYC Open Data API, up to 50,000 records per request. Retrieved records with planting dates between January 1, 2022, and November 23, 2026. |
| Forestry Planting Spaces | NYC Open Data API, up to 50,000 records per request. Retrieved planting spaces with statuses beginning with `Empty`. |
| Planting Site Types | NYC Open Data API, up to 50,000 records per request. Retrieved site IDs and site types from Forestry Planting Spaces and retained only those matching planting space IDs in Forestry Tree Points. |
| Heat Vulnerability Index | NYC Open Data API, up to 50,000 records per request. Retrieved all 184 geographic areas and their corresponding HVI scores. |
| NYC Health Neighborhood Names | Downloaded the CSV and retained geographic codes and neighborhood names. |
| ACS Population and Income | Downloaded 2020–2024 five-year Census estimates and filtered for the 184 study ZCTAs. |
| ZCTA Boundaries and Land Area | Downloaded the 2020 Census geographic boundary file and extracted relevant NYC boundaries and land area measurements. |
| Street Canopy Coverage | Retrieved 2021 block-level canopy measurements through the ArcGIS API in batches of 1,000 records. |
| Geographic Crosswalk | Downloaded the Census LODES crosswalk and retained Census blocks corresponding to the canopy dataset. |
| NYC Parks Approved Street Trees | Extracted scientific names from the published PDF using Python's `pdfplumber` library. |
| Oak Measurements | Extracted mature dimensions from saved Morton Arboretum webpage excerpts and estimated initial crown diameters from the NYC Climate Budget, PDF page 75. |

### 2. Data cleaning

- Standardized identifiers, date formats and scientific species names.
- Examined missing values, duplicate identifiers, repeated planting locations and invalid geographic coordinates.
- Retained records with missing administrative update dates when valid planting dates were available.
- Excluded records without confirmed street classifications or identifiable geographic areas.
- Excluded planting spaces labelled `Empty - DNP` (Do Not Plant).
- Removed duplicate canopy measurements while retaining legitimate outliers identified through box plots.
  
### 3. Geographic mapping

- Used 184 ZIP Code Tabulation Areas (ZCTAs) as the geographic unit of analysis.
- Assigned planting and empty-site coordinates to corresponding ZCTAs.
- Matched Census blocks to ZCTAs using the geographic crosswalk to aggregate street canopy measurements.
- Integrated HVI rankings, population estimates and neighborhood labels using geographic identifiers.

### 4. Temporal analysis and normalization

- The January 1, 2022–November 23, 2026 extract covered four full calendar years (2022–2025) and four full November–October planting cycles. We compared November 2022–October 2024 with November 2024–October 2026.
- Classified areas with Heat Vulnerability Index (HVI) scores of 4 or 5 as highly heat vulnerable.
- Split the 74 high-HVI areas into two groups of 37 using their median 2021 street canopy coverage.
- Calculated annual planting rates per 1,000 residents using 2020–2024 ACS population estimates.

### 5. Species and potential shade

Matched scientific names and cultivars to the [NYC Parks Approved Street Trees guide](https://www.nycgovparks.org/pagefiles/52/Street-Trees-List-For-Permits.pdf) to assign mature height classes. Unmatched trees remained unclassified.

Among high-HVI areas, bur oak gained the most planting share and pin oak lost the most between the first and last cycles. Their estimated crown diameters were compared at planting from the [NYC Climate Budget, PDF p. 75](https://www.nyc.gov/assets/omb/downloads/pdf/exec26/exec26-nyccbta.pdf#page=75) with potential mature widths from the Morton Arboretum’s [bur oak](https://mortonarb.org/plant-and-protect/trees-and-plants/bur-oak/) and [pin oak](https://mortonarb.org/plant-and-protect/trees-and-plants/pin-oak/) profiles. All diameters use the same scale in feet.

### 6. Identifying potential planting opportunities

Calculated median for each measure (see below) across the 74 high-HVI areas. An are is flagged if it met all of the following three conditions:

- 2021 street canopy coverage was below the median.
- Annual plantings per 1k residents were below the median from November 2024 through October 2026.
- Empty street listings per 1k residents were above the median in November 2026.

## Limitations

- The 2021 canopy measurements cannot show how coverage changed after planting - it only referes to canopy measurements recorded in 2021 - the latest available. 
- Actual shade depends on tree survival, growth and site conditions, therefore, we cannot make any determinations based on preliminary analysis. 
- We could not match 31.1% of planting records to a mature height class. Of these, only 17 planting records listed the species as `Unknown`. The remaining records had species names that did not match entries in the [NYC Parks Approved Street Trees guide](https://www.nycgovparks.org/pagefiles/52/Street-Trees-List-For-Permits.pdf). Future work may include a broader reference table.
- Although planting rates were normalized per 1000 residents to account for population differences, smaller populations remain sensitive to changes in planting counts. 
- Sites marked as "Do Not Plant (DNP)" were excluded, remaining empty planting spaces may still have physical or environmental constraints e.g., underground utilities, unsuitable soil conditions, limited sidewalk space etc. Additional factors need to be consider to confirm actual planting feasibility. 

## Key Takeaways

- **Planting activity is increasingly aligned with heat vulnerability** as the growing share of street trees planted in high-HVI areas suggest a shift towards communities facing greater heat-related risks.
- **The 37 high-HVI areas with less street canopy in 2021 accounted for 91.8% of the net increase in recorded plantings** across all 74 high-HVI areas.
- Despite overall gains, 33 of 74 high HVI areas experienced declines in recorded plantings - highlighting disparities the citywide trends can conceal. Therefore, **progress still remains uneven across vulnerable neighborhoods**.
- The shift from pin oak toward planting bur oak, despite them belonging in the same mature height classification, illustrates how **species selection may influence future shade availibility.**
- Opportunities remain for more targeted planting efforts based on empty planting sites, however, **actual planting feasibility requires additional assessments.**

## Future Works
- Assess whether planting efforts led to improved shade by diving deeper into tree survival and changes in canopy coverage. 
- Examine shade availability around NYC bus stops, prioritizing locations with high traffic  without shelters in heat-vulnerable neighborhoods.
- Build on the research by [Chiang et al. (2026)](https://arxiv.org/abs/2612.02312) to track how NYC’s proposed tree planting model translates into real-world changes in planting activity across heat-vulnerable neighborhoods.

## Conclusion

Based on the findings of this study,  street tree planting is increasingly reaching neighborhoods most vulnerable to extreme heat, with most of the gains being in areas with less existing canopy. 

These patterns align with the goals of NYC’s [2026 Urban Forest Plan](https://report.urbanforestplan.nyc/NYC-Urban-Forest-Plan-2026.pdf#page=10) to expand citywide tree canopy coverage from 23.4% to 30% by 2040 and prioritize historically underserved and heat-vulnerable communities.

## AI Usage Disclosure 
I used OpenAI's Codex to support the following:
- **Brainstorming** - helped identify additional data sources in accordance with the direction I wanted to take the project in, such as the NYC parks approved street trees PDF to determine mature tree height classifications.
- **Coding and Debugging** - data extraction (e.g., text extraction from pdfs and websites) as well as troubleshooting errors and writing code such as for implementing proportionally scaled circles to preresent the crown diameters of pin and bur oak trees.
- **Visualization Design** - making interactive features, formatting and coloring consistencies, and label positioning.
- **Repo Cleanup** - requested codex to remove any data/extra notebooks irrelevant to the project that I had previously created. 
- **Presentation Slides** - title page image generation by codex. Codex helped with visual design, structuring, layout of the slides. Written content and findings are my own. 

All in all - I reviewed and modified AI-generated outputs wherever utilized and made the final decisions regarding any implementation and visual design. 

## Reproducibility

```text
all too warm/
├── notebooks/
│   ├── data_analysis.ipynb       # Run this notebook to reproduce the project
│   ├── oak_source_check.ipynb    # Extracts oak measurements from saved sources
│   └── data_cleaning.ipynb       # Checks and cleans the data
├── data/
│   ├── raw/                      # Original data extracts
│   ├── reference/                # Tree guide and oak source excerpts
│   └── final_processed/          # Six CSV files and one GeoJSON map
├── figures/                      # 11 high-resolution PNGs
├── requirements.txt              # Python packages and versions
└── README.md                     # Project overview and sources
```

### How to reproduce this project

1. Download the repository and maintain the existing folder structure.
2. Use Python 3.11 and install the required packages from the project directory.

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Open `notebooks/data_analysis.ipynb` and select **Run All**. This automatically executes `oak_source_check.ipynb` followed by `data_cleaning.ipynb` before performing the analysis.
4. All 11 visualizations appear directly in the notebook and are automatically saved as high-resolution PNGs in `figures/`. Processed datasets are saved in `data/final_processed/`.

**Note:** Keep `download_data = False` to reproduce the original results using the saved data extracts. Retrieving live data may produce different results as source datasets are updated.

## Data Sources

The table below lists all data sources and references utilized for this analysis:

| Dataset or reference | Variable | Source |
|---|---|---|
| [Forestry Tree Points](data/raw/tree_points_2022_2026.csv.gz) | `trees` | [NYC Open Data](https://data.cityofnewyork.us/d/hn5i-inap) |
| [Forestry Planting Spaces](data/raw/planting_spaces_current_empty.csv.gz) | `sites` | [NYC Open Data](https://data.cityofnewyork.us/d/82zj-84is) · Empty listings |
| [Planting site types](data/raw/planting_site_types.csv.gz) | `types` | [NYC Open Data](https://data.cityofnewyork.us/d/82zj-84is) · Same dataset, all statuses |
| [Heat Vulnerability Index](data/raw/hvi.csv) | `hvi` | [NYC Open Data](https://data.cityofnewyork.us/d/4mhf-duep) |
| [Neighborhood labels](data/raw/nyc_health_area_names.csv) | `labels` | [NYC Health modified ZCTAs](https://raw.githubusercontent.com/nychealth/coronavirus-data/master/totals/data-by-modzcta.csv) · Names only |
| [Total population, 2020–24](data/raw/acs_population_2024_nyc.csv) | `pop` | [Census ACS B01003](https://data.census.gov/table/ACSDT5Y2024.B01003) · [Data file](https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/acsdt5y2024-b01003.dat) |
| [Median household income, 2020–24](data/raw/acs_income_2024_nyc.csv) | `income` | [Census ACS B19013](https://data.census.gov/table/ACSDT5Y2024.B19013) · [Data file](https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/acsdt5y2024-b19013.dat) |
| [2020 ZCTA boundaries](data/raw/zcta_2020_nyc.zip) | `boundaries` | [Census cartographic boundaries](https://www2.census.gov/geo/tiger/GENZ2020/shp/cb_2020_us_zcta520_500k.zip) · 184 study areas |
| [2020 ZCTA land area](data/raw/zcta_land_area_2020.csv) | `land` | [Census ALAND20](https://www2.census.gov/geo/tiger/GENZ2020/shp/cb_2020_us_zcta520_500k.zip) · Square meters for 74 high-HVI areas |
| [2021 street canopy](data/raw/street_canopy_blocks_2021.csv.gz) | `canopy` | [NYC Parks canopy by block](https://services3.arcgis.com/xJHn8F2NTtwCMFtX/ArcGIS/rest/services/StoryMapCanopy2021/FeatureServer/4) |
| [Block-to-ZCTA crosswalk](data/raw/ny_block_zcta_crosswalk.csv.gz) | `crosswalk` | [Census LODES](https://lehd.ces.census.gov/data/lodes/LODES8/ny/) · [New York file](https://lehd.ces.census.gov/data/lodes/LODES8/ny/ny_xwalk.csv.gz) |
| [Approved street trees](data/reference/nyc_parks_approved_street_trees.pdf) | `guide` | [NYC Parks species and height classes](https://www.nycgovparks.org/pagefiles/52/Street-Trees-List-For-Permits.pdf) |
| Oak dimensions and traits | `oaks`, `traits` | Morton Arboretum · [Pin oak](https://mortonarb.org/plant-and-protect/trees-and-plants/pin-oak/) and [bur oak](https://mortonarb.org/plant-and-protect/trees-and-plants/bur-oak/) · [Saved pin oak](data/reference/pin-oak.html) and [bur oak](data/reference/bur-oak.html) profiles |
| [Estimated crown width at planting](data/reference/nyc_fy2027_canopies_p75.txt) | `oaks` | [NYC FY 2027 Climate Budget, PDF p. 75, printed p. 50](https://www.nyc.gov/assets/omb/downloads/pdf/exec26/exec26-nyccbta.pdf#page=75) · [Oak source notebook](notebooks/oak_source_check.ipynb) |
| ACS estimate codes | Reference | [2024 five-year annotations](https://www.census.gov/data/developers/data-sets/acs-5year.2024.html) · [Census handbook, p. 24](https://www.census.gov/content/dam/Census/library/publications/2021/acs/acs_summary_file_handbook_2021.pdf#page=24) |
| Land area cross-check | Reference | Census Reporter · [St. Albans, 11412](https://censusreporter.org/profiles/86000US11412-11412/) and [Canarsie, 11236](https://censusreporter.org/profiles/86000US11236-11236/) · Rounded values for comparison only |

