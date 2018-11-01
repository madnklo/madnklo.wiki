# Integrator options

Integrator options are now setup before launching. This is done with the `set_integrator_options` command in the `ME7_interface`.

## Setting options for `VEGAS3`

### Example command

```
set_integrator_options VEGAS3 --n_iterations_survey=25 --n_points_survey=10000 --n_iterations_refine=5 --n_points_refine=50000 --nb_core=48
```

# Saving and loading VEGAS grids
TODO

# launch options
## Specifying what to integrate
At the moment each integrand type has to be dealt with separately. A specific integrand is accessed through the `--integrands=B/R/V/BF1/BF2/BS/...` option