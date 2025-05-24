# Generating CHI Estimates of Proportions and Means


# Introduction

The `apde.chi.tools` package provides tools for a standardized workflow
for preparing King County Community Health Indicators (CHI) estimates.
This vignette demonstrates how to use the package’s core functions to
***generate estimates of proportion and means*** from start to finish.
If you need to [calculate
rates](https://github.com/PHSKC-APDE/apde.chi.tools/wiki/Calculating_Rates)
that use population denominators, please refer to the [separate
vignette](https://github.com/PHSKC-APDE/apde.chi.tools/wiki/Calculating_Rates)
for that purpose. To view a complete list of documented functions
available from the `apde.chi.tools` package, enter
`help(package = 'apde.chi.tools')` at the R prompt.

We’ll walk through an analysis pipeline using birth data as an example,
but the same workflow applies to other standardized datasets like ACS
PUMS, BRFSS, and HYS.

The CHI standards are documented in [SharePoint \> Community Health
Indicators \>
CHI-Vizes](https://kc1.sharepoint.com/teams/DPH-CommunityHealthIndicators/CHIVizes/Forms/AllItems.aspx)
\> CHI-Standards-TableauReady Output.xlsx. We’ll follow those standards
throughout our analysis.

Finally, please remember that you can always get more information about
a specific function by accessing its help file, e.g., `?chi_calc`,
`?chi_generate_tro_shell`, etc.

# Load Packages

``` r
library(glue)           # For creating dynamic strings
library(future)         # For parallel processing
library(Microsoft365R)  # For SharePoint connections
library(DBI)            # For SQL Server connections
library(openxlsx)       # For Excel output
library(rads)           # For APDE analyses
library(data.table)     # For wicked fast data manipulation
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

> [!NOTE]
>
> ### What is`race3_hispanic` and why do I need it?
>
> Generally, CHI has two versions of composite race/ethnicity data. In
> `race4`, Hispanic is defined as a race and overwrites other OMB race
> categories. For example, if someone is Black and Hispanic, in `race4`,
> the person would be categorized as Hispanic. In contrast, `race3`
> defines Hispanic as an ethnicity. This means a person can be any OMB
> race (e.g., AIAN, Asian, Black, etc.) AND be of Hispanic ethnicity. A
> single analytic ready variable cannot contain both race and ethnicity
> data since it can only have one value. Therefore, every time you want
> to process `race3` estimates, you must download and use both `'race3'`
> and `'race3_hispanic'` columns from the analytic ready data that you
> get with the `rads::get_data_*()` functions. The `apde.chi.tools`
> functions will “know” how to appropriately use `race3` and
> `race3_hispanic`, but you must get both from the analytic ready data.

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

# Getting the Analysis Set

Each CHI data source has an analysis set - a compact summary of all
calculations needed for all of the CHI indicators. It may be saved in
the appropriate [GitHub repo](https://github.com/PHSKC-APDE/chi)
sub-directory, along with your annual CHI code. However, typically, the
`chi_generate_analysis_set()` function should be used to create a new
copy based on the latest year’s results in the production server. For
example, the following line of code creates an analysis set based on the
contents of `[PHExtractStore].[APDE].[birth_results]` in
`KCITSQLPRPHIP40`.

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

The analysis set contains important information about:

- the category variables to use in the analyses (`cat1`, `cat1_varname`)
- the types of analyses to perform (`_kingcounty`, `_wastate`,
  `demgroups`, etc.)
- the indicators that share a common pattern of utilized category
  variables and analysis types (`set` and `set_indicator_keys`)

# Generating Instructions

We use `chi_generate_tro_shell()` to create a standardized set of
calculation instructions based on the analysis set created in the
previous step.

``` r
myinstructions <- chi_generate_tro_shell(
  ph.analysis_set = analysis_sets,  # from by chi_generate_analysis_set 
  end.year = latest_year,           # latest year used in analyses
  year.span = 5,                    # number of years in a single analysis period
  trend.span = 3,                   # number of years in a single trend period
  trend.periods = 10                # max number of trend time periods
)
```

Let’s examine the top six rows of our instructions:

| indicator_key | tab | cat1 | cat1_varname | cat2 | cat2_varname | end | start |
|:---|:---|:---|:---|:---|:---|---:|---:|
| bw_low | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |
| bw_low_sing | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |
| bw_norm | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |
| bw_norm_sing | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |
| bw_vlow | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |
| bw_vlow_sing | \_kingcounty | King County | chi_geo_kc | NA | NA | 2023 | 2019 |

For this vignettes, we’ll subset our instructions to a single indicator.
Specifically, we’ll chose `bw_norm` - the proportion of births with a
birth weight between 2,500 and 3,999 grams.

``` r
myinstructions <- myinstructions[indicator_key == 'bw_norm']
```

# Tidying Instructions

Now, let’s clean up our instructions to prevent illogical
cross-tabulations like Seattle HRAs in East King County. Note that this
is one place where the analyst will need to think carefully and deeply
about illogical cross-tabulations that should be removed. You should
assume that this step will be specific to each analysis.

``` r
# Remove crosstabs of big cities with HRAs or Regions
myinstructions <- myinstructions[!(cat1_varname == 'bigcities' &
                                     cat2_varname %in% c('hra20_name', 'chi_geo_region'))]

# Remove crosstabs of HRAs or Regions with big cities
myinstructions <- myinstructions[!(cat2_varname == 'bigcities' &
                                     cat1_varname %in% c('hra20_name', 'chi_geo_region'))]
```

# Performing Calculations

## Configure Parallel Processing

The [future package](https://future.futureverse.org/) allows you to use
parallel processing to speed up certain operations. Setting it up
correctly will allow you to run some of the `apde.chi.tools` functions,
like `chi_calc()`, substantially faster. The example code below
designates:

1.  the creation of parallel worker processes on all available cores
    except one (leaving that core for your main R session)

2.  a 2 GB limit on how much data can be transferred to each worker
    process

As of May 2025, APDE’s performance laptops offer more available cores
than our virtual machines (VMs). Therefore, `chi_calc()` is generally
faster on a performance laptop compared to a VM.

``` r
# Configures parallel processing using multiple sessions, reserving one core
future::plan(future::multisession, workers = future::availableCores() - 1)

# Sets the maximum memory (in GB) allowed per future process
future.GB = 2 
options(future.globals.maxSize = future.GB * 1024^3)
```

## Using `chi_calc()`

Now we’re ready to perform our calculations using `chi_calc()`.
`chi_calc()` uses the instructions created by `chi_generate_tro_shell()`
to batch produce a table of properly formatted and suppressed CHI
estimates.

> [!NOTE]
>
> ### What’s going on under the hood?
>
> The `chi_calc()` function relies on several custom data sources and
> functions for validation and data processing. Key among these is
> `rads.data::misc_chi_byvars`, which serves as the reference standard
> for validating CHI variable encodings in your `ph.data`. After input
> validation, `rads::calc()` generates statistical estimates for each
> set of instructions. The estimates are then passed to
> `apde.chi.tools::chi_suppress_results()` to handle primary and
> secondary suppression of small numbers. The function also references a
> standard set of column names provided by `chi_get_cols()`, which
> itself references
> [chi_qa.yaml](https://github.com/PHSKC-APDE/apde.chi.tools/blob/main/inst/ref/chi_qa.yaml).
>
> Fundamentally, all of the standards can be traced back to [SharePoint
> \> Community Health Indicators \>
> CHI-Vizes](https://kc1.sharepoint.com/teams/DPH-CommunityHealthIndicators/CHIVizes/Forms/AllItems.aspx)
> \> CHI-Standards-TableauReady Output.xlsx. However, directly
> referencing a SharePoint file from within an R package creates a
> fragile dependency on external, user-specific infrastructure that can
> break portability, reproducibility, and automation.

``` r
myestimates <- chi_calc(ph.data = birthsdt,
                        ph.instructions = myinstructions,
                        ci = 0.90,   # Note CHI does not use 95% CI!
                        rate = FALSE,
                        small_num_suppress = TRUE,
                        suppress_low = 0,
                        suppress_high = 9,
                        source_name = 'birth',
                        source_date = unique(birthsdt$creation_date))
```

Here are a few random rows from `myestimates` that will show the
structure and contents of the `chi_calc()` output:

| data_source | indicator_key | level | tab | year | cat1 | cat1_group | cat1_varname | cat2 | cat2_group | cat2_varname | result | lower_bound | upper_bound | se | rse | caution | suppression | numerator | denominator | chi | source_date | run_date |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|---:|---:|---:|---:|---:|:---|:---|---:|---:|---:|:---|:---|
| birth | bw_norm | NA | \_kingcounty | 2019-2023 | King County | King County | chi_geo_kc | NA | NA | NA | 0.844 | 0.842 | 0.846 | 0.0011 | 0.126 | NA | NA | 97881 | 115969 | 1 | 2025-05-06 | 2025-05-23 |
| birth | bw_norm | NA | demgroups | 2019-2023 | King County | King County | chi_geo_kc | NA | NA | NA | 0.844 | 0.842 | 0.846 | 0.0011 | 0.126 | NA | NA | 97881 | 115969 | 1 | 2025-05-06 | 2025-05-23 |
| birth | bw_norm | NA | crosstabs | 2019-2023 | Big cities | Auburn city | bigcities | Birthing person’s age | 10-17 | mage5 | 0.854 | 0.762 | 0.946 | 0.0559 | 6.547 | NA | NA | 35 | 41 | 1 | 2025-05-06 | 2025-05-23 |
| birth | bw_norm | NA | trends | 2021-2023 | King County | King County | chi_geo_kc | NA | NA | NA | 0.842 | 0.840 | 0.845 | 0.0014 | 0.165 | NA | NA | 57723 | 68518 | 1 | 2025-05-06 | 2025-05-23 |

## Restoring Sequential Processing

When you’ve completed the steps that use parallel processing, it’s a
good idea to set `future::plan(sequential)` to return R to its normal,
single-threaded mode and prevent surprises in subsequent code.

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

Due to the way that APDE decided to display `race3` (Hispanic as
ethnicity) and `race4` (Hispanic as race), the calculation and
preparation of these variables can be complex. We need to manipulate the
results to align them with CHI standards.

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

This step uses `chi_generate_metadata()` to combine existing metadata
with our current estimates calculated above.

``` r
# Connect to the production server where we stored last year's metadata
db_chi_prod <- odbc::dbConnect(
  odbc::odbc(),
  Driver = "SQL Server",
  Server = "KCITSQLPRPHIP40", 
  Database = "PHExtractStore")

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
| bw_norm | birth | proportion | positive | 2023 | 0.844 | 22313 | 18823 | HRA | proportion of live births | 2014 2015 2016 2017 2018 2019 2020 2021 2022 2023 | 1 | 2025-05-23 |

# Quality Assurance

After calculation, we need to perform quality assurance checks to ensure
our estimates and metadata conform to CHI standards. `chi_qa_tro()`
checks whether the CHI estimates and metadata are properly formatted,
complete, and compliant with required standards, ensuring that column
names, values, and data types meet specified criteria. The function
returns 1 for pass and 0 for failures to meet CHI standards. The
function also provides warnings when estimates have unexpected patterns
that do not not necessarily violate CHI standards.

> [!NOTE]
>
> ### What’s going on under the hood?
>
> `chi_qa_tro` uses reference data from:
>
> - Internal YAML configurations accessed via `chi_get_yaml()`
> - Standard column names from `chi_get_cols()`
> - Category validation using `rads.data::misc_chi_byvars`
> - Field type / data class validation using
>   `rads::tsql_validate_field_types()`
>
> It performs numerous checks including proper rounding based on result
> type, absence of missing critical data, and data integrity rules such
> as ensuring confidence intervals are properly bounded (lower_bound ≤
> result ≤ upper_bound) and that proportions fall within \[0,1\].

``` r
# Perform QA checks
qa_result <- chi_qa_tro(CHIestimates = myestimates,
                        CHImetadata = mymetadata,
                        acs = F,
                        verbose = F)
```

    Warning in rads::tsql_validate_field_types(ph.data = CHIestimates, field_types
    = unlist(chi_get_yaml()$vars)): ⚠️ Validation may be flawed for the following
    variables because they are 100% missing: caution

    🙂 Success! Your desired TSQL data types are suitable for your dataset.
    🙂 Success! Your desired TSQL data types are suitable for your dataset.

``` r
print(qa_result)
```

    [1] 1

# Comparing with Previous Estimates

An important validation step is comparing our new estimates with
previous ones to identify ‘notable differences’. The notable differences
criteria were specified by Joie McCracken and are the same for each data
source. They are used both for human QA and for sharing high-level
summaries to accompany new releases of CHI estimates. If there is an
issue, the table will have `notable == 1`, otherwise it will have
`is.na(notable)`.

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

Let’s examine three rows from `mycomparison`:

| indicator_key | absolute.diff | relative.diff | result_type | tab | cat1 | cat1_group | cat1_varname | cat2 | cat2_group | cat2_varname | year.OLD | year.NEW | result.OLD | result.NEW | lower_bound.OLD | lower_bound.NEW | upper_bound.OLD | upper_bound.NEW | numerator.OLD | numerator.NEW | denominator.OLD | denominator.NEW | se.OLD | se.NEW | qa_type | notable |
|:---|---:|---:|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|---:|
| bw_norm | 2.8 | 3.3 | proportion | demgroups | Birthing person’s detailed race/ethnicity | Native Hawaiian | chi_race_aic_hawaiian | NA | NA | NA | 2018-2022 | 2019-2023 | 0.842 | 0.814 | 0.804 | 0.780 | 0.879 | 0.848 | 308 | 293 | 366 | 360 | 0.0191 | 0.0205 | absolute | NA |
| bw_norm | 2.7 | 3.1 | proportion | demgroups | Birthing person’s detailed race/ethnicity | Guamanian or Chamorro | chi_race_aic_guam_or_chamorro | NA | NA | NA | 2018-2022 | 2019-2023 | 0.860 | 0.833 | 0.811 | 0.792 | 0.909 | 0.875 | 166 | 185 | 193 | 222 | 0.0250 | 0.0251 | absolute | NA |
| bw_norm | 2.4 | 2.8 | proportion | demgroups | Birthing person’s age | 10-17 | mage5 | NA | NA | NA | 2018-2022 | 2019-2023 | 0.849 | 0.825 | 0.815 | 0.795 | 0.884 | 0.855 | 355 | 349 | 418 | 423 | 0.0175 | 0.0185 | absolute | NA |

# Export Analyses to SharePoint

Now that we’ve finished our analyses, let’s save our results to
SharePoint.

## Exporting Estimates & Metadata

``` r
# Connect to SharePoint
team <- get_team("Community Health Indicators")
drv <- team$get_drive("CHI-Vizes")

# Create an empty Excel workbook
wb <- openxlsx::createWorkbook()

# Add estimates worksheet and write data
openxlsx::addWorksheet(wb, "Estimates")
openxlsx::writeDataTable(wb, "Estimates",
                         x = myestimates,
                         tableStyle = "TableStyleMedium9")

# Add mettadata worksheet and write data
openxlsx::addWorksheet(wb, "Metadata")
openxlsx::writeDataTable(wb, "Metadata",
                         x = mymetadata,
                         tableStyle = "TableStyleMedium9") 

# Save workbook to tempfile
tempy <- tempfile(fileext = ".xlsx")
openxlsx::saveWorkbook(wb, 
                       file = tempy, 
                       overwrite = TRUE)

# Upload to SharePoint
drv$upload_file(src = tempy,
                dest = paste0(sharepoint_output_dir,
                             "Tableau_Ready_",
                             latest_year-4, "_", latest_year, ".xlsx"))
rm(tempy)
```

## Exporting `mycomparison`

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
                     tableStyle = "TableStyleMedium9")

# Upload the Excel file to SharePoint
drv$upload_file(src = tempy,
                dest = paste0(sharepoint_output_dir,
                             "qa_result_old_vs_new_",
                             latest_year-4, "_", latest_year, ".xlsx"))

rm(tempy)
```

# Saving Estimates & Metadata to SQL Server

Finally, we need to save our results and metadata to the development SQL
Server using `chi_update_sql()`. Later, once it passes human QA, it will
be transferred to the production SQL Server.

``` r
chi_update_sql(CHIestimates = myestimates,
               CHImetadata = mymetadata,
               table_name = 'junk', # use actual data source name, e.g., 'birth', 'brfss', etc.
               server = 'development', 
               replace_table = TRUE)
```

# Delete Temporary Tables

In the process of creating this vignette, we created some temporary
tables on SharePoint and SQL Server. Let’s delete these tables to keep
our servers clean. Obviously, in your real analyses, you’d skip this
step.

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
your analyses and maintain CHI standards across datasets.

New functions you used:

- `chi_generate_analysis_set()` to create an analysis set from last
  year’s production estimates
- `chi_generate_tro_shell()` to generate calculation instructions based
  on the output of `chi_generate_analysis_set()`
- `chi_calc()` to perform prevalence / mean calculations using the
  output of `chi_generate_tro_shell()`
- `chi_generate_metadata()` to create an updated metadata table based on
  the output of `chi_calc()` and last year’s production metadata
- `chi_qa_tro()` to perform quality assurance checks on the output of
  `chi_calc()` and `chi_generate_metadata()`
- `chi_compare_estimates()` to identify notable differences between the
  output of `chi_calc()` and previous estimates
- `chi_update_sql()` to save estimates and metadata to SQL Server

If you encounter issues or believe you’ve found a bug, please submit a
GitHub issue at [Issues ·
PHSKC-APDE/apde.chi.tools](https://github.com/PHSKC-APDE/apde.chi.tools/issues).

Remember that this workflow is specifically for calculations of
proportion and means. For rate calculations that use population
denominators, please refer to the dedicated [dedicated rate calculation
vignette](https://github.com/PHSKC-APDE/apde.chi.tools/wiki/Calculating_Rates).

– *Updated May 23, 2025 (apde.chi.tools v2025.0.3)*
