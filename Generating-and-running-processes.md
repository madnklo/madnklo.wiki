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