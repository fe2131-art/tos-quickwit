# Quickwit for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Quickwit](https://github.com/quickwit-oss/quickwit)
— a log and trace search engine with a web UI and an
Elasticsearch-compatible REST API — for TerraMaster
NAS devices running TOS 7.0+.

Single container; indexes and metadata stay in the
app folder (file-backed metastore), no external
database or object storage. There is no
authentication: anyone who can reach it can create
and delete indexes and ingest and search documents.
Only the REST/UI port is published; ingest is via
REST (OTLP/Jaeger/gRPC are not published). Packaged
from the official Docker Hub image,
`quickwit/quickwit:v0.9.3` (amd64 + arm64).

## License

Quickwit is released under the **Apache-2.0**
license; see `upstream-LICENSE.txt`.

## First run

WARNING: it serves plain HTTP and has no
authentication, so use it only on a trusted LAN and
never expose it to the internet. The first download
is about 103 MB.

## Package contents

The submitted package
(`quickwit-fe2131art.tar.gz`, one per architecture)
contains `config.ini`, `docker-compose.yml`,
`quickwit-fe2131art.lang` and
`quickwit-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
