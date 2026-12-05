# [`EASI`](https://github.com/cwendorf/EASI)

## Independent Summary Advanced

This page analyzes a two-group between-subjects (independent groups)
design using summary statistics input, adding color and plausibility
curves to plots of comparisons.

- [Preliminary Tasks](#preliminary-tasks)
- [Analyses of the Means](#analyses-of-the-means)
- [Analyses of the Comparison](#analyses-of-the-comparison)

------------------------------------------------------------------------

### Preliminary Tasks

This code inputs the group summaries and creates a single summary table.

``` r
Level1 <- c(N = 10, M = 8.000, SD = 1.414)
Level2 <- c(N = 10, M = 11.000, SD = 2.211)
IndependentMoments <- construct(Level1, Level2, class = "bsm")
```

### Analyses of the Means

As shown elsewhere, the standard EASI plot includes just the confidence
intervals for means plus their values.

``` r
(IndependentMoments) |> plotMeans()
```

![](figures/Independent-Summary-MeansC-1.png)<!-- -->

To enhance the plot to match other implementations of estimation
statistics, it can be have plausibility curves added, have colors
modified, and have the values suppressed.

``` r
(IndependentMoments) |> plotMeans(main = "Confidence Intervals and Plausibility Curves", values = FALSE, line = 9, col = c("darkred", "darkblue", "darkgoldenrod"))
(IndependentMoments) |> addPlausible(col = c("darkred", "darkblue", "darkgoldenrod"))
```

![](figures/Independent-Summary-MeansD-1.png)<!-- -->

### Analyses of the Comparison

Get a simple plot of the confidence intervals and values for the
comparison.

``` r
(IndependentMoments) |> focus(Level1, Level2) |> plotComparison()
```

![](figures/Independent-Summary-ComparisonC-1.png)<!-- -->

Get an enhanced plot that includes a plausibility curve just for the
comparison.

``` r
(IndependentMoments) |> focus(Level1, Level2) |> plotComparison(main = "Confidence Intervals and a Plausibility Curve", values = FALSE, ylim = c(0, 20))
(IndependentMoments) |> focus(Level1, Level2) |> addPlausible(col = c("white", "white", "darkgoldenrod"))
```

![](figures/Independent-Summary-ComparisonD-1.png)<!-- -->
