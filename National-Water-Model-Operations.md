### Summary
The operational National Water Model for CONUS operates in both a forecast mode and a retrospective mode (analysis and assimilation). Each of these modes have 3 configurations based on simulation duration, resulting in 6 unique configurations:
* [Standard Analysis and Assimilation](https://github.com/NOAA-OWP/t-route/wiki/National-Water-Model-Operations#standard-analysis-and-assimilation)
* [Extended Analysis and Assimilation](https://github.com/NOAA-OWP/t-route/wiki/National-Water-Model-Operations#extended-analysis-and-assimilation)
* [Long Range Analysis and Assimilation](https://github.com/NOAA-OWP/t-route/wiki/National-Water-Model-Operations#long-range-analysis-and-assimilation)
* [Short Range Forecast](https://github.com/NOAA-OWP/t-route/wiki/National-Water-Model-Operations#short-range-forecast)
* [Medium Range Forecast](https://github.com/NOAA-OWP/t-route/wiki/National-Water-Model-Operations#medium-range-forecast)
* [Long Range Forecast](https://github.com/NOAA-OWP/t-route/wiki/National-Water-Model-Operations#long-range-forecast)

#### Standard Analysis and Assimilation
* Operates from T-3 to T
* Streamflow nudging is ON
* Persistence DA is ON
* RFC DA is ON
* [Sample Configuration File](https://github.com/NOAA-OWP/t-route/blob/master/test/operational_configurations/Standard_AnA.yaml)

#### Extended Analysis and Assimilation
* Operates from T-28 to T
* Streamflow nudging is ON
* Persistence DA is OFF
* RFC DA is ON
* [Sample Configuration File](https://github.com/NOAA-OWP/t-route/blob/master/test/operational_configurations/Extended_AnA.yaml)

#### Long Range Analysis and Assimilation
* Operates from T-12 to T
* Streamflow nudging is ON
* Persistence DA is OFF
* RFC DA is OFF
* [Sample Configuration File](https://github.com/NOAA-OWP/t-route/blob/master/test/operational_configurations/LongRange_AnA.yaml)

#### Short Range Forecast
* Operates from T to T+18
* Streamflow nudging is ON
* Persistence DA is ON
* RFC DA is ON
* [Sample Configuration File](https://github.com/NOAA-OWP/t-route/blob/master/test/operational_configurations/ShortRange_Forecast.yaml)

#### Medium Range Forecast
* Operates from T to T+240
* Streamflow nudging is ON
* Persistence DA is ON
* RFC DA is ON
* [Sample Configuration File](https://github.com/NOAA-OWP/t-route/blob/master/test/operational_configurations/MediumRange_Forecast.yaml)

#### Long Range Forecast
* Operates from T to T+720
* Streamflow nudging is ON
* Persistence DA is OFF
* RFC DA is OFF
* [Sample Configuration File](https://github.com/NOAA-OWP/t-route/blob/master/test/operational_configurations/LongRange_Forecast.yaml)
