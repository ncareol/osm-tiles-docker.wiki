# OSM Tiles: Render

Tile rendering is performed by the `render` command.

## Overwrite existing files?

Whether or not existing tiles are overwritten is determined by the setting of the `OSM_RENDER_FORCE` environment variable <sup>[1](#environment-variables)</sup>.

If you do not want to overwrite existing tiles, set `OSM_RENDER_FORCE` to `'false'`. If you have previously generated some tiles in this set and do not want to repeat their generation / duplicate prior effect, set `OSM_RENDER_FORCE=false`

From the image's [`help`](https://github.com/ncareol/osm-tiles-docker/blob/master/help.txt) documentation for the `import` command:

>  By default, the --force flag, 'render tiles even if they seem current' is passed to `render_list`. This can be disabled by setting the setting the `OSM_RENDER_FORCE` environment variable to false.

## Set Maximum Zoom Level

The `render` command will render tiles up to and including the zoom level set by the environment variable `OSM_MAX_ZOOM`.

## Render Tiles

### Prepare `/var/lib/mod_tile`

Ensure that the tile directory exists and has write permission for the **Docker** container's `www-data` user:

```sh
$ docker-compose run osm bash
docker # mkdir -p /var/lib/mod_tile/default
docker # chown www-data /var/lib/mod_tile/default
```

Exit the container's invocation of `bash` by pressing `ctrl-d`.

### Render

```sh
$ docker-compose run osm render
```

## Test tiles

Tiles can be demonstrated by serving an OpenLayers-based `index.html` that loads tiles that are served by Apache and `mod_tile` running in the Docker container.

```sh
$ docker-compose up osm
```

Then load port `8000` on the host on which this is running in a web browser, *e.g.* if this is running on your machine: open <http://localhost:8000>

If this is running on `hercules.eol.ucar.edu`, open: <http://hercules.eol.ucar.edu:8000>

<a name='environment-variables'>
## [1] Environment Variables
</a>

Environment variables are set under the `environment` key of [`docker-compose.yml`](prerequisites#configure-docker-compose); for further details re: managing environment variables w/ **Docker Compose**, see the [official documentation](https://docs.docker.com/compose/compose-file/#environment).

<hr/>

[&laquo; Previous: Import](import)
| [Home](Home)
| [Next: Deploy Tiles &raquo;](deploy)
