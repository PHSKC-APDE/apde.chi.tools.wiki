# Generating CHI Prevalence Estimates


# Introduction

The `apde.chi.tools` package provides tools for a standardized workflow
for preparing King County Community Health Indicators (CHI) estimates.
This vignette demonstrates how to use the package’s core functions to
generate prevalence/proportion estimates from start to finish.

This workflow is specifically designed for calculating **prevalences and
proportions**. If you need to calculate rates that use population
denominators, please refer to the separate vignette for that purpose.

We’ll walk through a complete analysis pipeline using birth data as an
example, but the same workflow applies to other standardized datasets
like ACS PUMS, BRFSS, and HYS.

The CHI standards are documented in [SharePoint \> Community Health
Indicators \>
CHI-Vizes](https://kc1.sharepoint.com/teams/DPH-CommunityHealthIndicators/CHIVizes/Forms/AllItems.aspx)
\> CHI-Standards-TableauReady Output.xlsx. We’ll follow these standards
throughout our analysis.

Finally, remember that you can always get more information about a
specific function by accessing its help file, e.g., `?chi_calc`,
`?chi_generate_tro_shell`, etc.

# Load Packages

``` r
library(glue)           # For creating dynamic strings
library(future)         # For parallel processing
library(Microsoft365R)  # For SharePoint connections
library(DBI)            # For SQL Server connections
library(openxlsx)       # For Excel output
library(rads)           # For APDE analyses
library(data.table)     # For fast data manipulation
library(apde.chi.tools) # The package we're demonstrating
```

# Analysis Configuration

First, let’s set up our configuration parameters. This step defines key
variables and paths used throughout the analysis. Doing this once at the
top of your code will help you maintain and adapt it for subsequent
years.

``` r
# Specify the most recent year available in the raw data
latest_year <- 2023

# Specify a directory for saving the output in the CHI SharePoint site
sharepoint_output_dir <- paste0('JUNK_testing/', latest_year, '-update/')
```

# Getting the Raw Data

Next, let’s retrieve the birth data we’ll be analyzing. The
`rads::get_data_birth()` function pulls data from SQL, filtered to our
specifications.

``` r
# Get birth data for the past 10 years
birthsdt <- get_data_birth(
  cols = c("bigcities", "chi_geo_kc", "chi_geo_region", "chi_race_aic_asianother",
           "chi_race_aic_chinese", "chi_race_aic_filipino",
           "chi_race_aic_guam_or_chamorro", "chi_race_aic_hawaiian",
           "chi_race_aic_his_cuban", "chi_race_aic_his_mexican",
           "chi_race_aic_his_puerto_rican", "chi_race_aic_indian",
           "chi_race_aic_japanese", "chi_race_aic_korean", "chi_race_aic_samoan",
           "chi_race_aic_vietnamese", "edu_grp", "hra20_name", "mage5",
           "pov200grp", "race3", "race3_hispanic", "race4",
           "breastfed", 'bw_norm', 'chi_year', 'creation_date'),
  year = (latest_year-9):latest_year, # latest_year was defined above
  kingco = F)
```

# Open a Database Connection

Now, we need to connect to our SQL production database to access CHI
estimates for the previous year.

``` r
db_chi_prod <- odbc::dbConnect(
  odbc::odbc(),
  Driver = "SQL Server",
  Server = "KCITSQLPRPHIP40", # the production server
  Database = "PHExtractStore")
```

# Getting the Analysis Set

Each CHI data source has an analysis set - a compact summary of all
calculations needed for the indicators. It is often saved in the
appropriate [GitHub repo](https://github.com/PHSKC-APDE/chi)
sub-directory, along with your annual CHI code. However, if the analysis
set is missing, the `chi_generate_analysis_set()` function can create it
based on the latest year’s results in the production server.

``` r
# Generate the analysis set for birth data
analysis_sets <- chi_generate_analysis_set('birth')
```

Curious what an analysis set looks like? Let’s take a peek at the first
two rows:

| cat1 | cat1_varname | \_kingcounty | \_wastate | demgroups | crosstabs | trends | set | set_indicator_keys |
|:---|:---|:---|:---|:---|:---|:---|---:|:---|
| Big cities | bigcities | NA | NA | x | x | x | 1 | breastfed, bw_low, bw_low_sing, bw_norm, bw_norm_sing, bw_vlow, bw_vlow_sing, csec_lowrisk, infmort, kotelchuck, pnc_lateno, preterm, smoking_dur |
| Birthing person’s age | mage5 | NA | NA | x | x | NA | 1 | breastfed, bw_low, bw_low_sing, bw_norm, bw_norm_sing, bw_vlow, bw_vlow_sing, csec_lowrisk, infmort, kotelchuck, pnc_lateno, preterm, smoking_dur |

The analysis set contains important information about which:

- indicators should be analyzed together (the `set` and
  `set_indicator_keys` columns)
- category variables to use in analyses (`cat1`, `cat1_varname`)
- analysis types to perform (`_kingcounty`, `_wastate`, `demgroups`,
  etc.)

# Generating Instructions

To analyze our data consistently, we need to generate a structured set
of calculation instructions. The `chi_generate_tro_shell()` function
creates these instructions based on our analysis set.

``` r
myinstructions <- chi_generate_tro_shell(
  ph.analysis_set = analysis_sets,
  start.year = latest_year-4, # earliest year to be used for estimates
  end.year = latest_year,     # latest year to be used for aggregate estimates
  year.span = 5,              # number of years included in a single period
  trend.span = 3,             # number of years included in a trend single period
  trend.periods = 10          # number of periods to be included in a trend
)
```

Let’s examine the structure of these instructions:

| indicator_key | tab | cat1 | cat1_varname | cat2 | cat2_varname | end | start |
|:---|:---|:---|:---|:---|:---|---:|---:|
| bw_low | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |
| bw_low_sing | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |
| bw_norm | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |
| bw_norm_sing | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |
| bw_vlow | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |
| bw_vlow_sing | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |

For this example, we’ll focus on a single indicator to keep things
manageable. Specifically, we’ve chosen the proportion of births with a
normal birth weight, i.e., \[2,500g, 3,999g\].

``` r
myinstructions <- myinstructions[indicator_key %in% c('bw_norm')]
```

Now, let’s clean up our instructions to prevent illogical geographic
cross-tabulations. Note that this is one place where the analyst will
need to think carefully and deeply. You should assume that this step
will be specific to each analysis.

``` r
# Prevent crosstabs of big cities with HRAs or Regions
myinstructions <- myinstructions[!(cat1_varname == 'bigcities' &
                                     cat2_varname %in% c('hra20_name', 'chi_geo_region'))]

# Prevent crosstabs of HRAs or Regions with big cities
myinstructions <- myinstructions[!(cat2_varname == 'bigcities' &
                                     cat1_varname %in% c('hra20_name', 'chi_geo_region'))]
```

# Performing Calculations

Now we’re ready to perform our calculations using `chi_calc()`. This
function applies our instructions to the raw data that we pulled from
SQL, generating prevalence estimates with appropriate suppression and
standard CHI columns.

## Configure Parallel Processing

The `chi_calc()` function utilizes parallel processing to speed up
calculations. The following code optimizes parallel processing based on
your machine’s resources. As of February 2025, APDE’s performance
laptops offer more available cores than our virtual machines (VMs).
Therefore, `chi_calc()` is generally faster on a performance laptop
compared to a VM.

``` r
# Configures parallel processing using multiple sessions, reserving one core
future::plan(future::multisession, workers = future::availableCores() - 1)

# Sets the maximum memory (in GB) allowed per future process
future.GB = 2 
options(future.globals.maxSize = future.GB * 1024^3)
```

## Use `chi_calc()`

``` r
myestimates <- chi_calc(ph.data = birthsdt,
                        ph.instructions = myinstructions,
                        ci = 0.90, 
                        rate = FALSE,
                        small_num_suppress = TRUE,
                        suppress_low = 0,
                        suppress_high = 9,
                        source_name = 'birth',
                        source_date = unique(birthsdt$creation_date))
```

Here are two rows from `myestimates` that will show the structure and
contents of the table:

| data_source | indicator_key | level | tab | year | cat1 | cat1_group | cat1_varname | cat2 | cat2_group | cat2_varname | result | lower_bound | upper_bound | se | rse | caution | suppression | numerator | denominator | chi | source_date | run_date |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|---:|---:|---:|---:|---:|:---|:---|---:|---:|---:|:---|:---|
| birth | bw_norm | NA | crosstabs | 2019-2023 | Birthing person’s race | AIAN | race3 | Cities/neighborhoods | Redmond - South | hra20_name | NA | NA | NA | NA | NA | NA | ^ | NA | NA | 1 | 2024-10-24 | 2025-02-28 |
| birth | bw_norm | NA | crosstabs | 2019-2023 | Birthing person’s race/ethnicity | Asian | race4 | Cities/neighborhoods | Seattle - South Beacon Hill, Georgetown, and South Park | hra20_name | 0.897 | 0.876 | 0.919 | 0.0134 | 1.488 | NA | NA | 464 | 517 | 1 | 2024-10-24 | 2025-02-28 |

## Restoring Sequential Processing

After completing the parallel processing job, it’s important to restore
the system returns to its normal state.

``` r
future::plan(future::sequential)
```

# Tidying `chi_calc()` output

## Drop the `level` column

The `chi_calc()` function returns a column called `level`, which
contains the specific factor level for categorical variables. For
example, if `indicator_key == 'fetal_pres'`, the function would return
separate rows for each possible presentation: a row with
`level == 'Breech'`, another with `level == 'Cephalic'`, and another
with `level == 'Other'`. In these cases, we would use the `level` column
to filter for our factor level of interest.

In our current example, since `bw_norm` is not a categorical variable,
the `level` column contains only `NA` values and can be safely dropped.

``` r
myestimates[, level := NULL]
```

## Race/Ethnicity

Due to the way that APDE decided to display race3 (Hispanic as
ethnicity) and race4 (Hispanic as race), the calculation and preparation
of these variables can be complex. We need to manipulate the results to
align them with CHI standards.

For future reference, all CHI standards can be found in
`rads.data::misc_chi_byvars` and [SharePoint \> Community Health
Indicators \>
CHI-Vizes](https://kc1.sharepoint.com/teams/DPH-CommunityHealthIndicators/CHIVizes/Forms/AllItems.aspx)
\> CHI-Standards-TableauReady Output.xlsx.

``` r
# For race4 categories (both cat1 and cat2)
myestimates[tab %in% c('demgroups', 'crosstabs') & cat1_varname == 'race4', 
            cat1 := "Birthing person's race"]
myestimates[tab %in% c('demgroups', 'crosstabs') & cat2_varname == 'race4', 
            cat2 := "Birthing person's race"]

# For race3 categories - default to race, override for Hispanic ethnicity
myestimates[tab %in% c('demgroups', 'crosstabs') & cat1_varname == 'race3', 
            cat1 := "Birthing person's race"]
myestimates[tab %in% c('demgroups', 'crosstabs') & cat1_varname == 'race3' & cat1_group == 'Hispanic', 
            cat1 := "Birthing person's ethnicity"]

myestimates[tab %in% c('demgroups', 'crosstabs') & cat2_varname == 'race3', 
            cat2 := "Birthing person's race"]
myestimates[tab %in% c('demgroups', 'crosstabs') & cat2_varname == 'race3' & cat2_group == 'Hispanic', 
            cat2 := "Birthing person's ethnicity"]

# Update trend data labels (both race3 and race4 at once)
myestimates[tab == 'trends' & cat1_varname %in% c('race3', 'race4'), 
            cat1 := "Birthing person's race/ethnicity"]
myestimates[tab == 'trends' & cat2_varname %in% c('race3', 'race4'), 
            cat2 := "Birthing person's race/ethnicity"]
```

# Updating Metadata

Next, we need to generate metadata for our calculated estimates. This
step combines existing metadata with our current estimates calculated
above.

``` r
# Retrieve existing metadata from the database
metadata_old <- setDT(odbc::dbGetQuery(
  conn = db_chi_prod,
  statement = glue::glue_sql("SELECT * FROM [PHExtractStore].[APDE].[birth_metadata]
      WHERE indicator_key IN ({unique(myestimates$indicator_key)*})", .con = db_chi_prod)))

# Generate updated metadata
mymetadata <- chi_generate_metadata(meta.old = metadata_old,
                                    est.current = myestimates)
```

This is what the metadata table looks like:

| indicator_key | data_source | result_type | valence | latest_year | latest_year_result | latest_year_kc_pop | latest_year_count | map_type | unit | valid_years | chi | run_date |
|:---|:---|:---|:---|---:|---:|---:|---:|:---|:---|:---|---:|:---|
| bw_norm | birth | proportion | positive | 2023 | 0.843 | 22378 | 18873 | HRA | proportion of live births | 2014 2015 2016 2017 2018 2019 2020 2021 2022 2023 | 1 | 2025-02-28 |

# Quality Assurance

After calculation, we need to perform quality assurance checks to ensure
our estimates and metadata conform to CHI standards. `chi_qa_tro` checks
whether the CHI estimates and metadata are properly formatted, complete,
and compliant with required standards, ensuring that column names,
values, and data types meet specified criteria, such as proper rounding,
absence of missing critical data, and consistency with reference tables.
It also checks for issues like infinite values and ensures that specific
data rules (e.g., proportions, bounds) are followed.

``` r
# Perform QA checks
qa_result <- chi_qa_tro(CHIestimates = myestimates,
                        CHImetadata = mymetadata,
                        acs = F,
                        verbose = F)
```

The function returns 1 for pass, 0 for to warn of deviations from CHI
standards

``` r
if(qa_result == 1) {
  message("QA checks passed successfully!")
} else {
  message("QA checks identified at least one deviation from CHI standars. Run again with verbose = TRUE.")
}
```

    QA checks passed successfully!

# Comparing with Previous Estimates

An important validation step is comparing our new estimates with
previous ones to identify ‘notable differences’. The notable differences
criteria were specified by Joie McCracken and are the same for each data
source. They are used both for human QA and for sharing high level
summaries to accompany new releases of CHI estimates.

``` r
# Get previous _kingcounty and demgroups estimates from the database
estimates_old <- setDT(DBI::dbGetQuery(
  conn = db_chi_prod,
  statement = glue::glue_sql("SELECT * FROM [PHExtractStore].[APDE].[birth_results]
        WHERE tab IN ('_kingcounty', 'demgroups') AND chi = 1 AND
        indicator_key IN ({unique(myestimates$indicator_key)*})", .con = db_chi_prod)))

# Compare old and new estimates
mycomparison <- chi_compare_estimates(OLD = estimates_old,
                                      NEW = myestimates,
                                      OLD.year = paste0(latest_year-5, '-', latest_year-1),
                                      NEW.year = paste0(latest_year-4, '-', latest_year),
                                      META = mymetadata)
```

Let’s examine the contents of `mycomparison`:

| indicator_key | absolute.diff | relative.diff | result_type | tab | cat1 | cat1_group | cat1_varname | cat2 | cat2_group | cat2_varname | year.OLD | year.NEW | result.OLD | result.NEW | lower_bound.OLD | lower_bound.NEW | upper_bound.OLD | upper_bound.NEW | numerator.OLD | numerator.NEW | denominator.OLD | denominator.NEW | se.OLD | se.NEW | qa_type | notable |
|:---|---:|---:|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|---:|
| bw_norm | 2.9 | 3.4 | proportion | demgroups | Birthing person’s detailed race/ethnicity | Guamanian or Chamorro | chi_race_aic_guam_or_chamorro | NA | NA | NA | 2018-2022 | 2019-2023 | 0.860 | 0.831 | 0.811 | 0.789 | 0.909 | 0.873 | 166 | 182 | 193 | 219 | 0.0250 | 0.0254 | absolute | NA |
| bw_norm | 2.8 | 3.3 | proportion | demgroups | Birthing person’s detailed race/ethnicity | Native Hawaiian | chi_race_aic_hawaiian | NA | NA | NA | 2018-2022 | 2019-2023 | 0.842 | 0.814 | 0.804 | 0.781 | 0.879 | 0.848 | 308 | 294 | 366 | 361 | 0.0191 | 0.0205 | absolute | NA |
| bw_norm | 2.3 | 2.7 | proportion | demgroups | Birthing person’s age | 10-17 | mage5 | NA | NA | NA | 2018-2022 | 2019-2023 | 0.849 | 0.826 | 0.815 | 0.796 | 0.884 | 0.856 | 355 | 351 | 418 | 425 | 0.0175 | 0.0184 | absolute | NA |

# Saving `mycomparison` to SharePoint

`mycomparison`, which contains absolute and relative differences and
flags the notable differences, should be saved to SharePoint.

``` r
# Connect to SharePoint
team <- get_team("Community Health Indicators")
drv <- team$get_drive("CHI-Vizes")

# Create a temporary file to store mycomparison as an Excel file
tempy <- tempfile(fileext = ".xlsx")

# Write mycomparison to the temporary Excel file
openxlsx::write.xlsx(x = mycomparison,
                     file = tempy,
                     asTable = TRUE,    # Ensure data is written as a table
                     overwrite = TRUE,  # Allow overwriting the file if it exists
                     tableStyle = "TableStyleMedium9")  # Apply a predefined style

# Upload the Excel file to SharePoint
drv$upload_file(src = tempy,
                dest = paste0(sharepoint_output_dir,
                             "qa_result_old_vs_new_",
                             latest_year-4, "_", latest_year, ".xlsx"))

rm(tempy)
```

# Saving Estimates & Metadata SQL Server

We need to save our results and metadata to the development SQL Server.
Later, once it passes human QA, it will be transferred to the production
SQL Server.

``` r
chi_update_sql(CHIestimates = myestimates,
               CHImetadata = mymetadata,
               table_name = 'junk', # replace with data source name, e.g., 'birth', 'brfss', etc.
               server = 'development', 
               replace_table = FALSE)
```

# Exporting Estimates & Metadata to Excel

Finally, save a copy of our estimates and metadata to an Excel file in
SharePoint:

``` r
# Connect to SharePoint
team <- get_team("Community Health Indicators")
drv <- team$get_drive("CHI-Vizes")

# Create Excel workbook with estimates and metadata
tempy <- tempfile(fileext = ".xlsx")
wb <- openxlsx::createWorkbook()

# Add worksheets and write data
openxlsx::addWorksheet(wb, "Estimates")
openxlsx::writeDataTable(wb, "Estimates",
                         x = myestimates,
                         tableStyle = "TableStyleMedium9")

openxlsx::addWorksheet(wb, "Metadata")
openxlsx::writeDataTable(wb, "Metadata",
                         x = mymetadata,
                         tableStyle = "TableStyleMedium9")

# Save workbook to tempfile
openxlsx::saveWorkbook(wb, file = tempy, overwrite = TRUE)

# Upload to SharePoint
drv$upload_file(src = tempy,
                dest = paste0(sharepoint_output_dir,
                             "Tableau_Ready_",
                             latest_year-4, "_", latest_year, ".xlsx"))
rm(tempy)
```

# Delete Temporary Tables

In the process of creating this vignette, we created some temporary
tables on SharePoint and SQL Server. Let’s delete these tables.

``` r
# Drop SharePoint directory
SharePoint_Parent <- strsplit(sharepoint_output_dir, "/")[[1]][1]
fff = drv$get_item(SharePoint_Parent)$delete(confirm = FALSE)

# Drop the SQL Server tables
db_chi_dev <- odbc::dbConnect(
  odbc::odbc(),
  Driver = "SQL Server",
  Server = "KCITSQLUATHIP40", # dev server
  Database = "PHExtractStore")

DBI::dbExecute(conn = db_chi_dev, "DROP TABLE [PHExtractStore].[APDE_WIP].[junk_results]")
DBI::dbExecute(conn = db_chi_dev, "DROP TABLE [PHExtractStore].[APDE_WIP].[junk_metadata]")
```

# Conclusion

Congratulations on completing the CHI analysis workflow! This workflow
provides a standardized process for generating prevalence estimates,
ensuring consistency and traceability. Follow these steps to streamline
your analysis and maintain CHI standards across datasets.

New functions you used:

- `chi_generate_analysis_set()` to create the analysis set
- `chi_generate_tro_shell()` to generate calculation instructions
- `chi_calc()` to perform the actual calculations
- `chi_generate_metadata()` to create an updated metadata table
- `chi_qa_tro()` to perform quality assurance checks
- `chi_compare_estimates()` to identify notable differences compared to
  previous estimates
- `chi_update_sql()` to save estimates and metadata to SQL Server

If you encounter issues or believe you’ve found a bug, please submit a
GitHub issue at [Issues ·
PHSKC-APDE/apde.chi.tools](https://github.com/PHSKC-APDE/apde.chi.tools/issues).

Remember that this workflow is specifically for prevalence/proportion
calculations. For rate calculations that use population denominators,
please refer to the dedicated rate calculation vignette.

– *Updated 2025-02-28*
