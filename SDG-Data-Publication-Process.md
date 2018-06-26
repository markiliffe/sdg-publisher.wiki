The purpose of this note is to illustrate UNSD’s workflows to publish SDG Indicators data from CSV files as spatial data layers on the UN SDG Data Hub in ArcGIS Online.
The UNSD workflow can be adapted to meet the specific needs and working environments of different organizations that participate in the Federated Information System for the SDGs initiative.

## Initial setup

1.	Create an ArcGIS Online organization and individual
2.	Create the following groups within the ArcGIS Online organization

a.	“Staging Open Data” Groups (one for each authorized data publisher in the organization) Used to collect data items that are ready to be reviewed by the organization’s curator before publishing

b.	 “Public Open Data” Group: Used by the organization’s curator to publish data items on the organization’s main Open Data Site

3.	Define a master source of metadata 
4.	Define an authoritative source of geometries (points or polygons) that represent geographic location of each record in the data set.  
5.	Define an authoritative source of statistical data on SDG indicators to be published.  

## Preparation of datasets for publication


Data for individual SDG indicator series are extracted, joined with their corresponding geometries, written into csv files (tabular format). 
The structure of these files is designed to facilitate the representation of the data in maps; therefore, each row represents one geographic feature, and all areas are included, regardless of whether they have data or not. 

## Publication 
1.	Cleanup the staging folder for Open Data
2.	Collect layer template information 
3.	Collect information describing the nested structure and content of the global SDG indicator framework (code, title, and description of each node on the goal > target > indicator > series hierarchy) 
4.	Collect the list of tags assigned to each series:
* Structural tags used to classify data items by Goal, Target, Indicator, Series, and Release
* Semantic tags used to classify data items by topic 
5.	Define renderer parameters for each item (i.e., data field to be mapped by default, color, max/min values, breaks, transparency, etc.)   
6.	Translate the names found in the Service Information into the alias names for publication (e.g., "latest_year" into "Latest Year", etc.).
7.	Using the ArcGIS REST API `analyze` endpoint, prepare the CSV files by returning information about fields as sample records.  
8.	Publish the CSV files
* If the csv file already exists, update and move to Open Data Folder 
* If it doesn't exist, publish as a new Item then move to the Open Data Folder
* Update the layer information with rendering parameters
9.	Build the metadata properties for the item card 

