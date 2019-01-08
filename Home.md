Welcome to the tileserver-gl wiki!  
  
Notes:
imposm3 seems to handle up to 12 CPUs. It suggests 2x RAM for a given PBF file. This doesn't seem to be the case on the openmaptiles framework.
  

Planet PBF files: https://wiki.openstreetmap.org/wiki/Planet.osm

Tile builder will likely need 12 CPU, 96GB RAM, a 200GB SSD and roughly 6 hours.

At the generate-tiles step, pass UV_THREADPOOL_SIZE=[num CPU] as an environment variable.  
`docker-compose run -e UV_THREADPOOL_SIZE=10 generate-vectortiles` (for 10 CPUs)  
  
`generate-vectortiles` seems to be the rate-limiting step. An appropriate method might be to split the system into a database, some information loaders that get spun up and back down, and then a very large vector tile generator that burns through the job.  
