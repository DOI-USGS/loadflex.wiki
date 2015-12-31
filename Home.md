Welcome to the loadflex wiki! There's not much here now, but we'll add information as needed.

## Corrections and clarifications to Appling, Leon, & McDowell (2015):

* In the equation on page 10, sigma_p should be squared.

* On page 10, we wrote: "the residual-corrected predictions are either
retransformed with the same method as for
linear regressions if the residuals correction is
done in log space, or left in linear space if the
residuals correction is done in that space." That's not quite right. Predictions from `loadLm` or `loadReg2` (the regression models) are bias corrected and returned to linear space before being passed to `loadComp`. When `loadComp` (the composite correction) is applied with log space selected, predictions are logged, corrected for residuals, and then exponentiated without any further bias correction. This ensures that the final composite method predictions run directly through the original observations in most cases. ("Most cases" includes composite corrections using rectangular, piecewise linear, and spline interpolations. Smooth spline interpolations don't and shouldn't have this property.)