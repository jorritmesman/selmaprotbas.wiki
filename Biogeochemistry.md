This page refers to the [selmaprotbas.F90](https://github.com/jorritmesman/selmaprotbas/blob/main/selmaprotbas/selmaprotbas.F90) script.

The biogeochemistry module is called "selmaprotbas" and this module should only be initialised once.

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

# Notes on reading the code
Due to its object-oriented nature, the code refers to parameters and variables of its own module by `self%`. Numbers have the `_rk` suffix to mark them as "real" (continuous) numbers rather than integers. Both have been removed in the code snippets on this wiki, but will be found in the code itself.

The code has been modified to use several "switches", where e.g. `o2_switch` is 1 if `o2 > 0` and 0 otherwise. Gradual switches (e.g. `nn_gswitch`) are 2nd order Michaelis-Menten equations, by default using a constant of 0.001. This means that are 0 when the variable is 0 and they gradually tend to 1 when the variable reaches high values.

# Pelagic processes
## Nitrification
Nitrification rate depends on oxygen availability (1st order Michaelis-Menten) and temperature

`o2 / (0.01 + o2) * nitrif_rate * exp(0.11 * temp)` (note: o2 is always positive here, even with `env_type="marine"`)

## Mineralisation
### Base rate and effect of temperature
The base mineralisation rate (`ldn`) is affected by temperature

`ldn = dn * exp(q10_rec*temp)`

### Denitrification
Happens only under anoxia and increases with higher `nn`. If `den_frac_denanmx` differs from the default, the denitrification rate `ldn_N` is reduced in favour of `anmx` (see below). 

`ldn_N = ldn * mbnnrate * nn_gswitch * (1.0-o2_switch) * den_frac_denanmx`

### Anammox and sulphate effects
These are not used in the default settings, but can be switched on by reducing `den_frac_denanmx` and/or setting `env_type` to "marine" and increasing `mbsrate`.

Anammox behaves similarly to denitrification, but also depends on ammonium

`anmx = ldn * mbnnrate * nn_gswitch * gradual_switch(aa, 0.001) * (1.0 - o2_switch) * (1.0 - den_frac_denanmx)`

Mineralisation with sulphate happens under anoxia and is faster under low nitrate

`ldn_S = ldn * mbsrate * (1.0 - nn_gswitch) * (1.0 - o2_switch)`

### Chemolithoautotrophic denitrification
Chemolithoautotrophic denitrification happens under anoxia and is faster at high `nn`

Reference: Schmidt & Eggert (2012). A regional 3D coupled ecosystem model of the Benguela upwelling system. Marine Science Reports, 87

`ade = ade_r0 * gradual_switch(nn, alphaade) * (1.0 - o2_switch)`

## Effect on state variables
The following pelagic state variables are affected by different processes<br>
`o2: ldn, ldn_S, nf, ade`<br>
`aa: ldn, ldn_N, anmx, ldn_S, nf`<br>
`nn: ldn_N, anmx, nf, ade `<br>
`po: ldn, ldn_N, anmx, ldn_S`<br>
`si: ldn, ldn_N, anmx, ldn_S`<br>
`dd_c: ldn, ldn_N, anmx, ldn_S`<br>
`dd_n: ldn, ldn_N, anmx, ldn_S`<br>
`dd_p: ldn, ldn_N, anmx, ldn_S`<br>
`dd_si: ldn, ldn_N, anmx, ldn_S`<br>

# Bottom processes
In the bottom loop, most processes that change the amount of an element in the sediment, are mirrorred by the same amount of change in the pelagic variable, to conserve the mass balance. Burial processes are the only exception to this and are a sink in the model.

## Sedimentation and (bio-)resuspension
Sedimentation and resuspension regulate the exchange between detritus (`dd`) and sediment fluff (`ff`) (or, for P-Fe, `pw` and `pb`)

Bioresuspension is active in oxic sediments and depends on the `br0` parameter

`biores = br0 * gradual_switch(o2, 0.03)` (`o2` is always positive here)

Sedimentation and "regular" resuspension instead depend on the bottom stress `taub`, which is calculated by the host model. If `taub > tau_crit`, resuspension occurs, otherwise sedimentation occurs. P-Fe is regulated by separate parameters.

`llsd=erorate*(taub-tau_crit)/tau_crit` erosion, if `taub > tau_crit`, otherwise 0 <br>
`bpsd=eroratepo4*(taub-tau_crit)/tau_crit` erosion of P-Fe, if `taub > tau_crit`, otherwise 0 <br>
`llds=sedrate*(tau_crit-taub)/tau_crit` sedimentation, if `taub < tau_crit`, otherwise 0 <br>
`bpds=sedratepo4*(tau_crit-taub)/tau_crit` sedimentation of P-Fe, if `taub < tau_crit`, otherwise 0 <br>

## Mineralisation (sediment)
Mineralisation in the sediment regulates the conversion of fluff into dissolved inorganic fractions, and the uptake of oxygen.

This section mirrors the pelagic mineralisation equations to a large extent, although the availabilty of oxygen is additionally controlled by the `fds` parameter
### Base rate and effect of temperature
The base sediment mineralisation rate (`recs`) is affected by temperature

`recs = dn_sed * exp(q10_recs * temp)`

### Denitrification
Happens only under anoxia and increases with higher `nn`. If `den_frac_denanmx_sed` differs from the default, the denitrification rate `ldn_N` is reduced in favour of `anmx` (see below). 

`ldn_N = recs * mbnnrate * nnb_gswitch * (1.0-oxb_switch) * den_frac_denanmx_sed`

### Anammox and sulphate effects
These are not used in the default settings, but can be switched on by reducing `den_frac_denanmx_sed` and/or setting `env_type` to "marine" and increasing `mbsrate`.

Anammox behaves similarly to denitrification, but also depends on ammonium

`anmx = recs * mbnnrate * nnb_gswitch * aab_gswitch * (1.0 - oxb_gswitch)*(1.0 - den_frac_denanmx_sed)`

Mineralisation with sulphate happens under anoxia and is faster under low nitrate

`ldn_S = recs * mbsrate * (1.0 - nnb_gswitch) * (1.0 - oxb_switch)`

### Influence of oxygen and the fds parameter
Absence of o2 tends to slow down the mineralisation rate, when it relies solely on `ldn_N` (and `anmx` and `ldn_S` if they are used). Under oxic conditions, the `fds` parameter affects what fraction of the sediment is addititionally restricted by `mbnnrate` and availability of ammonium (so, a potential slower form of mineralisation). In the code, this is slower part stored as an auxiliary variable `ldn_ndn`.

## P-Fe retention and liberation
P retention occurs under oxic conditions and liberation under anoxic conditions. 

`pret = po4ret  * oxb_switch` <br>
`plib = pliberationrate * (1.0 - oxb_switch)`

`pret` converts pelagic `po` into sediment `pb` and `plib` does the opposite. 

Note: the pelagic `pw` is only created by (bio-)resuspension of `pb` and not formed in the water column

## Burial 
Burial rates are set as a 1st order exponential decay rate based on `fl_burialrate`, with exception of `pb` which is affected by `pburialrate`. 

# Surface processes
## Oxygen reaeration
Oxygen reaeration is the only surface process in the Selmaprotbas biogeochemistry module (although atmospheric fluxes can be set for any variable via standard FABM vocabulary).

Oxygen reaeration is primarily affected by two separate steps: 1) the oxygen saturation concentration and 2) the piston velocity. Three "method parameters" can be set to affect the reaeration: `o2sat_method` and `o2corr_method` affect the saturation concentration and `o2pvel_method` affects the piston velocity. The final oxygen flux is `p_vel * (osat - o2)`.

### o2sat_method
**`o2sat_method=1`** (default)<br>
Calculates oxygen saturation according to [Weiss (1970)](https://doi.org/10.1016/0011-7471(70)90037-9), which considers both temperature and salinity

**`o2sat_method=2`**<br>
Source as written in original SELMA code: "use polynom approximation to order S & T ** 3 for oxygen saturation derived from
www.helcom.fi/Monas/CombineManual2/PartB/AnnexB-8Appendix3.pdf". This is a polynomial derived from [Weiss (1970)](https://doi.org/10.1016/0011-7471(70)90037-9).

**`o2sat_method=3`**<br>
This is a simplified linear dependency on temperature, from the original ERGOM paper [Neumann (2000)](https://doi.org/10.1016/S0924-7963(00)00030-0). IMPORTANT: this is valid for seawater only!

### o2corr_method
**`o2corr_method=0`** (default)<br>
By default, no correction of the oxygen saturation for altitude/pressure is applied (following default SELMA behaviour)

**`o2corr_method=1`**<br>
Provide the `elevation` parameter and adjust saturation based on that. The elevation correction is inherited from the correction term used in Marelac R package for oxygen saturation based on the "paul" method. The "paul" method is based on _Paul L, 1985. Das thermische Regime der Talsperre Saidenbach und einige Beziehungen zwischen abiotischen und biotischen Komponenten_. This relationship was determined only for some lakes in Germany and may not be valid far outside that range, but it can be a useful correction in case the host model does not provide air pressure (and therefore `o2corr_method=2` would not work). It is a linear correction that adjusts the air pressure by about 1.2% per 100m.

**`o2corr_method=2`**<br>
Uses the air pressure from the host model to correct the saturation concentration (which was calculated assuming standard sea level pressure). From the iHAMOCC model, see https://github.com/BoldingBruggeman/fabm-ihamocc

### o2pvel_method
All methods include effects of wind and water temperature, apart from `o2pvel_method=1`

**`o2pvel_method=1`**<br>
The user provides a constant piston velocity using the `pvel` parameter..

**`o2pvel_method=2`** (default)<br>
Using the default method, piston velocity depends on wind and temperature. Source: [Liss & Merlivat (1986)](https://doi.org/10.1007/978-94-009-4738-2_5) (referred to by [Miladinova & Stips, 2010](https://doi.org/10.5194/os-6-461-2010)))

**`o2pvel_method=3`**<br>
Based on [Cole & Caroco (1998, L&O)](https://doi.org/10.4319/lo.1998.43.4.0647) following [Staehr et al. (2010, L&O Methods)](https://doi.org/10.4319/lom.2010.8.0628). The Schmidt number in this equation was determined for **freshwater**, based on [Wanninkhof (1992, Journ. of Geophys. Res.)](https://doi.org/10.1029/92JC00188).

**`o2pvel_method=4`**<br>
Exactly the same as `o2pvel_method=4`, but now the Schmidt number was determined for **seawater**.

**`o2pvel_method=5`**<br>
Method from the iHAMOCC model (https://github.com/BoldingBruggeman/fabm-ihamocc) and Schmidt number from [Wanninkhof (2014)](https://doi.org/10.4319/lom.2014.12.351), Table 1, **for seawater**. Note that the ice-cover correction from the iHAMOCC model is not applied here.