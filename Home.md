# Thoughts 
## standard_name
### Pollen
* [GRASS_POLLEN_CONCENTRATION](https://github.com/mo-benjaminevans/netCDF/blob/a84b002d26d972fc98b031a3fe8d2c4712d6ef5c/example-metadata/NAME/pollen_Fields_grid_conc_C1_T1_202505260100.cdl#L54) should use  
`GRASS_POLLEN_CONCENTRATION:standard_name ="number_concentration_of_biological_taxon_pollen_grains_in_air"`
See  [cf-conventions.html#taxon-names-and-identifiers](https://cfconventions.org/cf-conventions/cf-conventions.html#taxon-names-and-identifiers)
The units would need to change.

### RSMC
* [CAESIUM_137_AIR_CONCENTRATION](https://github.com/mo-benjaminevans/netCDF/blob/a84b002d26d972fc98b031a3fe8d2c4712d6ef5c/example-metadata/NAME/rsmc_test1_Fields_grid1_C1_T1_201807040000.cdl#L62) should use  
`CAESIUM_137_AIR_CONCENTRATION:standard_name ="integral_wrt_time_of_radioactivity_concentration_of_137Cs_in_air"`
* [CAESIUM_137_DEPOSITION](https://github.com/mo-benjaminevans/netCDF/blob/a84b002d26d972fc98b031a3fe8d2c4712d6ef5c/example-metadata/NAME/rsmc_test1_Fields_grid1_C1_T1_201807040000.cdl#L76)  
`CAESIUM_137_DEPOSITION:standard_name ="surface_radioactivity_content_of_137Cs"`

### VAAC - QVA
* [VOLCANIC_ASH_AIR_CONCENTRATION](https://github.com/mo-benjaminevans/netCDF/blob/a84b002d26d972fc98b031a3fe8d2c4712d6ef5c/example-metadata/NAME/QVA_grid1_C1_T1_201810221200.cdl#L55) should use  
`VOLCANIC_ASH_AIR_CONCENTRATION:standard_name ="mass_concentration_of_volcanic_ash_in_air"`
The units would need to change. Check with what avaition do.

### Chemet
* [TRACER_AIR_CONCENTRATION](https://github.com/mo-benjaminevans/netCDF/blob/a84b002d26d972fc98b031a3fe8d2c4712d6ef5c/example-metadata/NAME/chemet_test1_Fields_grid2_C1_T1_201807031200.cdl#L54) needs a standard_name

### AQ
* [NO2_CONCENTRATION](https://github.com/mo-benjaminevans/netCDF/blob/a84b002d26d972fc98b031a3fe8d2c4712d6ef5c/example-metadata/NAME/aq_ukca_raq_mode10_Fields_grid_nc_C1_T1_201904010000.cdl#L54) should use
`NO2_CONCENTRATION:standard_name ="mass_concentration_of_nitrogen_dioxide_in_air"`
The units would need to change.

### FMD - Foot and Mouth Disease
* [TCID50_AIR_CONCENTRATION](https://github.com/mo-benjaminevans/netCDF/blob/a84b002d26d972fc98b031a3fe8d2c4712d6ef5c/example-metadata/NAME/FMD_Fields_grid1_C1_T1_202307030000.cdl#L45)
would need a standard_name. like `"mass_content_of_biological_taxon_in_air"`
