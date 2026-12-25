# Data

`pvgis_raw.csv` is the hourly series for Jodhpur, Rajasthan (26.2389 N, 73.0243 E), 2015-01-01 to 2023-12-31 (78,888 rows), downloaded from PVGIS 5.3 (ERA5 radiation database) and stored in parsed form.

Columns: `time` (UTC), `P` (modelled PV power of a 1 kWp crystalline-silicon system with 14 % losses, W), `G` (plane-of-array irradiance, W/m2), `SunH` (sun height, degrees), `T` (2 m air temperature, deg C), `WS` (10 m wind speed, m/s).

**P is modelled, not measured plant output.**

Source: PVGIS, European Commission Joint Research Centre, https://re.jrc.ec.europa.eu/pvg_tools/ (please check the PVGIS terms of use and cite PVGIS and ERA5, Hersbach et al., 2020). The file is included so that the experiments can be reproduced when the PVGIS service is unavailable.

To use it, copy it next to the notebook as `pvgis_raw.csv` (in Colab: upload it in the Files panel). The notebooks recognise it automatically.
