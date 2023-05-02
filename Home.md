Welcome to the Bigdata-Spring2023-TeamHoWan wiki!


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
