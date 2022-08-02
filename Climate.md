The **read_clim** function will read in RHESSys formatted climate files to R - those that you already have (i.e. the .tmin, .tmax, .rain files).    
* It works for any _daily_ input    
* Climate data files do not have to span the same time period - the start and end dates do not have to be the same for rain, temperature, wind, relative_humidity, etc....     
* If the separate climate data span different time periods, days that do not coincide will be filled by NA (i.e. if temperature runs from 1980-2020 but precip runs only from 1990-2020, then precip for 1980-1990 will be filled by NA)       
* clim_in Climate file - prefix will return all matching data    
* including suffix returns just that time series (e.g. 'site.rain' only return the precipitation time series)