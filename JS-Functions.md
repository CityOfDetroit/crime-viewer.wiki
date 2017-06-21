## locate
input: text data from the search bar for the geocoder

actions:
- zoom the map to the location
- change the currently selected boundaries

## filter
input: values from the geo/datettime/category pickers

output: a Socrata URL that reflects those filters

## fetch
input: a Socrata URL

output: a GeoJSON object to feed to other functions

## mapData
input: GeoJSON

actions: put the GeoJSON on the map

## summarize
input: GeoJSON

output: summary statistics

actions: put those statistics into the summary sidebar

## export
input: GeoJSON

output:
- a .csv of incidents
- a .css print style for printing