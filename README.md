# Elmer/Ice Participation to LARMIP Experiments

---

## Participant

- Marine de Coatpont
- Cyrille Mosbeux
- Gaël Durand

**Institution:** Institut des Géoscienes et de l'Environement (IGE) Grenoble, France

---

## Model Description

The model description is also available in the `ElmerIce_description` directory as a txt file, together with the related references.

The IGE configuration of Elmer/Ice [Gagliardini et al. 2013] uses version v26.1 of the finite element model. 
The mesh resolution ranges from 1 km for both the grounding line and where velocities and thickness have strong curvature, 
to 50 km in the center of the Antarctic ice sheet. 
For stability reasons, the thickness of isolated icebergs (ice-covered area with less than 
seven elements disconnected from the ice sheet) is set to the critical thickness of 1 m if 
they appear during the simulation. The grounding line position is determined by a flotation criterion and, 
for partially floating elements, by a SEP3 sub-grid scheme [Seroussi et al. 2014]. 
A mesh point is considered deglaciated if its ice thickness is smaller than 1 m. 
Ice dynamics is resolved using the SSA [Macayeal et al. 1989], assuming an isotropic 
flow law following Glen's law [Glen 1955] with a linear friction law. 
The model domain stays unchanged during the simulation. 
A steady calving front is applied.

The model is initialized using data assimilation (DA). 
The present-day geometry is based on BedMachine Antarctica v3 Morlighem et al. 2020 
and the initial viscosity and friction parameters are inferred using an inverse 
method [Mosbeux et al. 2023, Brondex et al. 2019, Gillet-Chaulet et al. 2012] to match the 2015-2016 
surface velocities of Mouginot et al 2019. 
A 20-year relaxation under present-day forcing is performed before running the historical 
simulations over the period 2000-2015, in order to reduce inconsistencies between input 
data and inverted data when switching from a diagnostic to a prognostic simulation 
[Gillet-Chaulet et al. 2012, Klein et al. 2020].

In addition to the relaxation, we add two ad-hoc corrections to match the current ice sheet 
mass change from the IMBIE team [Otosaka et al. 2023] and its spatial distribution from 
Smith et al. 2020. 
The inverted friction coefficient is adjusted in proportion to the velocity misfit between 
the control simulation and observations Rignot et al. 2019, with a maximum correction of 10%. 
The inverted viscosity is reduced by 5% over the ice sheet.

The basal melt under floating elements is computed with the PICO module [Reese et al. 2018]. 
The ocean temperature and salinity forcing provided are averaged over the 19 regions 
defined by Reese et al. 2018, following Burgard et al. 2022. 
The resulting ocean temperature is corrected in individual regions to match the range of 
the 1994-2018 melt estimates from Adusumilli et al. 2020, and the correction is kept constant in all simulations.

The simulations use a non-linear Coulomb friction law [Joughin et al. 2019]
that incorporates the inverted friction parameter, an exponent n = 3, 
and a linear reduction of the friction coefficient as a function of the 
height above flotation in the limit of 100 m. For the LARMIP experiments, 
200-year simulations were run starting in 2015 using the MRI-ESM2-0 control forcing, 
with the melt anomalies applied following the LARMIP-2 protocol.

---

## Experiment
| Experiment | Added melt | Basin |
|------------|-------------|-------------|
| P001 | Constant basal melt of 8 m/yr | Filchner-Ronne  |
| P002 | Constant basal melt of 8 m/yr | East Antarctica  |
| P003 | Constant basal melt of 8 m/yr| Ross |
| P004 | Constant basal melt of 8 m/yr |Amundsen |
| P005 | Constant basal melt of 8 m/yr  |Peninsula |
| P006 | Ramp basal melt: melt increases linearly up to 8 m/yr over 110 years, then stays constant |Filchner-Ronne |
| P007 | Ramp basal melt | East Antarctica|
| P008 | Ramp basal melt  |Ross|
| P009 | Ramp basal melt | Amundsen|
| P010 | Ramp basal melt | Peninsula |
| P011 | no additional basal melt | Control run (CTRL) |

---

## Overview

Figures illustrating Elmer/Ice contribution to LARMIP experiments are also in the `Figures` directory.

### Sea-level contribution for Elmer/Ice experiment to LARMIP

![Figure 1](Figures/sle_contribution_ismip7_files_2015-2215.png)

### Rate of se-level contribution for Elmer/Ice experiment to LARMIP
![Figure 2](Figures/sle_rate_ismip7_files_2015-2215.png)