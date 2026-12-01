# [`EASI`](https://github.com/cwendorf/EASI/)

## Introduction

Estimation analyses involve describing data, estimating effects, testing hypotheses, and communicating results. `EASI` organizes these tasks into a consistent workflow that supports raw data and summary statistics. The function families share naming conventions and output layouts across these tasks.

- [Overview](#overview)
- [Scope of the Project](#scope-of-the-project)
- [Data Structure](#data-structure)
- [Function Names](#function-names)
- [Function Calls](#function-calls)
- [Resources](#resources)

------------------------------------------------------------------------

### Overview

`EASI` was designed to offer a simple, intuitive, and consistent way to implement estimation statistics in R. The following goals set the scope of the project:

- Functions are generally limited to means (and functions of means)
- Analyses can be conducted using either raw data or summary statistics (means, standard deviations, and correlations)
- Calculations run on the same underlying functions regardless of type of input
- Output utilizes consistent layouts and labeling across different types of analyses

### Data Structure

EASI can be used to analyze either raw data or summary statistics.

When analyzing raw data, `EASI` assumes a tidy data structure. Simply put: 1) each variable is its own column, 2) each observation is its own row, and 3) each value is its own cell. This is essential for how `EASI` will interpret the commands for analyses. Raw data can be entered in standard vectors and data frames, though `EASI` provides a few functions for creating these structures. In the case of a single-factor design (i.e., where there are multiple groups defined by an existing single variable and there is an outcome variable to be analyzed), the data are structured into a simple two-column frame and, for analyses (see below under Function Calls), a formula can be used to indicate the desire to analyze by groups. In the case of a repeated measures design, the data are arranged in the number of columns matching the number of measurements and, for analyses (again see below), the entire frame is passed to the function call.

```r
(OneWayData) <- construct(Outcome, Factor)
(RepeatedData) <- construct(Outcome1, Outcome2, Outcome3)
```

When analyzing summary statistics instead of raw data, `EASI` uses special frames containing rows for each variable or group, columns for sample size, means, and standard deviations, and a special class to identify whether its a between-subjects or a within-subjects design. A similar process is used for tables of correlations.

```r
(OneWayMoments) <- construct(Level1, Level2, Level3, class = "bsm")
(RepeatedMoments) <- construct(Outcome1, Outcome2, Outcome3, class = "wsm")
(RepeatedCorrs) <- construct(Outcome1, Outcome2, Outcome3, class = "cor")
```

### Function Names

`EASI` offers a general convention for function names. Each function is first comprised of a prefix (the verb that indicates what procedure should be conducted). These are the basic options (though more elaborate functions also exist):

- `describe` - describe the data or model with summary statistics
- `estimate` - estimate the statistic and its confidence interval
- `test` - test the estimates for statistical significance
- `standardize` - standardize the estimate and provide its confidence interval

The functions then append an appropriate statistical element (the noun that indicates the statistics to be analyzed or items to be provided). For example:

- `describeCorrelations` - provides the correlations among of a set of variables
- `estimateMeans` - provides the means and their confidence intervals for a set of data

Additionally, the `plot` versions offer graphs of the descriptive statistics, estimates, or confidence intervals from the above. For example:

- `plotScatter` - provides a scatterplot of the data from two variables
- `plotMeans` - provides a graph of the means and their confidence intervals

### Function Calls

In standard R syntax, the function name is followed in parentheses by the variables to be analyzed and any relevant optional arguments (such as different confidence levels, null values, etc.). In R versions 4.1 and greater, the native pipe operator can be used instead of standard syntax. Here, the variables to be analyzed are included first, followed by the pipe operator, and then the function call (with any relevant additional arguments in parentheses). This format is used throughout EASI.

```r
(Outcome ~ Factor) |> estimateMeans()
(Outcome ~ Factor) |> estimateMeans(conf.level = .99)
construct(Outcome1, Outcome2, Outcome3) |> plotMeans()
construct(Outcome1, Outcome2, Outcome3) |> plotMeans(values = FALSE, main = "Custom Plot Title", col = "darkblue")
```

When individual variables are not directly accessible (like when the dataset is predefined) or when using subsets of larger datasets (like when analyzing specific variables or groups), it is typically necessary to identify the data first and then select the variables to be analyzed from within the data set. In base R, this is accomplished using a `with` command (or built in data identification arguments). In EASI, this is accomplished by using the `focus` command (which has many related uses as well).

```r
(OneWayData) |> focus(Outcome ~ Factor) |> estimateMeans(conf.level = .99)
(RepeatedData) |> focus(Outcome1, Outcome2) |> plotMeans(values = FALSE, main = "Custom Plot Title", col = "darkblue")
```

Note that the above function calls imply that EASI uses a very general analysis workflow. In most simple cases, the functions will expect a “Data |> Analyze” format, with intermediate steps for “focusing” on specific variables or groups. In advanced cases (like factorial and mixed designs), it will be important to elaborate with a “Data |> Describe |> Analyze” sequence (with the possibility of “focusing” between each of these).

```r
(MixedData) |> focus(Outcome1, Outcome2, Outcome3) |> describeMoments(by = Factor) |> estimateMeans(conf.level = .99)
(FactorialData) |> focus(Outcome ~ FactorA) |> describeMoments(by = FactorB) |> focus(A1, A2) |> plotComparison(values = FALSE, main = "Custom Plot Title", col = "darkblue")
```

### Resources

- [Reference](./reference/README.md): Function documentation, usage, arguments, and return values.
- [Articles](./articles/README.md): Tutorials and examples for using EASI.
