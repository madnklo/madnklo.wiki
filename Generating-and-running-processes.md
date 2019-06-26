# Typical process card

```
set subtraction_currents_scheme colorful
set subtraction_mappings_scheme FinalRescalingNLO
set group_subprocesses False
import model loop_sm
generate e+ e- > j j --NLO
output MyProcess
launch MyProcess
launch --itg=B
```

# RR `e+ e- > u u~ d d~` with distributed softs

The following two sequences of commands can be used to test the local counterterms with distributed softs for the process `e+ e- > u u~ d d~` with up to two unresolved partons.

## Generation

The process and its subtraction can be generated using

```
import model loop_sm
set subtraction_currents_scheme cataniseymour
set subtraction_mappings_scheme FinalGroupingDisjoint
generate e+ e- > j j / Z --NNLO=QCD --ignore_contributions=V,RV,VV --RR=e+ e- > u u~ d d~
output ee2jj --ignore_integrated_counterterms=all
```

## Testing

The following script tests all elementary and tilde limits, and produces `.pdf` plots of the local integrands.

```
import model loop_sm
launch ee2jj
test_IR_limits --limits=C(3,4,5) --seed=737 --min_scaling_variable=1.e-16 --n_steps=120 --walker=LorentzNLO --ignore_flavors --show_plots=False --save_plots=True --process=e+ e- > u d u~ d~ --counterterms=(C(3,5),)|(C(3,4,5),)|(C(3,5,6),)
test_IR_limits --limits=S(3,5) --seed=737 --min_scaling_variable=1.e-20 --n_steps=120 --walker=LorentzNLO --ignore_flavors --show_plots=False --save_plots=True --process=e+ e- > u d u~ d~ --counterterms=(C(3,5),)|(C(3,4,5),)|(C(3,5,6),)
test_IR_limits --limits=C(3,5) --seed=737 --min_scaling_variable=1.e-10 --n_steps=120 --walker=LorentzNLO --ignore_flavors --show_plots=False --save_plots=True --process=e+ e- > u d u~ d~ --counterterms=(C(3,5),)|(C(3,4,5),)|(C(3,5,6),)
test_IR_limits --limits=tilde1 --seed=737 --min_scaling_variable=1.e-10 --n_steps=120 --walker=LorentzNLO --ignore_flavors --show_plots=False --save_plots=True --process=e+ e- > u d u~ d~ --counterterms=(C(3,5),)|(C(3,4,5),)|(C(3,5,6),)
test_IR_limits --limits=tilde2 --seed=737 --min_scaling_variable=1.e-10 --n_steps=120 --walker=LorentzNLO --ignore_flavors --show_plots=False --save_plots=True --process=e+ e- > u d u~ d~ --counterterms=(C(3,5),)|(C(3,4,5),)|(C(3,5,6),)
```

Besides changing the seed, one might consider including all counterterms instead of only the ones that are needed for these limits. This may be done using `--counterterms=(C(.,.),)|(C(.,.,.),)`.