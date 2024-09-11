# Gage Data - RFC

## Preprocessing of RFC gage data - V3

For V3 processing in troute, RFC gage data are ingested in nwm_network_preprocess. 

### Checking and Loading RFC Parameters:
rfc_params: checking whether RFC-type reservoirs are specified by examining the rfc key within waterbody_parameters. If RFC is enabled, the following parameters are read:
- rfc_forecast: Determines whether RFC reservoir forecasts are enabled.
- param_file: Points to the reservoir parameter file containing data necessary for RFC, USGS, and USACE observations.
No further processing for RFC is conducted, if rfc_forecast is False.

### Ingesting the RFC Parameter File:
If the param_file is available and either reservoir_da (data assimilation) or rfc_forecast is enabled, nhd_io.read_reservoir_parameter_file extracts the waterbody type dataframe waterbody_types_df from the reservoir parameter file that encodes waterbody types including RFC gages:
    - Type 1: Level pool
    - Type 2: USGS Hybrid Persistence
    - Type 3: USACE Hybrid Persistence
    - Type 4: RFC
In addition, usgs- and usace lake gage crosswalks are created. 

