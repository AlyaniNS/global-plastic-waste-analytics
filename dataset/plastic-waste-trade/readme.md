# Plastic waste imports - Data package

This data package contains the data that powers the chart ["Plastic waste imports"](https://ourworldindata.org/grapher/plastic-waste-trade?v=1&csvType=full&useColumnShortNames=false&metric=imports&rate=total) on the Our World in Data website. It was downloaded on March 15, 2026.

### Active Filters

A filtered subset of the full data was downloaded. The following filters were applied:

## CSV Structure

The high level structure of the CSV file is that each row is an observation for an entity (usually a country or region) and a timepoint (usually a year).

The first two columns in the CSV file are "Entity" and "Code". "Entity" is the name of the entity (e.g. "United States"). "Code" is the OWID internal entity code that we use if the entity is a country or region. For most countries, this is the same as the [iso alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) code of the entity (e.g. "USA") - for non-standard countries like historical countries these are custom codes.

The third column is either "Year" or "Day". If the data is annual, this is "Year" and contains only the year as an integer. If the column is "Day", the column contains a date string in the form "YYYY-MM-DD".

The final column is the data column, which is the time series that powers the chart. If the CSV data is downloaded using the "full data" option, then the column corresponds to the time series below. If the CSV data is downloaded using the "only selected data visible in the chart" option then the data column is transformed depending on the chart type and thus the association with the time series might not be as straightforward.


## Metadata.json structure

The .metadata.json file contains metadata about the data package. The "charts" key contains information to recreate the chart, like the title, subtitle etc.. The "columns" key contains information about each of the columns in the csv, like the unit, timespan covered, citation for the data etc..

## About the data

Our World in Data is almost never the original producer of the data - almost all of the data we use has been compiled by others. If you want to re-use data, it is your responsibility to ensure that you adhere to the sources' license and to credit them correctly. Please note that a single time series may have more than one source - e.g. when we stich together data from different time periods by different producers or when we calculate per capita metrics using population data from a second source.

## Detailed information about the data


## Plastic waste imports
The amount of plastic waste a country imports from other countries, measured in tonnes per year.
Last updated: September 25, 2025  
Next update: September 2026  
Date range: 1988–2024  
Unit: tonnes  


### How to cite this data

#### In-line citation
If you have limited space (e.g. in data visualizations), you can use this abbreviated in-line citation:  
United Nations Comtrade Database (2025); United Nations Comtrade Database (2023) – with minor processing by Our World in Data

#### Full citation
United Nations Comtrade Database (2025); United Nations Comtrade Database (2023) – with minor processing by Our World in Data. “Plastic waste imports” [dataset]. United Nations Comtrade Database, “Comtrade Database” [original data].
Source: United Nations Comtrade Database (2025), United Nations Comtrade Database (2023) – with minor processing by Our World In Data

### What you should know about this data
* Data covers plastic waste classified under HS code 3915 ('waste, parings and scrap, of plastics') in UN Comtrade trade statistics. This includes waste from different polymer types such as polyethylene (PE), polystyrene (PS), and polyvinyl chloride (PVC).
* Data includes all transport methods: air, sea, road, rail, inland waterways, and cases where the transport mode was not specified.
* Data represents the total weight of plastic waste imported from other countries.
* This data may not capture all plastic waste trade. Some plastic waste is traded under other codes (such as HS 3825 for refuse-derived fuels), and discrepancies can exist between what exporting and importing countries report.
* Global plastic waste trade patterns shifted following China's 2018 import ban and the Basel Convention amendments that took effect in 2021, which require prior informed consent for most plastic waste shipments.

### Source

#### United Nations Comtrade Database – Comtrade Database
Retrieved on: 2025-09-25  
Retrieved from: https://comtradeplus.un.org/  


    