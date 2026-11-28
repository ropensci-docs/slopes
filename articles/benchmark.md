# Benchmarking slopes calculation

``` r

library(slopes)
library(bench)
```

## Performance

A benchmark can reveal how many route gradients can be calculated per
second using different interpolation methods:

``` r

e = dem_lisbon()
r = lisbon_road_network
res = bench::mark(check = FALSE,
  bilinear = slope_raster(r, e),
  simple   = slope_raster(r, e, method = "simple")
)
```

``` r

res
#> # A tibble: 2 × 6
#>   expression      min   median `itr/sec` mem_alloc `gc/sec`
#>   <bch:expr> <bch:tm> <bch:tm>     <dbl> <bch:byt>    <dbl>
#> 1 bilinear     27.2ms   27.8ms      35.7   18.04MB     31.3
#> 2 simple       23.2ms   23.5ms      42.1    1.88MB     34.4
```

That is approximately

``` r

round(res$`itr/sec` * nrow(r))
#> [1]  9680 11409
```

routes per second using `bilinear` and `simple` interpolation methods,
respectively.

To go faster, you can chose the `simple` method to gain some speed at
the expense of accuracy:

``` r

res2 = bench::mark(check = FALSE,
  bilinear = slope_raster(r, e, method = "bilinear"),
  simple   = slope_raster(r, e, method = "simple")
)
```

``` r

res2
#> # A tibble: 2 × 6
#>   expression      min   median `itr/sec` mem_alloc `gc/sec`
#>   <bch:expr> <bch:tm> <bch:tm>     <dbl> <bch:byt>    <dbl>
#> 1 bilinear     27.7ms   28.5ms      34.9    1.73MB     34.9
#> 2 simple       23.7ms   24.2ms      41.2    1.81MB     37.1
```

``` r

round(res2$`itr/sec` * nrow(r))
#> [1]  9467 11170
```
