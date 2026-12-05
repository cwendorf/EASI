# [`EASI`](https://github.com/cwendorf/EASI)

## Preparation Guide

This page outlines the general purpose and data structure of the `EASI`
package.

- [Goals](#goals)
- [Raw Data](#raw-data)
- [Summary Statistics](#summary-statistics)

------------------------------------------------------------------------

### Goals

`EASI` was designed to offer a simple, intuitive, and consistent way to
implement estimation statistics in R. The following goals set the scope
of the project:

- Functions are generally limited to means (and functions of means) and
  correlations
- Analyses can be conducted using either raw data or summary statistics
  (means, standard deviations, and correlations)
- Calculations run on the same underlying functions regardless of type
  of input
- Output utilizes consistent layouts and labeling across different types
  of analyses

### Raw Data

When analyzing raw data, `EASI` assumes a tidy data structure. Simply
put: 1) each variable is its own column, 2) each observation is its own
row, and 3) each value is its own cell. This is essential for how `EASI`
will interpret the commands for analyses. Raw data can be entered in
standard vectors and data frames, though `EASI` provides a few functions
for creating these structures.

In the case of a single-factor design (i.e., where there are multiple
groups defined by an existing single variable and there is an outcome
variable to be analyzed), the data are structured into a simple
two-column frame and, for analyses, a formula can be used to indicate
the desire to analyze by groups.

``` r
OneWayData <- construct(Outcome, Factor)
(Outcome ~ Factor) |> estimateMeans()
```

In the case of a repeated measures design, the data are arranged in the
number of columns matching the number of measurements and, for analyses,
the entire frame is passed to the function call.

``` r
RepeatedData <- construct(Outcome1, Outcome2, Outcome3)
RepeatedData |> estimateMeans()
```

### Summary Statistics

When analyzing summary statistics instead of raw data, `EASI` uses
special frames containing rows for each variable or group, columns for
sample size, means, and standard deviations, and a special class to
identify whether its a between-subjects or a within-subjects design. A
similar process is used for tables of correlations.

``` r
(OneWayMoments) <- construct(Level1, Level2, Level3, class = "bsm")
(RepeatedMoments) <- construct(Outcome1, Outcome2, Outcome3, class = "wsm")
(RepeatedCorrs) <- construct(Outcome1, Outcome2, Outcome3, class = "cor")
```
