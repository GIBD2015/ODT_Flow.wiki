
# REST APIs
Each API performs a specific task such as aggregate the flows for a selected place and download flow data for an interested geographic area. The API is specified in the **operation ** parameter in the API query(see examples below). 

## od_by_place
Return the aggregated movement between the selected place and other places. (Corresponding to the Choropleth Map function in the Explorer).

## od_daily_movement_by_place
Return the daily inter-unit movements between the selected units and other units or the selected unit’s daily intra-unit movements. 
(Corresponding to the Daily Cross-unit Movements function in the Explorer).

## od_daily_movement
Return the daily movements for all places of a specific geographic level.
Supported geographic levels and time periods for this API include:

* sg_us_state
* sg_us_county
* twitter_us_state
* twitter_world_country
* twitter_world_first_admin

* SafeGraph data from 01/01/2019 to 02/24/2021
* Twitter data from 01/01/2019 to 12/31/2020

## od_extract_data

Return the selected OD flows in either temporally aggregated format or daily format. The study area can be specified by a bbox.  For daily flows, the days selected need be less than 30. (Corresponding to the Download function in the Explorer).

## od_download_url
Same as od_extract_data, but returns a download URL and number of records instead of directly returning the csv data. (Corresponding to the Download function in the Explorer).

# API Parameters

## odt_cube 
The ODT data cube to be queried. See the available cubes below. sg indicates SafeGraph-derived population flows, twitter indicates Twitter-derived population flows. 
* sg_od_2019_state
* sg_od_2020_state
* sg_od_2021_state
* sg_od_2019_county 
* sg_od_2020_county 
* sg_od_2021_county 

* twitter_od_2019_country
* twitter_od_2020_country
* twitter_od_2019_country_first_admin
* twitter_od_2020_country_first_admin
* twitter_od_2019_state
* twitter_od_2020_state
* twitter_od_2019_county 
* twitter_od_2020_county

## place
The selected place id for the query. 
* For US county, use five-digit county FIPS as the place id; 
* For US state, use two-digit state FIPS; 
* For world countries/territories, use the ISO code (e.g., USA, ITA).  
* For the first-level subdivisions of world countries/territories, use ISO code (e.g., USA.41_1). 

## direction 
Indicates the flow direction. Possible values: 
* outflow: Population flows from the selected place to other places in the selected ODT cube. 
* inflow: Population flows from the other places to the selected places in the selected ODT cube. 
* both: Include both inflow and outflow in the selected ODT cube.
* intra: Population flows within the selected place. 

## begin end
* Available time period for Twitter:  from 01/01/2019 – 12/31/2019, 01/01/2020 – 12/31/2020. 
* Available time period for SafeGraph:  from 01/01/2019 – 12/31/2019, 01/01/2020 – 02/24/2021. 

Make sure the date selection is consistent with the year in the odt_cube. 

## bbox 
Specify the area of interest. Only for the operations of od_extract_data and od_download_url
Format: south, north, west, east. Two examples: 
* 20.193,49.331,-125.195,-64.101
* -90,90,-180,180

## data_type
Indicate type of data to be downloaded.Only for the operations of od_extract_data and od_download_url
* aggregated
* daily

# API Query Examples 

## od_by_place

Return the aggregated movement between the selected place and other places. (Corresponding to the Choropleth Map function in the Explorer).

http://gis.cas.sc.edu/GeoAnalytics/REST?operation=od_by_place&odt_cube=twitter_od_2020_county&place=12086&begin=01/01/2020&end=01/10/2020&direction=both 

http://gis.cas.sc.edu/GeoAnalytics/REST?operation=od_by_place&odt_cube=twitter_od_2019_county&place=12086&begin=01/01/2019&end=03/10/2019&direction=outflow 

http://gis.cas.sc.edu/GeoAnalytics/REST?operation=od_by_place&odt_cube=sg_od_2019_county&place=12086&begin=01/01/2019&end=03/10/2019&direction=inflow 

http://gis.cas.sc.edu/GeoAnalytics/REST?operation=od_by_place&odt_cube=sg_od_2021_tract_tx&place=48113007604&begin=01/01/2021&end=01/31/2021&direction=both

http://gis.cas.sc.edu/GeoAnalytics/REST?operation=od_by_place&odt_cube=twitter_od_2020_country_first_admin&place=USA.41_1&begin=01/01/2020&end=03/10/2020&direction=outflow




