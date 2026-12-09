# VictoriaMetrics for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)
— an open-source time-series database for monitoring
metrics, with a built-in web interface (vmui) and a
Prometheus-compatible query API — for TerraMaster NAS
devices running TOS 7.0+.

Single container, no external database. Packaged from
the official VictoriaMetrics container image,
`victoriametrics/victoria-metrics:v1.158.0`. Data lives
in the TOS data folder with 12-month retention.

## License

VictoriaMetrics is licensed under the **Apache License
2.0**; see `upstream-LICENSE.txt`.

## First run

Open the app from the TOS desktop to reach vmui.
There is no authentication and the connection is plain
HTTP, so anyone reaching the port can read and write
all metrics. Use it only on a trusted LAN, never
expose it to the internet.

## Package contents

The submitted package
(`victoriametrics-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `victoriametrics-fe2131art.lang`
and `victoriametrics-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both packages
deterministically; the resulting sha256 values match
the submitted release assets.

## Links

- VictoriaMetrics project:
  https://github.com/VictoriaMetrics/VictoriaMetrics
- TerraMaster developer portal:
  https://developer.terra-master.com
