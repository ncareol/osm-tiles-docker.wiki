# OSM Tiles: Import

## Initialize database

`initdb` will initialize postgres, create the database, add PostGIS and spatial-reference systems, create a required user and install server certificates:

```sh
$ docker-compose run osm initdb
```

## OSM-Data Import

**OpenStreetMap** data must be imported into the **Postgres** database.

### Download Latest OSM Data

- choose a mirror from <http://wiki.openstreetmap.org/wiki/Planet.osm>
  - *e.g.* <http://mirror2.shellbot.com/osm/>

- Download `planet-latest.osm.pbf` or `planet-latest.osm.bz2`

  - **PBF** format is recommended
    - smaller file size than `bzip`d **OSM** **XML** files (`.osm.bz2`)

  - Verify file integrity by calculating the `md5sum` and compare it w/ the value in the respective `.md5` value

```sh
$ curl -O http://mirror2.shellbot.com/osm/planet-latest.osm.pbf.md5
$ md5sum -c planet-latest.osm.pbf.md5
```

### Import Data

Importing OSM data is performed by the `import` command.

`OSM_IMPORT_CACHE`

<http://wiki.openstreetmap.org/wiki/Osm2pgsql#Parameters>

<https://github.com/openstreetmap/osm2pgsql/blob/master/options.cpp>

>        -C|--cache       Use up to this many MB for caching nodes (default: 800)\n\

```sh
$ docker-compose run osm import
```
