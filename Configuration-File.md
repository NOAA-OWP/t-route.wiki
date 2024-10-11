<details><summary>Table of Contents</summary>  

* [Background](https://github.com/NOAA-OWP/t-route/wiki/Configuration-File#background)  
* [Schema](https://github.com/NOAA-OWP/t-route/wiki/Configuration-File#schema)  
* [Example Configurations](https://github.com/NOAA-OWP/t-route/wiki/Configuration-File#example-configurations)  

</details>

## Background
The configuration file is a user-defined YAML file dictating the features for a t-route run. Customization is a key attribute of t-route, so the configuration options are numerous. However, reasonable default values have been applied wherever possible, so users can typically operate t-route with minimal defined parameters in the configuration file. 

## Schema
The t-route configuration files are structured to represent key concepts with the following components:

1. log parameters - specify how logging and debugging are performed
2. network topology parameters - specify how the stream network is synthesized
3. compute parameters - specify how the routing simulation will be run, including optional features such as data assimilation
4. output parameters - specify what information will be output and in what format
5. BMI parameters - specify BMI related information (${\color{red}outdated, ignore for now}$)

## Example Configurations

### Simple Configurations
[Muskingum-Cunge routing only](https://github.com/NOAA-OWP/t-route/blob/master/doc/sample_config_MCOnly.yaml)

[Muskingum-Cunge and Waterbody routing](https://github.com/NOAA-OWP/t-route/blob/master/doc/sample_config_MC_with_waterbodies.yaml)
### NWM Operational Templates
See [here](https://github.com/NOAA-OWP/t-route/tree/master/test/operational_configurations) for standard NWM operational configurations.

See [here](https://github.com/NOAA-OWP/t-route/wiki/National-Water-Model-Operations) for further information on each of these configurations.
### Lower Colorado, TX Test Case
[Test folder](https://github.com/NOAA-OWP/t-route/tree/master/test/LowerColorado_TX) for the Lower Colorado using t-route designed for NWMv3.0

[Test folder](https://github.com/NOAA-OWP/t-route/tree/master/test/LowerColorado_TX_v4) for the Lower Colorado using t-route designed for NextGen

