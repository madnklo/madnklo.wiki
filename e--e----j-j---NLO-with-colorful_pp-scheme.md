```
import model loop_sm
set subtraction_scheme colorful_pp
set group_subprocesses False
define p = d d~ g
define j = p
define otherflavors= u u~ c c~ s s~ b b~ t t~
generate e+ e- > j j / otherflavors z QED=2 --NNLO --beam_one_type=lepton@(-11,) --beam_two_type=lepton@(11,)
!rm -rf epem_jj_colorful_ungrouped
output epem_jj_colorful_ungrouped
launch epem_jj_colorful_ungrouped -i
```
Then hack the PDFs to your liking, for example:
```
    def get_pdfQ2(self, pdf, pdg, x, scale2):
        """ Call the PDF and return the corresponding density."""

        f = 1 / (1+x)
        return f
```
Then in order to make sure that the PDF are actually used in this `e+ e-` setup, do not forget to set `lpp` accordingly in the run_card:
```
     1        = lpp1    ! beam 1 type 
     1        = lpp2    ! beam 2 type
```
Note: when playing with jet cuts, either disable them all by setting `drjj`,`etaj`,`ptj` all negative or if you enable them make sure to set all three of these cuts *larger* than zero.
