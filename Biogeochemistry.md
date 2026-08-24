This page refers to the [selmaprotbas.F90](https://github.com/jorritmesman/selmaprotbas/blob/main/selmaprotbas/selmaprotbas.F90) script.

# Content
* State variables
* Parameters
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