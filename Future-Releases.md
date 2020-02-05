Changelog v0.2.1
----------------
### Bug fixes
- Fixed a bug in the causality test module that was causing the p-values to be wrongly computed. 
- Fixed unneeded DataFrame conversion in CustomFeature transform.
- Fixed a bug in the causality test module that was causing the `max_shift` to actually not being tested.

### Features
- The `target_col` parameter in the causality test module is not required anymore. If not specified, the correlation is going to be computed between all pair of columns. If specified, the correlation is going to be computed only with respect to the specified column.
- Is now possible to compute the p-values in the causality test through permutations. 

### Moving/Deletion
- The OldgGAR model is not available anymore. Please, refer to the new [GAR](https://docs-time.giotto.ai/generated/gtime.forecasting.GAR.html#gtime.forecasting.GAR) or to the [GARFF](https://docs-time.giotto.ai/generated/gtime.forecasting.GARFF.html#gtime.forecasting.GARFF).