# [`EASI`](https://github.com/cwendorf/EASI)

## Paired Summary Advanced

This page analyzes a within-subjects design for two time points (paired
samples) using summary statistics input. adding color and plausibility
curves to plots of comparisons.

- [Preliminary Tasks](#preliminary-tasks)
- [Analyses of the Means](#analyses-of-the-means)
- [Analyses of the Comparison](#analyses-of-the-comparison)

------------------------------------------------------------------------

### Preliminary Tasks

This code inputs the variable summaries and creates a summary table.

``` r
Outcome1 <- c(N = 10, M = 8.000, SD = 1.414)
Outcome2 <- c(N = 10, M = 11.000, SD = 2.211)
PairedMoments <- construct(Outcome1, Outcome2, class = "wsm")
```

This code creates a correlation matrix.

``` r
Outcome1 <- c(1.000, .533)
Outcome2 <- c(.533, 1.000)
PairedCorrs <- construct(Outcome1, Outcome2, class = "cor")
```

### Analyses of the Means

As shown elsewhere, the standard EASI plot includes just the confidence
intervals for means plus their values.

``` r
(PairedMoments) |> plotMeans()
```

![](figures/Paired-Summary-MeansC-1.png)<!-- -->

To enhance the plot to match other implementations of estimation
statistics, it can have plausibility curves added, have colors modified,
and have the values suppressed.

``` r
(PairedMoments) |> plotMeans(main = "Confidence Intervals and Plausibility Curves", values = FALSE, line = 9, col = "darkblue")
(PairedMoments) |> addPlausible(PairedCorrs, col = "darkblue")
```

![](figures/Paired-Summary-MeansD-1.png)<!-- -->

### Analyses of the Comparison

Get a simple plot of the confidence intervals and values for the
comparison.

``` r
(PairedMoments) |> plotComparison(PairedCorrs)
```

![](figures/Paired-Summary-ComparisonC-1.png)<!-- -->

Get an enhanced plot that includes a plausibility curve just for the
comparison.

``` r
(PairedMoments) |> plotComparison(PairedCorrs, main = "Confidence Intervals and a Plausibility Curve", ylim = c(0, 20), values = FALSE)
(PairedMoments) |> addPlausible(PairedCorrs, type = c("none", "none", "right"), col = c("white", "white", "darkgoldenrod"))
```

![](figures/Paired-Summary-ComparisonD-1.png)<!-- -->
