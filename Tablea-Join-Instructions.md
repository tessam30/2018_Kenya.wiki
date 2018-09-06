### This provides instructions for joining the scraped election data with the constituency level shapefile in Tableau. This should allow one to reproduce a graphics similar to the one below.

![Kenya Election Results Sample Map](https://user-images.githubusercontent.com/5873344/45162825-e3494d00-b1bc-11e8-83ed-98ba7109142e.png)

### Loading data in Tableau
* Load the KEN_election_results.csv
* Load the gadm36_KEN_2.shp
* Change the shapefile join calculation to ```Int([CC 2 (gadm36 KEN 2.shp)])``` to coerce the ```CC 2``` field to a integer
* Data should be joined

