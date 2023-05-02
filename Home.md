Welcome to the Bigdata-Spring2023-TeamHoWan wiki!
[TOC]

## Introduction

This application addresses the challenge of insufficient metadata in open datasets by profiling them and identifying their spatial attributes. We employ data profiling strategies to recognize and extract spatial information, including address, geographic coordinates, administrative divisions, postal information, and geometric objects. By converting these attributes into a unified format, we enhance the usability and availability of open data. Furthermore, it holds promising potential for future applications in both merchandising and research fields.



## Terminologies
  
Terminology | Abbreviation | Notes
-- | -- | --
Original Dataset | dataset | NA
Fuzzy Filter | fuzzy | NA
Column Parser | parser | Parser for each filtered column
Address | address | State City Street Borough, etc.
Zipcode | zip | Zip, Postal
Geometric Object | geo/geometry | Point, Polygon, etc.
Semantic Processor | SP | ChatGPT information extraction from datasets
Geocoding Concatenator | GeoConcat | Concat a standardized geo column to the dataset
Auctus datamart REST API | Auctus | Everything related to auctus


## Application Topology
  
```mermaid
flowchart TB
	db[(dataset)]
	dbnew[(parsed dataset)]
	dbfin[(profiled dataset)]
	fuzzy{Fuzzy Filter}
	sample{Sampling Filter}
	semen{Sementic Processor}
	long{Longitude Parser}
	lat{Latitude Parser}
	zip{Zipcode Parser}
	geo{Geo Parser}
	addr{Address Parser}
	stash[Stash]
	concat{Geocoding Concatenator}
	json[[Json Profile]]
	db==>fuzzy
	db-."pass descrintion and title to Sp".->semen
	subgraph "Spatial Profiler"
		fuzzy-->sample
		semen--"help parser clean data"-->long
		sample--"filtered as `longitude`"-->long
		sample--"filtered as `latitude`"-->lat
		sample--"filtered as `zipcode`"-->zip
		sample--"filtered as `geo`"-->geo
		sample--"filtered as `address`"-->addr
		sample--"filtered as nonspatial"-->stash
		long-->dbnew
		lat-->dbnew
		zip-->dbnew
		geo-->dbnew
		addr-->dbnew
		dbnew-->concat
		
	end
	concat=="add profiled column"==>dbfin
	concat.->json
	
```
