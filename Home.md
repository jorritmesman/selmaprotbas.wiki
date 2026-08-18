# What is Selmaprotbas
Selmaprotbas is an open-source, aquatic biogeochemical model that is coupled to the Framework for Aquatic Biogeochemical Models (FABM). This coupling enables it to be coupled to a suite of physical host models and it can be run in 0D, 1D, and 3D. For more information, see the [FABM wiki](https://github.com/fabm-model/fabm/wiki).

Selmaprotbas is intended to be a model that is applicable to a wide range of systems, including lakes and oceans, and with an intermediate complexity. Its intermediate complexity allows it to describe a wide array of processes in the water column and sediment, covering e.g. oxygen, nutrient, phytoplankton, and zooplankton dynamics. However, it makes certain simplifications, so that it is not as parameter-heavy or complex as some the larger biogeochemical models in existence. 

# Wiki structure
This wiki contains pages for each of the modules of Selmaprotbas:
* Biogeochemistry (selmaprotbas.F90)
* Phytoplankton (phytoplankton.F90)
* Zooplankton (zooplankton.F90)
* Dissolved organic matter (dom.F90)
On each page, you can find some background on the processes that are included and the different options that are available.

For installation and usage instructions, we instead refer you to the [ReadMe file](https://github.com/jorritmesman/selmaprotbas) on the main page.

# Model versioning
This wiki is updated until model version 1.2.2

Updates to the model are reported in the [ReadMe file](https://github.com/jorritmesman/selmaprotbas) and different releases can be found [here](https://github.com/jorritmesman/selmaprotbas/releases). 

# Design history

# Authors
The main developer and code maintainer is Jorrit Mesman (Uppsala University, jorrit.mesman@ebc.uu.se). Parts of the code have additionally been suggested or contributed by (in alphabetical order) Fabian Bärenbold, Jorn Bruggeman, Hampus Markensten, Don Pierson, Shajar Regev, Nicolas Schnedler-Meyer, Tom Shatwell, and Muhammed Shikhani.

However, as shown under Design history, the model code builds on previous work on the ERGOM, SELMA, PROTECH, and PROTBAS models, and for this, we need to acknowledge Karsten Bolding, Jorn Bruggeman, Alex Elliott, Wolfgang Fennel, Gennadi Lessin, Hampus Markensten, Thomas Neumann, Don Pierson, and Dennis Trolle. This list is almost certainly incomplete.
