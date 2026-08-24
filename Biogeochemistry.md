This page refers to the [selmaprotbas.F90](https://github.com/jorritmesman/selmaprotbas/blob/main/selmaprotbas/selmaprotbas.F90) script.

The biogeochemistry module is called "selmaprotbas" and this module should only be initialised once.

# Content
* [State variables](https://github.com/jorritmesman/selmaprotbas/wiki/Biogeochemistry#state-variables)
* [Parameters](https://github.com/jorritmesman/selmaprotbas/wiki/Biogeochemistry#parameters)
* Pelagic processes
    * Nitrification
    * Mineralisation
        * Effect of temperature
        * Effect of nitrate
        * Denitrification
        * Anammox and sulphate effects
        * Oxygen uptake
* Bottom processes
    * Resuspension and sedimentation
    * Mineralisation
        * Effect of temperature
        * Effect of nitrate
        * Denitrification
        * Anammox and sulphate effects
        * Oxygen uptake (from the water column)
* Surface processes
    * Oxygen reaeration

# State variables
| State variable | Long name | Unit | Domain | Information |
| -------- | ------- | ------- | ------- | ------- |
| o2 | oxygen | mmol O2/m3 | Pelagic | In `env_type="fresh"`, has a minimum concentration of 0, in `"marine"` it can go below 0 |
| aa | ammonium | mmol N/m3 | Pelagic | - |
| nn | nitrate | mmol N/m3 | Pelagic | - |
| po | phosphate | mmol P/m3 | Pelagic | - |
| si | silicate | mmol Si/m3 | Pelagic | - |
| dd_c | carbon detritus | mmol C/m3 | Pelagic | - |
| dd_n | nitrogen detritus | mmol N/m3 | Pelagic | - |
| dd_p | phosphorus detritus | mmol P/m3 | Pelagic | - |
| dd_si | silicate detritus | mmol Si/m3 | Pelagic | - |
| fl_c| carbon fluff | mmol C/m2 | Sediment | - |
| fl_n | nitrogen fluff | mmol N/m2 | Sediment | - |
| fl_p | phosphorus fluff | mmol P/m2 | Sediment | - |
| fl_si| silicate fluff | mmol Si/m2 | Sediment | - |
| pw | PFe_w | mmol P/m3 | Pelagic | Iron-bound P in the pelagic |
| pb | PFe_s | mmol P/m2 | Sediment | Iron-bound P in the sediment |

# Parameters
| Parameter name | Unit | Default | Description | Extra|
| -------- | ------- | ------- | ------- | ------- |
| env_type| - | "marine" | Define environment type, either "fresh" or "marine" | Sets oxygen and sulphate processes |
| wdz | m/d | -4.5 | Vertical velocity of detritus | positive: upwards/floating, negative: downwards/sinking |
| wpo4| m/d | -1.0 | Vertical velocity of suspended P-Fe | positive: upwards/floating, negative: downwards/sinking |
| dn| 1/d | 0.003 | Detritus mineralization rate | At 0 degC |
| dn_sed| 1/d | 0.002 | Sediment mineralization rate | At 0 degC |
| kc| m2/mmol C | 0.0036 | Specific light attenuation of detritus | - |
| q10_rec| 1/K | 0.15 | Temperature dependence of detritus remineralization | Affects `dn` by multiplying with `exp(q10_rec*temp)` |
| q10_recs| 1/K | 0.175 | Temperature dependence of sediment remineralization | Affects `dn_sed` by multiplying with `exp(q10_recs*temp)` |
| ade_r0| 1/d| 0.1 | Maximum chemolithoautotrophic denitrification rate | Has effect under anoxia only in the pelagic |
| alphaade| mmol N/m3| 1.0 | Half-saturation constant for chemolithoautotrophic denitrification | Controls effect `ade_r0` based on `nn`, through a Michaelis-Menten constant|
| mbnnrate| - | 0.1 | Mineralization by nitrate rate relative to mineralization by oxygen | This was a constant in the original SELMA model |
| mbsrate | - | 0.1 | Mineralization by sulphate rate relative to mineralization by oxygen | Set to 0.0 if `env_type="fresh"`! |
| den_frac_denanmx| - | 1.0 | Relative contribution of denitrification out of total denitrification + anammox in pelagic | Default 1.0 means no anammox processes |
| den_frac_denanmx_sed| - | 1.0 | Relative contribution of denitrification out of total denitrification + anammox in sediment| Default 1.0 means no anammox processes |
| nitrif_rate | 1/d | 0.1 | Nitrification rate | This was a constant in the original SELMA model |
| tau_crit| N/m2 | 0.07 | Critical shear stress | Above this limit erosion, otherwise sedimentation |
| sedrate | m/d | 2.25 | Detritus sedimentation rate | Active when bottom stress < `tau_crit` |
| erorate| 1/d | 6.0 | Sediment erosion rate | Active when bottom stress > `tau_crit` |
| sedratepo4| m/d | 0.5 | P-Fe sedimentation rate | Active when bottom stress < `tau_crit` |
| eroratepo4| 1/d | 6.0 | P-Fe erosion rate | Active when bottom stress > `tau_crit` |
| po4ret| - | 0.18 | Fraction of mineralized phosphate that is converted to iron-phosphate-complexes in oxic sediments | Affects rate at which `po` in bottom water is locked into `pb` under oxic conditions |
| pburialrate| 1/d | 0.007 | Phosphate burial rate | Only affects `pb` (`fl_burialrate` affects `fl_p`!) |
| fl_burialrate| 1/d | 0.001 | Sediment burial rate | First-order burial rate |
| pliberationrate| 1/d | 0.1 | Phosphate liberation rate, anoxic sediments | Only affects `pb` (opposite of `pburialrate`) |
| ipo4th| mmol P/m2 | 100.0 | Maximum phosphorus density available for burial | Only affects `pb` |
| br0| 1/d | 0.03 | Bioresuspension rate | Affects conversion of fluff into detritus, only happens in oxic sediments (Michaelis-Menten) |
| fds| - | 0.7 | Fraction of sediment remineralization fueled by denitrification | Affects oxic sediments |
| o2sat_method| - | 1 | Method to calculate oxygen saturation concentration | 1=Weiss; 2=Helcom polynomial; 3=seawater temperature only |
| o2corr_method| - | 0 | Correct oxygen saturation for pressure | 0=not used; 1=elevation-based; 2=pressure-based |
| o2pvel_method| - | 2 | Method to calculate piston velocity | 1=user-defined parameter; 2=Liss & Merlivat; 3=Cole & Caroco, fresh; 4=Cole & Caroco, salt; 5=iHAMOCC model |
| pvel| m/d | 5.0 | Piston velocity | Only used if o2pvel_method=1 |
| elevation| m.a.s.l. | 0.0 | Elevation of the surface in meters above sea level| Only used if o2corr_method=1 |
| diagnostics | - | .false. | Toggle diagnostic output | Generates extra diagnostic output variables in output file |
