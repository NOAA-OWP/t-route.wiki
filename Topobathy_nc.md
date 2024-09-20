# Topobathy Files (.netcdf)

The topobathy files provide natural cross-section data for river segments, which is used in hybrid simulations to enhance the accuracy of diffusive wave routing. The data is read from netCDF files and stored in dataframes for both the original and refactored hydrofabric, depending on the configuration.

## Topobathy Files - V3

In version V3, the netCDF topobathy files are imported in **`nwm_network_preprocess`** during the processing of hybrid simulations, which involve both MC and diffusive wave routing. The processing follows:

- Topobathy File Identification:

The code checks whether the simulation is set up to run as a hybrid using **`run_hybrid`** flag in **`compute_parameters["hybrid_parameters"]`**.
If hybrid routing is enabled and **`use_topobathy`** is set to **`True`**, it means natural cross-section data (topobathy data) will be utilized during the simulation. The **`topobathy_file`** and **`refactored_topobathy_file`** parameters specify the file paths for the topobathy data. These files contain natural cross-section information for river segments. If the simulation uses the original (non-refactored) hydrofabric, the **`topobathy_file`** is read. If a refactored network is used, the **`refactored_topobathy_file`** will be read.

- Reading Topobathy Data:

If hybrid routing with topobathy is enabled, the topobathy NetCDF file is read using the function **`nhd_io.read_netcdf(topobathy_file)`**. The data is then set to use the **`link`** (or **`comid`**) column as its index, which represents the river segment IDs. The data read from the file is stored in the dataframe **`topobathy_df`**. If the simulation also involves a refactored hydrofabric (using **`run_refactored`**), a separate unrefactored topobathy file is also loaded into a dataframe, called **`unrefactored_topobathy_df`**. 

If no topobathy file is provided, a default trapezoidal geometry will be used for routing, in which case the **`topobathy_df`** is initialized as an empty dataframe.

At the end, the **`topobathy_df`** (containing the natural cross-section data) and **`unrefactored_topobathy_df`** are returned along with other network and hydraulic data. These data are utilized in further network processing for hybrid simulations.

