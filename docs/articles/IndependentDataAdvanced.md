# [`EASI`](https://github.com/cwendorf/EASI)

## Independent Data Advanced

This page analyzes a two-group between-subjects (independent groups)
design using raw data input, adding data, color, and plausibility curves
to plots of comparisons.

- [Preliminary Tasks](#preliminary-tasks)
- [Analyses of the Means](#analyses-of-the-means)
- [Analyses of the Comparison](#analyses-of-the-comparison)

------------------------------------------------------------------------

### Preliminary Tasks

This code inputs the variable names and creates a viewable data frame.

``` r
Factor <- c(rep(1, 10), rep(2, 10))
Factor <- factor(Factor, levels = c(1, 2), labels = c("Level1", "Level2"))
Outcome <- c(6, 8, 6, 8, 10, 8, 10, 9, 8, 7, 7, 13, 11, 10, 13, 8, 11, 14, 12, 11)
IndependentData <- construct(Factor, Outcome)
```

### Analyses of the Means

As shown elsewhere, the standard EASI plot includes just the confidence
intervals for means plus their values.

``` r
(Outcome ~ Factor) |> plotMeans()
```

![](figures/Independent-Data-MeansC-1.png)<!-- -->

To enhance the plot to match other implementations of estimation
statistics, it can be layered with data plots, have plausibility curves
added, have colors modified, and have the values suppressed.

``` r
(Outcome ~ Factor) |> plotData(main = "Data, Confidence Intervals, and Plausibility Curves", method = "swarm", offset = -.15, col = c("darkred", "darkblue", "darkgoldenrod"))
(Outcome ~ Factor) |> addMeans(values = FALSE, line = 9, col = c("darkred", "darkblue", "darkgoldenrod"))
(Outcome ~ Factor) |> addPlausible(col = c("darkred", "darkblue", "darkgoldenrod"))
```

![](figures/Independent-Data-MeansD-1.png)<!-- -->

### Analyses of the Comparison

Get a simple plot of the confidence intervals and values for the
comparison.

``` r
(Outcome ~ Factor) |> plotComparison()
```

![](figures/Independent-Data-ComparisonC-1.png)<!-- -->

Get an enhanced plot that includes the data along with a plausibility
curve just for the comparison.

``` r
(Outcome ~ Factor) |> plotComparison(main = "Data, Confidence Intervals, and a Plausibility Curve", values = FALSE, ylim = c(0, 20))
(Outcome ~ Factor) |> addPlausible(col = c("white", "white", "darkgoldenrod"))
(Outcome ~ Factor) |> addData(method="jitter", offset= c(-.15, .15), col = c("darkred", "darkblue"))
```

![](figures/Independent-Data-ComparisonD-1.png)<!-- -->
