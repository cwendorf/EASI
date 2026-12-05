# [`EASI`](https://github.com/cwendorf/EASI)

## Paired Data Advanced

This page analyzes a within-subjects design for two time points (paired
samples) using raw data input, adding data, color, and plausibility
curves to plots of comparisons.

- [Preliminary Tasks](#preliminary-tasks)
- [Analyses of the Means](#analyses-of-the-means)
- [Analyses of the Comparison](#analyses-of-the-comparison)

------------------------------------------------------------------------

### Preliminary Tasks

This code inputs the variable names and creates a viewable data frame.

``` r
Outcome1 <- c(6, 8, 6, 8, 10, 8, 10, 9, 8, 7)
Outcome2 <- c(7, 13, 11, 10, 13, 8, 11, 14, 12, 11)
PairedData <- construct(Outcome1, Outcome2)
```

### Analyses of the Means

As shown elsewhere, the standard EASI plot includes just the confidence
intervals for means plus their values.

``` r
(PairedData) |> plotMeans()
```

![](figures/Paired-Data-MeansC-1.png)<!-- -->

To enhance the plot to match other implementations of estimation
statistics, it can be layered with data plots, have plausibility curves
added, have colors modified, and have the values suppressed.

``` r
(PairedData) |> plotData(main = "Data, Confidence Intervals, and Plausibility Curves", method = "swarm", offset = -.15, col = "darkblue")
(PairedData) |> addMeans(values = FALSE, line = 9, col = "darkblue")
(PairedData) |> addPlausible(col = "darkblue")
```

![](figures/Paired-Data-MeansD-1.png)<!-- -->

### Analyses of the Comparison

Get a simple plot of the confidence intervals and values for the
comparison.

``` r
(PairedData) |> plotComparison()
```

![](figures/Paired-Data-ComparisonC-1.png)<!-- -->

Get an enhanced plot that includes the data along with a plausibility
curve just for the comparison. Here the data points for the same
individual are connected.

``` r
(PairedData) |> plotComparison(main = "Data, Confidence Intervals, and a Plausibility Curve", ylim = c(0, 20), values = FALSE)
(PairedData) |> addPlausible(type = c("none", "none", "right"), col = c("white", "white", "darkgoldenrod"))
(PairedData) |> addData(connect=TRUE, offset=c(.15, -.15), col = "darkblue")
```

![](figures/Paired-Data-ComparisonD-1.png)<!-- -->
