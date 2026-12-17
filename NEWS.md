# RStanTVA 0.5.0

## Changes that affect results

* The simplex parameters `pK` (`K_mode = "free"`), `w` (`w_mode = "locations"`) and `r` (`w_mode = "regions"`) no longer have a default prior. The previous lognormal priors on the ratios to the last component favoured the last component (e.g., the highest `K`). The old behaviour can be restored by passing the prior explicitly, e.g. `prior(lognormal(0, 1), class = "global", dpar = "pK")`.
* The default prior for random-effects correlations is now `lkj_corr_cholesky(1.0)` instead of `lkj_corr(1.0)`.
* `read_tva_data()` gains the argument `ignore_reported_distractors`, which defaults to `TRUE`: reported distractors are no longer counted as reported items in `R`.
* `tva_report()` now computes the error rate from the new columns `true_positives`, `false_positives`, `true_negatives` and `false_negatives`.
* The bundled StanTVA library was updated with a revised likelihood computation.

## New features

* New functions for predictions and simulations from maximum-likelihood fits: `tva_processing_rates()`, `tva_score_prob()`, `tva_response_prob()`, `tva_item_prob()`, `tva_predict_score()`, `tva_predict_score_by_list()`, `tva_simulate_response()`, `tva_simulate_score()`, `tva_integrate()`, `tva_plot_score_densities()` and `tva_plot_predicted_score()`.
* New helper `flatten_matrix_col()`.
* `predict()` gains the argument `model`.
* `write_stantva_fit()` also accepts the list returned by `optimizing()`.
* The bundled StanTVA library adds half-normal, half-Cauchy, half-Student-t and median-parameterised exponential distributions.
* New vignette "RStanTVA User Guide".
* Added a `CITATION` file.

## Other changes

* The `parallel` argument of `stantva_code()` and `stantva_model()` was removed. Models are now always generated for within-chain parallelization, using Stan's `reduce_sum()` instead of `map_rect()`.
* ggplot2 and reformulas are now imported, and dplyr (>= 1.1.1) is required.
