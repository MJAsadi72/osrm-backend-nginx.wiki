# osrm-backend-nginx

This repo combining osrm-backend APIs with nginx based on docker
## Requirement

- docker
- docker-build
- docker-compose
- jq


## Quick Start

To deploy this project first download map file for example

```bash
  ./run.sh download -g "http://download.geofabrik.de/asia/iran-latest.osm.pbf"
```

after downloading map file run

```bash
  ./run.sh setup
```

for getting duration(secon) and distance(metre) between two points run

```bash
  ./run.sh get -s 51.42838,35.80697 -d 51.42088,35.68590
```
option "-s" is first point and "-d" means second point with format "<Longitude>,<Latitude>"


## Usage

```bash
Usage:
    run.sh setup -m <MAP> # setup project 
    run.sh start #start containers
    run.sh stop #stop containers
    run.sh destroy #stop and delete all containers
    run.sh download -g <URL> #download MAP file
    run.sh list #list all map files
    run.sh status #get status of containers
    run.sh get -s <FIRST_Longitude,FIRST_Latitude> -d <SECOND_Longitude,SECOND_Latitude> #get distance and duration between two point based on mode

```


### Manual

setup the project. option "-m" is optinal. default map is iran-latest.

```bash
  ./run.sh setup -m <MAP>

  #example
  ./run.sh setup -m iraq-latest
```

start all containers

```bash
  ./run.sh start 
```

stop all containers

```bash
  ./run.sh stop 
```

stop and delete all containers

```bash
  ./run.sh destroy
```

download MAP file

```bash
  ./run.sh download -g <URL> 
  
  #example
  ./run.sh download -g "http://download.geofabrik.de/asia/iraq-latest.osm.pbf"
```

list all map files

```bash
  ./run.sh list

  #output
  iran-latest
  iraq-latest
```
get status of containers

```bash
  ./run.sh status

  #output
  running
```

get distance and duration between two point based on mode. option "-s" is first point and "-d" means second point with format "<Longitude>,<Latitude>"

```bash
  ./run.sh get -s <FIRST_Longitude,FIRST_Latitude> -d <SECOND_Longitude,SECOND_Latitude>

  #output
  driving
  duration: 1055.5
  distance: 15175.7
  -----------------------
  walking
  duration: 10373.9
  distance: 14378.1
  -----------------------
  cycling
  duration: 3922.9
  distance: 15768.3
  -----------------------
```

## License

[BSD 2-Clause "Simplified" License](https://github.com/MJAsadi72/osrm-backend-nginx/blob/main/LICENSE)


## Support

For support, email fake@fake.com or join our Slack channel.

