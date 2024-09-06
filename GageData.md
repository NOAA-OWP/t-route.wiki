# Gage Data

## Preprocessing of USGS and USACE gage data

Preprocessing of gage data handled in the `nwm_network_preprocess` function, which handles the preprocessing of a network for simulations involving both diffusive and non-diffusive components. Here’s how it ingests and utilizes USGS- and USACE gage data, and how the return variables include processed gage data:

### Gage Data Integration:

- Function call:
`connections, param_df, wbody_conn, gages = nnu.build_connections(supernetwork_parameters)`
- Usage: 
`nnu.build_connections` is a function that constructs the network connections graph and provides a dictionary gages that maps gage IDs to segment IDs.
- Data Handling:
The gages dictionary contains gage data, which is converted into a DataFrame (link_gage_df) for further use. link_gage_df is a DataFrame mapping segment IDs to gage IDs.

### Breaking Network at Gages:

- Configuration Check: 
`break_network_at_gages = False` and `streamflow_da.get('streamflow_nudging', False)`
- Usage: 
The presence of streamflow data assimilation parameters (streamflow_da) determines whether the network should be broken at gage locations.
- Data Integration: 
If `break_network_at_gages` is True, the function will incorporate gage locations into the network structure, allowing for more refined simulations.

Mapping Gage Data:

USGS and Usace Crosswalks:
If data assimilation parameters or RFC forecasts specify crosswalk files, these are read to obtain mappings of USGS and USACE gage data.
Function Call: waterbody_types_df, usgs_lake_gage_crosswalk, usace_lake_gage_crosswalk = nhd_io.read_reservoir_parameter_file(...)
Purpose: The crosswalk files facilitate the integration of gage data into the network by providing mappings between reservoir and gage IDs.
Return Variables Relating to USGS Data
link_gage_df:

Data: Contains gage IDs and their corresponding segment IDs.
Purpose: Provides a reference for segment-to-gage relationships within the network.
usgs_lake_gage_crosswalk:

Data: Mapping of USGS gage IDs to lake IDs.
Purpose: Used to cross-reference lake IDs with gage IDs for USGS reservoirs.
usace_lake_gage_crosswalk:

Data: Similar to the USGS crosswalk but for USACE gage IDs.
Purpose: Provides cross-references for USACE reservoirs.
waterbody_types_df:

Data: Contains information about different types of waterbodies, including USGS and USACE types if specified.
Purpose: Helps categorize waterbodies and integrate them into the network.
Summary
The nwm_network_preprocess function integrates USGS gage data by creating a mapping of gages to segments and breaking the network at these gages if necessary. This process involves reading gage data, possibly adjusting network connections based on gage locations, and handling various waterbody parameters including USGS-specific information. The returned variables, particularly link_gage_df, usgs_lake_gage_crosswalk, and usace_lake_gage_crosswalk, are crucial for managing and analyzing the network's relationship with USGS and other reservoir data.
