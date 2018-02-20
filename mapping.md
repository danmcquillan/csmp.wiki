# a mapping appendix to week 6

1. google mymaps (easy)
2. google mapping from spreadsheets (medium)
3. google fusion geolocation & mapping (medium)
4. google api (more technical)
5. leaflet.js (more technical)

## 1. simple mapping with google mymaps

* in https://www.google.co.uk/maps/ choose my maps (menu > your places > maps > create map)
* edit your custom maps https://support.google.com/maps/answer/3045850?hl=en
* share (embed, export to KML)

## 2. mapping data from a spreadsheet

if you have a spreadsheet of data with lat/lon (e.g. gps) coordinates

* copy data from spreadsheet to google docs spreadsheet (or import > convert to google docs)
* in map: import > google drive, and choose spreadsheet
* "choose columns to position placemarks"
* uniform style -> style by data column
* colour by ranges

## 3. geolocation and mapping with google fusion

this exercise explores simple map making with google fusion, using geocoding (converting place names in to map coordinates).

need a source of data e.g.

* https://www.washingtonpost.com/graphics/national/police-shootings-2016/
* https://github.com/washingtonpost/data-police-shootings/blob/master/fatal-police-shootings-data.csv#L1

##  

* install google fusion https://support.google.com/fusiontables/answer/2571232?hl=en 
* create a new fusion table
* select your google spreadsheet as input
* if it recognises a column of place names, they will be coloured yellow
* otherwise choose the column header dropdown > change > type > location
* click on the map tab: 

## 

* many locations are ambiguous. Try: Adding a location hint > 'california'
* edit locations in the wrong place e.g. Alamada: click on edit in table entry, choose 'edit geocode...'
* try Heatmap

## 4. google maps API

* https://developers.google.com/maps/
* https://developers.google.com/maps/documentation/javascript/

example: ~/Dropbox/sfck/analysis/results/no2_locations.html


## 5. leaflet.js

* http://leafletjs.com/examples/quick-start/
* if python, then try folium https://github.com/python-visualization/folium## leaflet.js
