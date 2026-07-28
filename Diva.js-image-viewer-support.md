Rodan uses [Diva.js](https://github.com/DDMAL/diva.js) to view page images (e.g. in the Pixel.js and Neon interactive jobs). In the Docker setup this is fully automated — you do **not** install or compile anything by hand:

- When an image resource is uploaded, Rodan's `create_diva` task (`rodan-main/code/rodan/jobs/core.py`) converts it to a tiled **JPEG2000** using **[Grok](https://github.com/GrokImageCompression/grok)** (`grk_compress`) and writes a `measurement.json` alongside `image.jp2`.
- The **[IIPImage server](https://github.com/ruven/iipsrv)** (the `iipsrv` container) serves those JP2s to the Diva viewer over the IIIF Image API, proxied by nginx at `/fcgi-bin/iipsrv.fcgi`.

Both the Grok encoder and the `iipsrv` image are built/pulled as part of the normal `make run` — there is nothing to compile or configure locally.

> **Historical note:** older Rodan builds used GraphicsMagick + **Kakadu** (a commercial JPEG2000 codec) and required compiling IIPImage from source against the Kakadu libraries. That is no longer the case — Rodan uses the open-source **Grok** encoder and ships `iipsrv` as a prebuilt image.
