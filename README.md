# Offlined Seafloor

**English** · [Español](README.es.md)

![Offlined Seafloor — the ocean floor, offline: the western Pacific and the Challenger Deep](.github/social-preview.png)

**The relief of the ocean floor, offline.**
By **Álvaro C. Chulvi** · a project of **[Offlined](https://www.offlined.org)**

Offlined Seafloor is the data behind **World → Seas & Oceans → Explore** in
[Offlined](https://www.offlined.org), the app that brings Wikipedia, maps and AI to your computer without
internet. It publishes two things:

- **`seafloor-gebco2026-z*.pmtiles`** (in [Releases](../../releases)): the elevation of the whole planet,
  land and sea, from the **GEBCO 2026 Grid**, reprojected to Web Mercator and stored as
  [PMTiles](https://github.com/protomaps/PMTiles) raster-dem tiles (Terrarium encoding, lossless WebP,
  512 px, whole metres). Any map library that reads Terrarium elevation (MapLibre GL, for example) can
  draw it as depth colours, hillshade or 3D terrain.
- **[`data/seafloor_features.json`](data/seafloor_features.json)**: the **5,311 named undersea features**
  of the IHO-IOC GEBCO Gazetteer (trenches, ridges, seamounts, canyons, basins…) with their geometry,
  their depth measured on the grid and, for 839 of them, their name and exact Wikipedia article in
  10 languages from Wikidata.

| Package | Zoom | Resolution at the equator | Size |
|---|---|---|---:|
| Standard | 0–6 | ~2.4 km per pixel | 668 MB |
| Detailed | 0–7 | ~1.2 km per pixel | 2.1 GB (2 parts) |

> ⚠️ **Not for navigation.** GEBCO data must not be used for navigation or for any purpose involving
> safety at sea.

## In Offlined

Offlined downloads the package from the latest release (it reads [`manifest.json`](manifest.json):
files, sizes and MD5). Packages larger than 2 GiB are published in parts and joined after download.
If you already have the file, choose it with *I already have it: choose file*.

## Rebuild it

The scripts in [`scripts/`](scripts) rebuild everything from the original sources (Python 3.11,
`pip install -r scripts/requirements.txt`, ~25 GB free):

```bash
cd scripts && mkdir work
curl -o work/gebco_2026_webmerc.tif https://data.source.coop/giswqs/gebco-bathymetry/gebco_2026/gebco_2026_webmerc.tif
python build_z7.py          # GEBCO (EPSG:4326) → Web Mercator raster at z7 (65536², 8.6 GB)
python build_tiles.py       # pyramid z6…z0 and Terrarium tiles in work/tiles
python pack.py work/seafloor-gebco2026-z6.pmtiles 6
python pack.py work/seafloor-gebco2026-z7.pmtiles 7
python fetch_gaz.py         # gazetteer from the IHO DCDB ArcGIS service
python wd_match.py          # Wikidata: exact English label + nearby coordinates
python build_features.py    # → data/seafloor_features.json
python make_release.py gebco-2026 work/seafloor-gebco2026-z6.pmtiles:std work/seafloor-gebco2026-z7.pmtiles:hd
```

`make_release.py` splits large packages, computes the MD5s and writes `manifest.json`; upload the files
of `work/release/` (manifest included) to a release named after the tag.

## Reporting problems

Found a problem with the packages, the undersea feature names or their Wikipedia links?
[Open an issue](../../issues/new/choose) on GitHub.

## Credits

See [NOTICE.md](NOTICE.md). Bathymetry: *GEBCO Compilation Group (2026) GEBCO 2026 Grid*.
Names: *IHO-IOC GEBCO Gazetteer of Undersea Feature Names, www.gebco.net*. Offlined Seafloor is not
endorsed by GEBCO, the IHO or the IOC.

## Part of the Offlined ecosystem

Offlined is a desktop app fed by several open repositories; the [ecosystem page](https://www.offlined.org/en/ecosystem/) shows how they fit together.

- [Offlined](https://github.com/Aruvaro-Chulvi/OFFLINED) — the desktop app itself (README and issues).
- [Offlined Addons](https://github.com/Aruvaro-Chulvi/OfflinedAddons) — add-ons and their SDK, for the app's **Addons** menu.
- [Offlined Guided Tours](https://github.com/Aruvaro-Chulvi/OfflinedTours) — guided tours for **Wiki Flight**.
- [Offlined Landmarks 3D](https://github.com/Aruvaro-Chulvi/OfflinedLandmarks3D) — 3D landmarks for **Wiki Flight**.
- [Offlined Sea 3D Models](https://github.com/Aruvaro-Chulvi/OfflinedSea3DModels) — 3D shipwrecks and reefs for **Wiki Submarine**.
- [Offlined Sea Charts](https://github.com/Aruvaro-Chulvi/OfflinedSeaCharts) — OpenStreetMap lighthouses, buoys and beacons for **Seas and Oceans**.
- [Offlined Seafloor](https://github.com/Aruvaro-Chulvi/OfflinedSeafloor) (this repository) — GEBCO seafloor relief for **Seas and Oceans**.
- [WikiClassroom](https://github.com/Aruvaro-Chulvi/OfflinedWikiClassroom) — interactive school courses for **WikiClassroom** (*WikiAula* in the Spanish app).
- [WikiTrees](https://github.com/Aruvaro-Chulvi/OfflinedWikiTrees) — Wikipedia topic trees for **WikiTrees** (*WikiÁrboles* in the Spanish app).
- [offlined.org](https://www.offlined.org/) — the website: downloads, guides and news.
