This describes how to limit initial states to specific quark flavors. This is used mostly for debugging purposes and at term it would probably be good to have a specific model like single-flavor QCD if we want to use it for other things.

We must do three things:
1. redefine protons and jets
2. specify the "beam_types" so as to not backward evolve to other flavors with collinear factorization counterterms
3. forbid other flavors in loops

Example for Drell-Yan with only down quarks

```
define p = d d~ g # step 1.
define j = d d~ g # step 1.

define forbidden_flavors = u u~ s s~ c c~ b b~ t t~ # step 3

generate p p > z /forbidden_flavors QED=1 --NLO --beam_types=proton@(1,-1,21) # --beam_types options is step 2.
!rm -rf pp_z
output pp_z
launch pp_z -i
```