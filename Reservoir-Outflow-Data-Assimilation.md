### Persistence
The module currently assimilates real-time data feeds for a selected number of reservoirs from the U.S. Geological Survey (USGS) and the U.S. Army Corps of Engineers (USACE) who have flow measurement gages at the reservoir outlets or immediately downstream of the reservoirs. For the USGS-persistence approach specifically, gages within 5 km of waterbodies and with a drainage area of waterbody outlet within 95% of the drainage area of gage were selected. This module replaces the normal [Level Pool routing](https://github.com/NOAA-OWP/t-route/wiki/Reservoir-Routing) for a particular reservoir that is selected to run as USGS-persistence or USACE-persistence reservoir object.

For use in the National Water Model, all persistence-type reservoirs will utilize the persistence (P) method for both the Standard and Extended Analysis and Assimilation (AnA) cycles/simulations. In forecast simulations, for each reservoir that is designated to run P, the observed discharge will be persisted for the full length of the forecast cycle. Based upon hydrological evaluations, each reservoir is designated to use P in either the Short-Range Forecasts (18 hours) only, Medium-Range Forecasts (10 days) only, or both types of forecasts. A reservoir will run level pool for the forecast mode that it is not designated to run P. The gage flow is persisted, but if the mass balance indicates waterbody storage will be exceeded, then the persisted flow will be adjusted to allow for higher releases. In addition, If waterbody storage would reach zero or below, the available water received from inflow is used to alter the release (i.e., outflow = inflow).


### RFC


### Great Lakes
