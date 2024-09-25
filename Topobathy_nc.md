# Topobathy Files (.netcdf)

The topobathy files provide natural cross-section data for river segments, which is used in hybrid simulations to enhance the accuracy of diffusive wave routing. The data is read from netCDF files and stored in dataframes for both the original and refactored hydrofabric, depending on the configuration.

## Topobathy Files - V3 
[**Warning: Development of this version of the topobathy data has been discontinued, and it is no longer recommended for use in new project**]

In version V3, the netCDF topobathy files are imported in **`nwm_network_preprocess`** during the processing of hybrid simulations, which involve both MC and diffusive wave routing. The processing follows:

- Topobathy File Identification:

The code checks whether the simulation is set up to run as a hybrid using **`run_hybrid`** flag in **`compute_parameters["hybrid_parameters"]`**.
If hybrid routing is enabled and **`use_topobathy`** is set to **`True`**, it means natural cross-section data (topobathy data) will be utilized during the simulation. The **`topobathy_file`** and **`refactored_topobathy_file`** parameters specify the file paths for the topobathy data. These files contain natural cross-section information for river segments. If the simulation uses the original (non-refactored) hydrofabric, the **`topobathy_file`** is read. If a refactored network is used, the **`refactored_topobathy_file`** will be read.

- Reading Topobathy Data:

If hybrid routing with topobathy is enabled, the topobathy NetCDF file is read using the function **`nhd_io.read_netcdf(topobathy_file)`**. The data is then set to use the **`link`** (or **`comid`**) column as its index, which represents the river segment IDs. The data read from the file is stored in the dataframe **`topobathy_df`**. If the simulation also involves a refactored hydrofabric (using **`run_refactored`**), a separate unrefactored topobathy file is also loaded into a dataframe, called **`unrefactored_topobathy_df`**. 

If no topobathy file is provided, a default trapezoidal geometry will be used for routing, in which case the **`topobathy_df`** is initialized as an empty dataframe.

At the end, the **`topobathy_df`** (containing the natural cross-section data) and **`unrefactored_topobathy_df`** are returned along with other network and hydraulic data. These data are utilized in further network processing for hybrid simulations.

## Topobathy Files - V4

For both HYFeatures- and NHD networks, topobathy is set in **`initialize_routing_scheme`** in the class **`AbstractNetwork`**. The routing type map is defined as follows: **`routing_type = [run_hybrid, use_topobathy, run_refactored]`**, and topobathy is only imported if the second entry in **`routing_type`** is **`True`**. 

A routing scheme map dictionary is defined as _routing_scheme_map, where only two dictionary keys result in importing topobathy files:

- _MCwithDiffusiveNatlXSectionNonRefactored_: **`routing_type = [True, True, False]`**
- _MCwithDiffusiveNatlXSectionRefactored_: **`routing_type = [True, True, True]`**

The latter keys, in turn, refer to classes that are invoked as child classes of **`MCwithDiffusive`**, which is, in turn, a child class of **`AbstractRouting`**. The two child classes for which **`use_topobathy`** is set to **`True`** are structured as follows:

- If **`_topobathy_df`** is empty, it loads the data from a file specified by hybrid_params under "topobathy_domain". 
- If the file is a netCDF file, it reads the data using the **`read_netcdf`** helper function (using the **`xarray`** library) and sets the **`index`** to 'link'. 
- If it's a .parquet file, it reads the data using the **`read_parquet`** helper function that is based on pandas, with specific segment IDs (**`seg_ids`**) and sets the index to 'hy_id'.
- The segment IDs for which topobathy cannot be obtained are determined next, It checks for any missing topobathy data for specific links and tries to fill them in using the _fill_in_missing_topo_data function.
After filling in missing data, it identifies "bad" links (those for which topo data can't be obtained).
It then concatenates the loaded topobathy data with the newly filled data.
For each segment, it selects the topobathy data with the minimum cs_id value to avoid duplicates and assigns this as the final _topobathy_df.
Data Integrity and Handling:

Ensures the data is correctly indexed, missing values are handled, and data is filtered to keep only the entries with the minimum cs_id for each segment.
The class is designed to work with topobathy data from NetCDF or Parquet files, handling missing data and ensuring the integrity of the loaded data for a simulation model.









