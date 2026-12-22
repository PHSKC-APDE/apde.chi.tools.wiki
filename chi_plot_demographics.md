# chi_plot_demographics()


# Introduction

`chi_plot_demographics()` takes a CHI `*_results` table on SQL and
writes one bar chart per `indicator_key` specified by the user. It pulls
the estimates, keeps the most recent year, orders the bars, colors them
according to the Tableau Style Guide, labels each bar with its value,
draws the confidence intervals, and saves the result as a PNG or JPG.

This function exists so that you do not have to rebuild the same
`ggplot2` call for every indicator. You point it at a table, tell it
which indicator_keys and demographic groups you want, and collect your
custom images.

The function has a detailed help file accessible by typing
`?chi_plot_demographics`. This vignette shows a few examples of how you
can use this function.

***A few quick notes before we begin …***

- Every graph is written to disk. Nothing is returned to your console
  except an invisible character vector of the file paths written.
- The function needs a connection to `PHExtractStore`, so you must be on
  the King County network or VPN.
- You will get one image per `indicator_key`. If you do not name any
  indicators, you get *all* of them, which can be hundreds of files.
- Images here are deliberately saved with small dimensions
  (`width = 9, dpi = 150`, and in most examples `height = 6`). For a
  real CHNA report, you probably want to use the defaults.

# Set up the environment

``` r
rm(list=ls())
library(apde.chi.tools)
library(knitr)
```

# The simplest useful call

Give the function a table, an indicator, and a few cat1_varname values.
Tell it where to put the file.

``` r
myplot <- chi_plot_demographics(
  table_name = 'brfss',
  indicator_key = 'chi_no_pcp',
  cat1_varname = c('race4', 'chi_geo_region', 'chi_geo_kc'),
  output_dir = img_dir,
  width = 9, 
  height = 6, 
  dpi = 150)
```

<img src="chi_plot_demographics_images/brfss_chi_no_pcp.png"
style="width:100.0%" />

Notice a few things the function did without being asked:

- The correct **title** was pulled automatically from
  `[PHExtractStore].[APDE].[indicators_titles]`, based on the
  `indicator_key`.
- **King County is the top bar**, even though we did not list it first.

When relevant, the function will also automatically do the following:

- **Labels sit inside the bars in white**, except where a bar is too
  short to hold its label, in which case the label moves to the right of
  the confidence interval and turns black.
- **Suppressed estimates** get a `^` where the bar would have started,
  and statistically unreliable ones get a `!` appended to the value.
  This is explained in the caption.

# Plotting every indicator in a table

Leaving `indicator_key = NULL` (its default) plots every indicator
available in the table.

``` r
# DON'T RUN (unless you have a few minutes)
# This writes one image per indicator in BRFSS
chi_plot_demographics(
  table_name = 'brfss',
  cat1_varname = c('chi_geo_kc', 'race4', 'chi_geo_region'),
  output_dir = file.path('c:/temp/blah'))
```

We haven’t actually run it here because the resulting graphics would
overwhelm this vignette. If you did run it, you’d find one file per
indicator, named `<table_name>_<indicator_key>.<image_type>`. Re-running
the function overwrites files with the same name.

If you want to keep earlier versions, set `date_stamp = TRUE`. This adds
today’s date to the end of each file name (e.g.,
`brfss_chi_no_pcp_2026-11-03.png`), so a run on a different day writes
new files instead of overwriting the old ones:

``` r
chi_plot_demographics(
  table_name = 'brfss',
  cat1_varname = c('chi_geo_kc', 'race4', 'chi_geo_region'),
  date_stamp = TRUE,
  output_dir = file.path('c:/temp/blah'))
```

# Choosing the groups, and their order

`cat1_varname` has two roles. It tells the function which demographics
to use **and** it sets the order the blocks appear in (top to bottom).
King County is the exception, and is always pinned to the top if it is
requested.

Here is an asthma hospitalization rate broken out by age and race. Note
that we did not set `height`. By default the function calculates it
automatically from the number of bars in the graph, so the bars look
right whether there are a few or many:

``` r
myplot <- chi_plot_demographics(
  table_name = 'chars',
  indicator_key = 'hos1803000_v1',  # asthma hospitalization
  cat1_varname = c('chi_geo_kc', 'age6', 'race4'),
  output_dir = img_dir,
  width = 9, 
  dpi = 150)
```

<img src="chi_plot_demographics_images/chars_hos1803000_v1.png"
style="width:100.0%" />

Take note of two things:

First, **the age groups are in numeric order**, not alphabetical. The
function detects groups whose values are all numeric bands (e.g., ages
or incomes) and sorts them by their lower bound.

Second, **these are rates, not proportions**, and the labels reflect
that. The function reads `result_type` from the indicator’s metadata.
Proportions are then shown as percents (e.g., `17.5%`), dollars are
shown as whole dollars with a comma separator (e.g., `$123,456`), and
everything else (e.g., rates and counts) is shown as a plain number with
one decimal place and a comma separator.

To rearrange the blocks, rearrange `cat1_varname`. Putting `race4`
before `age6` swaps those two sections of the graph:

``` r
myplot <- chi_plot_demographics(
  table_name = 'chars',
  indicator_key = 'hos1803000_v1',
  cat1_varname = c('chi_geo_kc', 'race4', 'age6'),
  output_dir = file.path(img_dir, 'reordered'),
  width = 9, dpi = 150)
```

<img
src="chi_plot_demographics_images/reordered/chars_hos1803000_v1.png"
style="width:100.0%" />

Within each block, categories are sorted alphabetically. The exceptions
is the sorting of numeric bands, which are sorted numerically as
described above.

Setting `cat1_varname = NULL` plots every demographic available in the
table. The function warns when you do this, because it is rarely what we
want for CHI or CHNA graphics. Because the user did not provide an
order, the blocks are sorted alphabetically by `cat1`.

# Tables use different `cat1_varname` conventions

Not every source table names its demographics the same way. For example,
HYS uses `kingco`, `chi_race_eth9`, and `ccreg` whereas BRFSS uses
`chi_geo_kc`, `race4`, and `chi_geo_region`:

``` r
myplot <- chi_plot_demographics(
  table_name = 'hys',
  indicator_key = 'dental_care_bin',
  cat1_varname = c('kingco', 'chi_race_eth9', 'ccreg'),
  output_dir = img_dir,
  width = 9, height = 6, dpi = 150)
```

<img src="chi_plot_demographics_images/hys_dental_care_bin.png"
style="width:100.0%" />

King County still floats to the top here, because the function
recognizes both `chi_geo_kc` and the older HYS variant `kingco` as
naming the county.

If you request a `cat1_varname` the table does not have, the function
stops and lists what it was asked for versus what is available. The one
exception is that a request for `race4` will be replaced with `race3`
for any indicator that has `race3` but not `race4`. This is never
silent: the function issues a warning that lists the affected
indicators, so you can confirm that `race3` is acceptable.

`race3` and `race4` are two different ways of categorizing race, and
some indicators have both. When `cat1_varname = NULL` and an indicator
has both, only `race4` is plotted. If you name both in `cat1_varname`,
the function stops with an error, because the two share group names
(e.g., `Black`) and would draw duplicate bars and the world will
explode.

# Dollars

Indicators whose `result_type` is dollars, such as median household
income, are labeled in whole dollars. Income bands (e.g., `<$50,000`,
`$50,000-$99,999`, `$100,000+`) are also sorted numerically rather than
alphabetically.

``` r
myplot <- chi_plot_demographics(
  table_name = 'acs',
  indicator_key = 'medinc',
  cat1_varname = c('chi_geo_kc', 'agemedinc', 'race4'),
  output_dir = img_dir,
  width = 9, height = 6, dpi = 150)
```

<img src="chi_plot_demographics_images/acs_medinc.png"
style="width:100.0%" />

# Tailoring the graphic for a report

By default each graph contains its own title and the caption explaining
the `^` and `!` symbols. In the event that you don’t want to display
these, you can use the following three arguments:

- `show_title = FALSE` reclaims the space where the title would have
  been.
- `show_caption = FALSE` reclaims the space where the caption would have
  been.
- `trim_margin = TRUE`, which is on by default, reduces the white border
  around the whole plot.

``` r
myplot <- chi_plot_demographics(
  table_name = 'wscr',
  indicator_key = 'kc_wscr_lung_bronchus',
  cat1_varname = c('chi_geo_kc', 'chi_geo_region', 'age5_v1'),
  output_dir = img_dir,
  show_title = FALSE,     # hide the figure title
  show_caption = FALSE,   # hide the figure caption/footnotes
  trim_margin = TRUE,     # the default; crops out the surrounding whitespace
  width = 9, height = 6, dpi = 150)
```

<img src="chi_plot_demographics_images/wscr_kc_wscr_lung_bronchus.png"
style="width:100.0%" />

You can also provide your own custom `title` and `subtitle`. A custom
`title` replaces the one from
`[PHExtractStore].[APDE].[indicators_titles]`, which is handy for
unofficial indicators or when you want different wording. A `subtitle`
is drawn beneath the title. The same text is used for every indicator in
the call, so these should be used with a single `indicator_key`. Setting
`show_title = FALSE` hides both the title and the subtitle.

``` r
myplot <- chi_plot_demographics(
  table_name = 'brfss',
  indicator_key = 'chi_no_pcp',
  cat1_varname = c('chi_geo_kc', 'race4', 'chi_geo_region'),
  title = 'Adults without a primary care provider',
  subtitle = 'Most recent year available',
  output_dir = file.path(img_dir, 'custom_title'),
  width = 9, height = 6, dpi = 150)
```

<img
src="chi_plot_demographics_images/custom_title/brfss_chi_no_pcp.png"
style="width:100.0%" />

In addition, `width`, `height`, and `dpi` control the canvas itself. The
function will not accept a `width` below 3 inches. It will also stop,
with an explanation, if any value label would not fit inside or next to
its bar, which can happen on a narrow image with very long y axis
labels; if so, use a larger `width`. By default (`height = NULL`) the
height of each image is calculated automatically from its number of
bars, so bars stay a similar thickness whether an indicator has a few
bars or many. If you supply a `height`, that fixed height is used for
every image.

## Custom bar labels

Sometimes the standard label is not quite what is wanted, e.g., `<1%`
instead of a rounded `0.4%`, or a count shown next to its percent. Use
`custom_labels` to replace any of the bar labels. Give it a table with
one row per bar to change, identified by `indicator_key` and
`cat1_group`, and the `label` to draw there. Every bar you do not list
keeps its standard label, so you can change just one:

``` r
myplot <- chi_plot_demographics(
  table_name = 'brfss',
  indicator_key = 'chi_no_pcp',
  cat1_varname = c('chi_geo_kc', 'race4', 'chi_geo_region'),
  custom_labels = data.table::data.table(
    indicator_key = 'chi_no_pcp',
    cat1_group = c('King County', 'Seattle'),
    label = c('>>16.5%<<', '>>hi mom!<<')),  # made-up values, purely to show the feature
  output_dir = file.path(img_dir, 'custom_labels'),
  width = 9, height = 6, dpi = 150)
```

<img
src="chi_plot_demographics_images/custom_labels/brfss_chi_no_pcp.png"
style="width:100.0%" />

A few rules to keep in mind:

- **Labels are drawn exactly as given.** Nothing is added, not even the
  `!` caution symbol, so type it yourself if you want it.
- **Long labels are handled like any other label.** Custom labels go
  through the same checks as standard ones, so a label too long for its
  bar moves outside it (or the function stops if it cannot fit at the
  chosen `width`).
- **Suppressed bars keep their `^`.** A custom label for a bar with no
  result is ignored, with a warning.
- **`cat1_group` must be spelled exactly as in the results table.** A
  row that matches no bar is ignored, with a loud warning listing it.

# Official CHI indicators only (by default)

By default the function restricts itself to official CHI indicators,
i.e., those flagged `chi = 1` in the `*_results` table. Passing
`chi = FALSE` will process every indicator in the table:

``` r
# DON'T RUN (unless you have a few minutes)
# includes indicators that are not official CHI measures
chi_plot_demographics(
  table_name = 'brfss',
  indicator_key = 'chi_no_pcp',
  chi = FALSE,
  output_dir = file.path('c:/temp/blah'))
```

Be aware of the tradeoff. Unofficial indicators generally have no row in
`[PHExtractStore].[APDE].[indicators_titles]`, so there is no true CHI
title to draw on and the graph falls back to using the bare
`indicator_key` as its title. If that is not acceptable for your output,
pass your own `title` (or set `show_title = FALSE` and add your own
heading).

# When things go off the rails (common errors)

**“cat1 value(s) … do not match the standard Tableau Style Guide
categories.”** The function assigns colors according to `cat1` value,
using `apde.etl::chi_standard_varnames` as a reference table to
crosswalk `cat1_varname` to `cat1`. If the function does not recognize
the `cat1` value it means there was a typo in the `*_results` table
(unlikely) or the `chi_standard_varnames` (even less likely) or that a
new category needs to be added to the color reference file,
`inst/ref/tableau_colors.csv`. If this is the case, submit a GitHub
issue (or make a branch, add a row for the new value to that file, test
your fix, and submit a pull request).

**“indicator_key … has more than one estimate for the same
cat1_group.”** Each `cat1_group` can only be drawn once and therefore
should only appear once in the data. The function already deals with two
cases of duplication for you. When `cat1 = 'King County'` for both the
`_kingcounty` and `demgroups` tabs, only one is kept. Also, when there
is a one-year and a five-year estimate that end in the same year, the
five-year estimate ‘wins’. So, if you still have duplicates, there is
likely a problem with the SQL `*_results` table.

**“row(s) in `custom_labels` did not match any bar, so they were NOT
used.”** A row of `custom_labels` did not line up with any bar that was
drawn. This is usually a typo in `indicator_key` or `cat1_group` (they
must match the results table exactly, including capitalization), or a
bar that was never drawn because `indicator_key` or `cat1_varname`
filtered it out.

**A group you expected is missing.** The most recent year is chosen once
per indicator and applied to every row, so all bars on a graph come from
the same year. If one demographic has not been refreshed and is still
from a previous year, its rows are dropped rather than plotted alongside
newer estimates.

# Conclusion

`chi_plot_demographics()` is meant to save you from carpal tunnel
syndrome that may result from endless clicking on Tableau and cropping
of resulting images. If you think you need something the arguments do
not cover, please read the help file first. If you still think a feature
is missing, please leave a GitHub issue.

# Sample code

## Use in CHNA

Click
[here](https://github.com/PHSKC-APDE/chi/blob/main/chi_plots/2026_chna_demographics.R)
to see how we used this function to create the 2026 CHNA graphics

## Batch Produce Graphics

The code below should batch produce graphics for each of our main data
sources.

``` r
# DON'T RUN (unless you have a few minutes)
chi_plot_demographics(table_name = 'acs',
                       cat1_varname = c('chi_geo_kc', 'race4', 'chi_geo_region'))

chi_plot_demographics(table_name = 'birth',
                       cat1_varname = c('chi_geo_kc', 'race4', 'chi_geo_region'))

chi_plot_demographics(table_name = 'brfss',
                       cat1_varname = c('chi_geo_kc', 'race4', 'chi_geo_region'))

chi_plot_demographics(table_name = 'bskhs', 
                      chi = FALSE, # important for BSK because doesn't use chi col
                      cat1_varname = c('kingco', 'c_r_omb', 'c_region'))

chi_plot_demographics(table_name = 'chars',
                       cat1_varname = c('chi_geo_kc', 'age6', 'race4'))

chi_plot_demographics(table_name = 'death',
                       cat1_varname = c('chi_geo_kc', 'race4', 'chi_geo_region'))

chi_plot_demographics(table_name = 'hys',
                       cat1_varname = c('kingco', 'chi_race_aic_aian', 
                                       'chi_race_aic_asian', 'chi_race_aic_asian',
                                       'chi_race_aic_black', 'chi_race_aic_his',
                                       'chi_race_aic_mena', 'chi_race_aic_nhpi',
                                       'chi_race_aic_wht', 'chi_race_aic_oth',
                                       'ccreg'))

chi_plot_demographics(table_name = 'ospi',
                       cat1_varname = c('chi_geo_kc', 'district', 'race4'))

chi_plot_demographics(table_name = 'rhino',
                       cat1_varname = c('chi_geo_kc', 'race4', 'chi_geo_region'))

chi_plot_demographics(table_name = 'wscr',
                       cat1_varname = c('chi_geo_kc', 'chi_geo_region', 'age5_v1'))
```

– *Updated December 22, 2026 (apde.chi.tools v2027.0.0)*
