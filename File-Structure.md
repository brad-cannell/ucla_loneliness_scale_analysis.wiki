This page describes the organization of the files in the r33_dashboards repository. This information can be used to navigate and appropriately modify folders and files.

## Folder structure

-   **data** - This folder contains data files (e.g., CSV, Rds, RData).

    -   **cleaned_rds_files** - Contains cleaned DETECT follow-up interviews data for the APS Investigations, General Health, Lead Panel Assessment, Self Report, and Sociodemographic Information datasets.

    -   **unique_id_creation** - Contains the participant unique ID dataset.

-   **r**: This folder contains R scripts. Typically, R scripts are only used for writing custom functions.

## What do all the code files in this repository do?

In general, you won't be able to do much with the files in this repository without the DETECT-RPC data. So, if you haven't already, you will need to [download the data to your computer](https://github.com/brad-cannell/r33_dashboards/wiki/DETECT%E2%80%90RPC-Data). Below are descriptions for the purposes of each of the files in this repository:

-   **data_01_UCLA_loneliness_scale_missingness_summaries_and_imputation.qmd** – This file contains code for creating missingness summaries and performing missingness imputation on relevant variables. 

-   **data_02_UCLA_loneliness_scale_analysis.qmd** – This file contains code for performing statistical analysis on the data. 

-   **data_03_UCLA_loneliness_scale_mock_tables.qmd** -This file contains code for generating results in the style of the mock table templates.

-   **r folder**

    -   **missingness_pattern.R** - The function in this file creates a flextable showing missingness patterns for a data frame.

    -   **missingness_summary.R** - The function in this file creates a flextable showing a missingness summary of the number of missing and non-missing rows for each data frame variable specified.

[Top](#top)

# File naming conventions

* Separate data cleaning and data analysis into separate Rmd files.
  - Data cleaning files should be named: 
    + data_[order number]_[purpose]
    + Example: data_03_prep_for_sna
  - Analysis files that do not directly create a table or figure should be
    named: 
    + analysis_[order number]_[brief summary of content]
    + Example: analysis_01_exploratory
  - Analysis files that DO directly create a table or figure should be named:
    + table_[brief summary of content] or 
    + fig_[brief summary of content]
    + Example: table_network_characteristics

* Images should be png and should be saved to the img folder and given a 
  descriptive name.

* RDS, RData, CSV, Excel, etc. files should be saved to the `data/` folder and
  given a descriptive name.