
# Iceland_Oceananigans_model

**Work in progress.** This repository holds an early version of the setup; more will be added as the work develops.

Development of a regional ocean model of **Mjóifjörður**, **Norðfjörður**  (East Fjords, Iceland) **Ísafjarðardjúp** (West Fjords, Iceland), simulating currents, temperature,
salinity and sea level with tides, rivers and the atmosphere. 

Masoumeh Kazemi, Marine and Freshwater Research Institute (Hafrannsóknastofnun, MFRI), Iceland.

[Oceananigans.jl](https://github.com/CliMA/Oceananigans.jl): ocean model, run on GPUs.

<img width="666" height="594" alt="model_glorys_temperature_2023-04-21_2023-05-10" src="https://github.com/user-attachments/assets/dc56646b-03e7-4bb0-8f69-71396b931a23" />


## Forcing

- Ocean boundary and initial state: [GLORYS12](https://data.marine.copernicus.eu/product/GLOBAL_MULTIYEAR_PHY_001_030) (Copernicus Marine)
- Tides: [TPXO10](https://www.tpxo.net)



It simulates the hydrostatic circulation, temperature and salinity of the region at forced by atmospheric reanalysis, river runoff and open-boundary data.
