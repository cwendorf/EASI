# [`EASI`](https://github.com/cwendorf/EASI)

## Analysis Guide

This page outlines the general format of the EASI functions.

- [Primary Questions](#primary-questions)
- [Function Names](#function-names)
- [Function Calls](#function-calls)

------------------------------------------------------------------------

### Primary Questions

An `EASI` analysis can be understood through three questions:

1.  What information is available? - Raw observations or summary
    statistics.
2.  What statistical object is being analyzed? - Means, differences,
    contrasts, correlations, or another object.
3.  What should be done with that object? - Describe, estimate, plot,
    test, or standardize it.

These decisions lead to a general analysis pattern. Although the details
change with the complexity of the design, the general pattern is
consistent.

### Function Names

`EASI` uses a general convention for function names. Each function
begins with a prefix, or verb, that indicates the procedure to be
conducted. These are the basic options:

- `describe` - describe the data or model with summary statistics
- `estimate` - estimate the statistic and its confidence interval
- `plot` - display the relevant object or statistic in a graph
- `test` - test the estimate for statistical significance
- `standardize` - standardize the estimate and provide its confidence
  interval

The function then appends an appropriate statistical element, or noun,
that identifies the statistic to be analyzed or the item to be provided.
For example:

- `describeCorrelations` - provides the correlations among a set of
  variables
- `estimateMeans` - provides the means and their confidence intervals
- `plotScatter` - provides a scatterplot of the data from two variables
- `plotMeans` - provides a graph of the means and their confidence
  intervals

### Function Calls

In standard R syntax, the function name is followed in parentheses by
the variables to be analyzed and any relevant optional arguments, such
as a different confidence level or null value:

``` r
estimateMeans(Outcome ~ Factor)
estimateMeans(Outcome ~ Factor, conf.level = .99)
```

In R versions 4.1 and greater, the native pipe operator can be used
instead of standard syntax. The variables to be analyzed are placed
first, followed by the pipe operator and then the function call.
Additional arguments remain inside the function parentheses. This format
is used throughout the `EASI` documentation.

``` r
construct(Outcome1, Outcome2, Outcome3) |> plotMeans()
construct(Outcome1, Outcome2, Outcome3) |> plotMeans(values = FALSE, main = "Custom Plot Title", col = "darkblue")
```

When individual variables are not directly accessible (like when the
dataset is predefined) or when using subsets of larger datasets (like
when analyzing specific variables or groups), it is typically necessary
to identify the data first and then select the variables to be analyzed
from within the data set. In base R, this is accomplished using a with
command (or built in data identification arguments). In `EASI`, this is
accomplished by using the focus command (which has many related uses as
well).

``` r
OneWayData |> focus(Outcome ~ Factor) |> estimateMeans(conf.level = .99)
RepeatedData |> focus(Outcome1, Outcome2) |> plotMeans(values = FALSE, main = "Custom Plot Title", col = "darkblue")
```

In most simple cases, the functions will expect a “Data \|\> Analyze”
format, with intermediate steps for “focusing” on specific variables or
groups. In advanced cases (like factorial and mixed designs), it will be
important to elaborate with a “Data \|\> Describe \|\> Analyze” sequence
(with the possibility of “focusing” between each of these).

``` r
(MixedData) |> focus(Outcome1, Outcome2, Outcome3) |> describeMoments(by = Factor) |> estimateMeans(conf.level = .99)
(FactorialData) |> focus(Outcome ~ FactorA) |> describeMoments(by = FactorB) |> focus(A1, A2) |> plotComparison(values = FALSE, main = "Custom Plot Title", col = "darkblue")
```

The appropriate path depends on whether the input is already in the form
expected by the analysis and whether variables or groups need to be
selected before the analysis is performed.
