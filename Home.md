# What is Selmaprotbas?
Selmaprotbas is an open-source, aquatic biogeochemical model that is coupled to the Framework for Aquatic Biogeochemical Models (FABM). This coupling enables it to be coupled to a suite of physical host models and it can be run in 0D, 1D, and 3D. For more information, see the [FABM wiki](https://github.com/fabm-model/fabm/wiki).

Selmaprotbas, also abbreviated as "SP", is intended to be a model that is applicable to a wide range of systems, including lakes and oceans, and with an intermediate complexity. Its intermediate complexity allows it to describe a wide array of processes in the water column and sediment, covering e.g. oxygen, nutrient, phytoplankton, and zooplankton dynamics. However, it makes certain simplifications, so that it is not as parameter-heavy or complex as some the larger biogeochemical models that are out there. 

# Wiki and code structure
Selmaprotbas is written in FORTRAN90. The standard structure of the model code is 1) first declaring and initialising state variables and parameters (you'll find e.g. units and default parameters here) and then 2) the pelagic loop (`do` subroutine), 3) the sediment loop (`do_bottom` subroutine), and 4) (if applicable) the air-interface loop (`do_surface` subroutine). The loops are applied to every relevant grid cell in the model and ensure that the model can be run with different physical host modules that have different spatial dimensions. 

Selmaprotbas follows the standard FABM code structure, using modules. Modules can usually be initialised multiple times (e.g. initialising the _phytoplankton_ module multiple times will create multiple phytoplankton groups in your simulation) and interact with each other via the "coupling" section in the FABM YAML file. 

This wiki contains pages for each of the modules of Selmaprotbas:
* [Biogeochemistry](https://github.com/jorritmesman/selmaprotbas/wiki/Biogeochemistry)
* Phytoplankton
* Zooplankton
* Dissolved organic matter

On each page, you can find some background on the processes that are included and the different options that are available.

For installation and usage instructions, we instead refer you to the [ReadMe file](https://github.com/jorritmesman/selmaprotbas) on the main page.

Although an effort has been made to make this wiki up-to-date and representative of the code, it remains possible that things are reflected incorrectly here. We encourage you to look at the code at least in addition to this wiki; the code is relatively well-documented, which helps in understanding what is going on.

# Model versioning
This wiki is updated until model version 1.2.2

Updates to the model are reported in the [ReadMe file](https://github.com/jorritmesman/selmaprotbas) and different releases can be found [here](https://github.com/jorritmesman/selmaprotbas/releases).
 
# Authors
The main developer and code maintainer of Selmaprotbas is Jorrit Mesman (Uppsala University, jorrit.mesman@ebc.uu.se). Parts of the code have additionally been suggested or contributed by (in alphabetical order) Fabian Bärenbold, Jorn Bruggeman, Hampus Markensten, Don Pierson, Shajar Regev, Nicolas Schnedler-Meyer, Tom Shatwell, and Muhammed Shikhani.

However, as shown under [Design history](https://github.com/jorritmesman/selmaprotbas/wiki#design-history), the model code builds on previous work on the ERGOM, SELMA, PROTECH, and PROTBAS models, and for this, we need to acknowledge Karsten Bolding, Jorn Bruggeman, Alex Elliott, Wolfgang Fennel, Gennadi Lessin, Hampus Markensten, Thomas Neumann, Don Pierson, and Dennis Trolle. This list is almost certainly incomplete.

Work on the Selmaprotbas model was funded by:
1. The European Union’s Horizon 2020 Research and Innovation Programme under the Marie Skłodowska-Curie grant agreement no. 722518 ([MANTEL ITN project](https://cordis.europa.eu/project/id/722518/reporting))
2. Formas (Swedish Research Council for Sustainable Development) and the European Union’s Horizon Europe Programme under the 2022 Joint Transnational Call of the European Partnership Water4All (Grant Agreement n°101060874) ([MEWS project](https://mews-water.com/))

# Design history
The foundation of the Selmaprotbas model is the model [ERGOM](https://ergom.net/) (Ecological ReGional Ocean Model; [Neumann et al. 2002](https://doi.org/10.1029/2001GB001450)), [Neumann & Schernewski, 2008](https://doi.org/10.1016/j.jmarsys.2008.05.003)). This model was later adapted to the FABM framework by Gennadi Lessin and Jorn Bruggeman and modularised, and got the name SELMA (Simple EcoLogical Model for the Aquatic), which is still available as [a separate FABM model](https://github.com/fabm-model/fabm/tree/master/src/models/selma).

In 2018, several changes were made to SELMA code base by Jorrit Mesman, which included shifting from N-based to C-based biomass tracking, inclusion of a silica cycle, separate pools for N, P, C, and Si in detritus/fluff, and several additional changes. Several phytoplankton growth parameterisations from [Reynolds et al. (2021)](https://doi.org/10.1016/S0304-3800(01)00330-1) (and indirectly, the [PROTECH](https://www.ceh.ac.uk/services/lake-ecosystem-models-assessing-phytoplankton) and [PROTBAS](https://doi.org/10.1016/j.ecolmodel.2007.04.023) models) were included as additional options. Because these changes were not backwards compatible with the old version, it was decided to give the model a new name: Selmaprotbas, as a merge between the SELMA and PROTBAS (PROTech Based Algal Simulations) models. The Selmaprotbas model and the changes relative to its predecessors, were shortly described in [Mesman et al. (2022)](https://doi.org/10.1002/lno.12040) and its supplementary material.

Since then, further changes have been made to the model, including expanded phytoplankton growth parameterisation, the addition of a dissolved organic matter module (based on [DOMCAST](https://github.com/fabm-model/fabm/tree/master/src/models/niva/domcast)), and potential inclusion of anammox processes, in addition to several bug fixes. 

Note: yes, so "Selmaprotbas" technically stands for "Simple EcoLogical Model for the Aquatic Phytoplankton RespOnses To Environmental CHange Based Algal Simulations". We do not encourage the use of this full name.
