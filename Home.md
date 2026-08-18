# What is Selmaprotbas
Selmaprotbas is an aquatic biogeochemical model that is coupled to the Framework for Aquatic Biogeochemical Models (FABM). It is meant to be a model that is applicable to a wide range of systems, including lakes and oceans, and with an intermediate complexity. Its intermediate complexity allows it to describe a wide array of processes in the water column and sediment, covering e.g. oxygen, nutrient, phytoplankton, and zooplankton dynamics. However, it makes certain simplifications, so that it is not as parameter-heavy or complex as some the larger biogeochemical models in existence. 

## Wiki structure
This wiki contains pages for each of the modules of Selmaprotbas:
* Biogeochemistry (selmaprotbas.F90)
* Phytoplankton (phytoplankton.F90)
* Zooplankton (zooplankton.F90)
* Dissolved organic matter (dom.F90)
On each page, you can find some background on the processes that are included and the different options that are available.

For installation and usage instructions, we instead refer you to the [ReadMe file](https://github.com/jorritmesman/selmaprotbas) on the main page.

## Model versioning
This wiki is updated until model version 1.2.2
- Can find updates in the readme on the main page

## Design history

Selmaprotbas
Adaptation to the SELMA model, coupled to the Framework for Aquatic Biogeochemical Models (FABM)

This model describes temporal dynamics of inorganic nutrients, oxygen, phytoplankton, and zooplankton. Coupled to a physical model, it does this for multiple layers or cells in the water column. The SELMA model which it was based on ("github.com/fabm-model/fabm/tree/master/src/models/selma") was itself derived from the ERGOM model (Ecological ReGional Ocean Model, "https://ergom.net/"). See the comments at the start of ./selmaprotbas/selmaprotbas.F90 for contributions and references.

Model functionality
The Selmaprotbas model describes dynamics of:

Phosphorus, nitrogen, and silicon (sediment, detritus, and dissolved)
Oxygen concentration
An unrestricted amount of phytoplankton and zooplankton groups
Simulated processes include:

Sedimentation and resuspension of sediment
Mineralisation, bio-resuspension, and burial
(De-)Nitrification
Phosphorus adsorption to iron (influenced by oxygen)
Temperature-dependent phytoplankton growth rates
Nutrient and light limitation in phytoplankton
Nitrogen-fixation and buoyancy regulation
Zooplankton grazing (potentially varying preference for prey)
Nutrient ratios in phyto- and zooplankton are kept constant, but may vary in detritus or the sediment.

All parameters can be accessed in text (YAML) format.