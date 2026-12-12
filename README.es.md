# Offlined Seafloor

[English](README.md) · **Español**

![Offlined Seafloor — el fondo del océano, sin conexión: el Pacífico occidental y el abismo Challenger](.github/social-preview.png)

**El relieve del fondo del océano, sin conexión.**
De **Álvaro C. Chulvi** · un proyecto de **[Offlined](https://www.offlined.org)**

Offlined Seafloor son los datos de **Mundo → Mares y Océanos → Explorar** en
[Offlined](https://www.offlined.org), la app que lleva Wikipedia, mapas e IA a tu ordenador sin internet.
Publica dos cosas:

- **`seafloor-gebco2026-z*.pmtiles`** (en [Releases](../../releases)): la altitud de todo el planeta,
  tierra y mar, de la cuadrícula **GEBCO 2026**, reproyectada a Web Mercator y guardada como teselas
  raster-dem [PMTiles](https://github.com/protomaps/PMTiles) (codificación Terrarium, WebP sin pérdida,
  512 px, metros enteros). Cualquier librería de mapas que lea altitud Terrarium (MapLibre GL, por
  ejemplo) puede pintarla como color por profundidad, sombreado o relieve 3D.
- **[`data/seafloor_features.json`](data/seafloor_features.json)**: los **5.311 relieves submarinos con
  nombre** del nomenclátor IHO-IOC GEBCO (fosas, dorsales, montes submarinos, cañones, cuencas…) con su
  geometría, su profundidad medida en la cuadrícula y, en 839 de ellos, su nombre y su artículo exacto
  de Wikipedia en 10 idiomas, desde Wikidata.

| Paquete | Zoom | Resolución en el ecuador | Tamaño |
|---|---|---|---:|
| Estándar | 0–6 | ~2,4 km por píxel | 668 MB |
| Detalle | 0–7 | ~1,2 km por píxel | 2,1 GB (2 trozos) |

> ⚠️ **No apto para navegar.** Los datos de GEBCO no deben usarse para la navegación ni para nada que
> tenga que ver con la seguridad en el mar.

## En Offlined

Offlined descarga el paquete de la última release (lee [`manifest.json`](manifest.json): archivos,
tamaños y MD5). Los paquetes de más de 2 GiB se publican en trozos y se unen al descargarlos. Si ya
tienes el archivo, elígelo con *Ya lo tengo: elegir archivo*.

## Regenerarlo

Los scripts de [`scripts/`](scripts) lo rehacen todo desde las fuentes originales (Python 3.11,
`pip install -r scripts/requirements.txt`, ~25 GB libres):

```bash
cd scripts && mkdir work
curl -o work/gebco_2026_webmerc.tif https://data.source.coop/giswqs/gebco-bathymetry/gebco_2026/gebco_2026_webmerc.tif
python build_z7.py          # GEBCO (EPSG:4326) → ráster Web Mercator en z7 (65536², 8,6 GB)
python build_tiles.py       # pirámide z6…z0 y teselas Terrarium en work/tiles
python pack.py work/seafloor-gebco2026-z6.pmtiles 6
python pack.py work/seafloor-gebco2026-z7.pmtiles 7
python fetch_gaz.py         # nomenclátor del servicio ArcGIS del IHO DCDB
python wd_match.py          # Wikidata: etiqueta inglesa exacta + coordenadas cercanas
python build_features.py    # → data/seafloor_features.json
python make_release.py gebco-2026 work/seafloor-gebco2026-z6.pmtiles:std work/seafloor-gebco2026-z7.pmtiles:hd
```

`make_release.py` parte los paquetes grandes, calcula los MD5 y escribe `manifest.json`; sube los archivos
de `work/release/` (con el manifest) a una release con el nombre del tag.

## Avisar de problemas

¿Algún problema con los paquetes, los nombres de los relieves submarinos o sus enlaces a Wikipedia?
[Abre un aviso](../../issues/new/choose) (issue) en GitHub.

## Créditos

Ver [NOTICE.md](NOTICE.md). Batimetría: *GEBCO Compilation Group (2026) GEBCO 2026 Grid*. Nombres:
*IHO-IOC GEBCO Gazetteer of Undersea Feature Names, www.gebco.net*. Offlined Seafloor no está avalado
por GEBCO, la OHI ni la COI.

## Parte del ecosistema Offlined

Offlined es una app de escritorio que se nutre de varios repositorios abiertos; la [página del ecosistema](https://www.offlined.org/es/ecosistema/) muestra cómo encajan.

- [Offlined](https://github.com/Aruvaro-Chulvi/OFFLINED) — la propia app de escritorio (README y avisos de problemas).
- [Offlined Addons](https://github.com/Aruvaro-Chulvi/OfflinedAddons) — addons y su SDK, para el menú **Addons** de la app.
- [Offlined Guided Tours](https://github.com/Aruvaro-Chulvi/OfflinedTours) — tours guiados para **Wiki Flight**.
- [Offlined Landmarks 3D](https://github.com/Aruvaro-Chulvi/OfflinedLandmarks3D) — monumentos en 3D para **Wiki Flight**.
- [Offlined Sea 3D Models](https://github.com/Aruvaro-Chulvi/OfflinedSea3DModels) — pecios y arrecifes en 3D para **Wiki Submarino**.
- [Offlined Sea Charts](https://github.com/Aruvaro-Chulvi/OfflinedSeaCharts) — faros, boyas y balizas de OpenStreetMap para **Mares y Océanos**.
- [Offlined Seafloor](https://github.com/Aruvaro-Chulvi/OfflinedSeafloor) (este repositorio) — relieve del fondo marino de GEBCO para **Mares y Océanos**.
- [WikiClassroom](https://github.com/Aruvaro-Chulvi/OfflinedWikiClassroom) — cursos escolares interactivos para **WikiAula**.
- [WikiTrees](https://github.com/Aruvaro-Chulvi/OfflinedWikiTrees) — árboles de temas de Wikipedia para **WikiÁrboles**.
- [offlined.org](https://www.offlined.org/) — la web: descargas, guías y novedades.
