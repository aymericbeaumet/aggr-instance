---
title: 5.4M Solar Panels
link: https://tech.marksblogg.com/american-solar-farms-v3.html
source: hnrss-org
published: 2026-12-29T20:13:52Z
updated: 2026-12-29T20:13:52Z
first_seen: 2026-12-30T07:07:45.574221954Z
authors:
- marklit
content: extracted
html: 2026-12-29-5-4m-solar-panels.html
remote_preview:
  url: https://tech.marksblogg.com/theme/images/gmseusv2/qgis-bin_Wuvc6OOrUC.jpg
  alt: US Solar Farms
---

In April, I [reviewed](https://tech.marksblogg.com/american-solar-farms-v2.html) the Ground-Mounted Solar Energy in the United States (GM-SEUS) dataset. This dataset attempted to outline the majority of solar farm arrays and panels across the continental US. Version 2 of this dataset contained 3.4M panels.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv2/qgis-bin_Wuvc6OOrUC.jpg)](https://tech.marksblogg.com/theme/images/gmseusv2/qgis-bin_Wuvc6OOrUC.jpg)

Today, version 3 of this dataset was [released](https://zenodo.org/records/25738720) and now contains more than 5.4M panels. In addition to the panels and arrays being refreshed, there are new projects and inverters datasets.

In this post, I'll review version 3 of the GM-SEUS dataset.

## My Workstation

I'm using a 5.7 GHz AMD Ryzen 9 9950X CPU. It has 16 cores and 32 threads and 1.2 MB of L1, 16 MB of L2 and 64 MB of L3 cache. It has a liquid cooler attached and is housed in a spacious, full-sized Cooler Master HAF 700 computer case.

The system has 96 GB of DDR5 RAM clocked at 4,800 MT/s and a 5th-generation, Crucial T700 4 TB NVMe M.2 SSD which can read at speeds up to 12,400 MB/s. There is a heatsink on the SSD to help keep its temperature down. This is my system's C drive.

The system is powered by a 1,200-watt, fully modular Corsair Power Supply and is sat on an ASRock X870E Nova 90 Motherboard.

I'm running Ubuntu 24 LTS via Microsoft's Ubuntu for Windows on Windows 11 Pro. In case you're wondering why I don't run a Linux-based desktop as my primary work environment, I'm still using an Nvidia GTX 1080 GPU which has better driver support on Windows and ArcGIS Pro only supports Windows natively.

## Installing Prerequisites

I'll use GDAL 3.9.3 to help analyse the data in this post.

```
$ sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable
$ sudo apt update
$ sudo apt install \
    gdal-bin
```

I'll use DuckDB, along with its [H3](https://github.com/isaacbrodsky/h3-duckdb), [JSON](https://duckdb.org/docs/extensions/json), [Lindel](https://community-extensions.duckdb.org/extensions/lindel.html), [Parquet](https://duckdb.org/docs/data/parquet/overview) and [Spatial](https://duckdb.org/docs/extensions/spatial.html) extensions in this post.

```
$ cd ~
$ wget -c https://github.com/duckdb/duckdb/releases/download/v1.5.4/duckdb_cli-linux-amd64.zip
$ unzip -j duckdb_cli-linux-amd64.zip
$ chmod +x duckdb
$ ~/duckdb
```

```
INSTALL h3 FROM community;
INSTALL lindel FROM community;
INSTALL json;
INSTALL parquet;
INSTALL spatial;
```

I'll set up DuckDB to load every installed extension each time it launches.

```
$ vi ~/.duckdbrc
```

```
.timer on
.width 180
LOAD h3;
LOAD lindel;
LOAD json;
LOAD parquet;
LOAD spatial;
```

The maps in this post were rendered with [QGIS](https://www.qgis.org/en/site/forusers/download.html) version 4.2.3. QGIS is a desktop application that runs on Windows, macOS and Linux. The application has grown in popularity in recent years and has ~22M application launches from users all around the world each month.

I used QGIS' [HCMGIS](https://plugins.qgis.org/plugins/HCMGIS/) plug-in to add basemaps from Esri to this post.

## Analysis-Ready Datasets

The following will download a 1.8 GB ZIP file. I'll extract the GeoPackage (GPKG) files from it.

```
$ wget -O GMSEUS_v3.zip \
    'https://zenodo.org/records/25738720/files/GMSEUS.zip?download=1'
$ unzip -j GMSEUS_v3.zip "*.gpkg"
```

These are the GPKG files within the ZIP file.

```
$ du -h *.gpkg
```

```
35M     GMSEUS_Arrays_v3_0.gpkg
144K    GMSEUS_CommissionErrorArrays_v3_0.gpkg
1.4M    GMSEUS_Inverters_v3_0.gpkg
44M     GMSEUS_NAIP_Arrays_v3_0.gpkg
1.4G    GMSEUS_NAIP_PanelRows_v3_0.gpkg
2.0G    GMSEUS_PanelRows_v3_0.gpkg
20M     GMSEUS_Projects_v3_0.gpkg
6.4M    GMSEUS_RooftopArrays_v3_0.gpkg
```

The following is the projection used by the GPKG files in this dataset.

```
$ gdalsrsinfo \
    -o proj4 \
    GMSEUS_RooftopArrays_v3_0.gpkg
```

```
+proj=aea +lat_0=23 +lon_0=-96 +lat_1=29.5 +lat_2=45.5 +x_0=0 +y_0=0 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs
```

## Rooftop Arrays

The following will convert the rooftop arrays dataset into Parquet.

```
$ ~/duckdb
```

```
COPY (
   SELECT   *,
            bbox: {'xmin': ST_XMIN(ST_EXTENT(geometry)),
                   'ymin': ST_YMIN(ST_EXTENT(geometry)),
                   'xmax': ST_XMAX(ST_EXTENT(geometry)),
                   'ymax': ST_YMAX(ST_EXTENT(geometry))},
   FROM     (
       SELECT fid,
              geometry: ST_FLIPCOORDINATES(
                  ST_TRANSFORM(
                      geom,
                      '+proj=aea +lat_0=23 +lon_0=-96 +lat_1=29.5 +lat_2=45.5 +x_0=0 +y_0=0 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs',
                      'EPSG:4326'))
       FROM ST_READ('GMSEUS_RooftopArrays_v3_0.gpkg')
   )
   ORDER BY HILBERT_ENCODE([ST_Y(ST_CENTROID(geometry)),
                            ST_X(ST_CENTROID(geometry))]::double[2])
) TO 'GMSEUS_RooftopArrays_v3_0.parquet' (
   FORMAT            'PARQUET',
   CODEC             'ZSTD',
   COMPRESSION_LEVEL 22,
   ROW_GROUP_SIZE    15000);
```

There are 6,688 records in this dataset.

```
SELECT COUNT(*)
FROM   'GMSEUS_RooftopArrays_v3_0.parquet';
```

```
6,688
```

The only two columns in this dataset are the geometry and a numeric identifier column.

My understanding is that these records are used to exclude rooftops from being inferred in the ML-derived datasets. Below are some of the polygons in Los Angeles.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_qd8R62N4GY.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_qd8R62N4GY.jpg)

This is their coverage across the continental US.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_40ruMv6O43.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_40ruMv6O43.jpg)

## Projects

The following will convert the projects dataset into Parquet.

```
$ ~/duckdb
```

```
COPY (
   SELECT   *,
            bbox: {'xmin': ST_XMIN(ST_EXTENT(geometry)),
                   'ymin': ST_YMIN(ST_EXTENT(geometry)),
                   'xmax': ST_XMAX(ST_EXTENT(geometry)),
                   'ymax': ST_YMAX(ST_EXTENT(geometry))}
   FROM     (
       SELECT * EXCLUDE(avgAzimuth,
                        avgLength,
                        avgSpace,
                        avgWidth,
                        effInit,
                        storMW,
                        storMWh,
                        tilt,
                        tiltEst,
                        numMod,
                        storInstYr,
                        geom),
              avgAzimuth: IF(avgAzimuth::TEXT='-9999.0', NULL, avgAzimuth::DOUBLE),
              avgLength:  IF(avgLength::TEXT='-9999.0', NULL, avgLength::DOUBLE),
              avgSpace:   IF(avgSpace::TEXT='-9999.0', NULL, avgSpace::DOUBLE),
              avgWidth:   IF(avgWidth::TEXT='-9999.0', NULL, avgWidth::DOUBLE),
              effInit:    IF(effInit::TEXT='-9999.0', NULL, effInit::DOUBLE),
              storMW:     IF(storMW::TEXT='-9999.0', NULL, storMW::DOUBLE),
              storMWh:    IF(storMWh::TEXT='-9999.0', NULL, storMWh::DOUBLE),
              tilt:       IF(tilt::TEXT='-9999.0', NULL, tilt::DOUBLE),
              tiltEst:    IF(tiltEst::TEXT='-9999.0', NULL, tiltEst::DOUBLE),
              numMod:     CASE WHEN numMod::INT = -9999 THEN NULL ELSE numMod END,
              storInstYr: IF(storInstYr::TEXT='-9999.0', NULL, storInstYr::INT),
              geometry:   ST_FLIPCOORDINATES(
                            ST_TRANSFORM(
                                geom,
                                '+proj=aea +lat_0=23 +lon_0=-96 +lat_1=29.5 +lat_2=45.5 +x_0=0 +y_0=0 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs',
                                'EPSG:4326'))
       FROM ST_READ('GMSEUS_Projects_v3_0.gpkg')
   )
   ORDER BY HILBERT_ENCODE([ST_Y(ST_CENTROID(geometry)),
                            ST_X(ST_CENTROID(geometry))]::double[2])
) TO 'GMSEUS_Projects_v3_0.parquet' (
   FORMAT            'PARQUET',
   CODEC             'ZSTD',
   COMPRESSION_LEVEL 22,
   ROW_GROUP_SIZE    15000);
```

There are 20,565 records in this dataset.

```
SELECT COUNT(*)
FROM   'GMSEUS_Projects_v3_0.parquet';
```

```
20,565
```

Below is a breakdown of unique values and NULL coverage across each column.

```
SELECT   column_name,
         column_type[:10],
         null_percentage,
         approx_unique,
         min[:20],
         max[:20]
FROM     (SUMMARIZE
          FROM 'GMSEUS_Projects_v3_0.parquet')
WHERE    approx_unique > 1
AND      column_name != 'geometry'
AND      column_name != 'bbox'
ORDER BY LOWER(column_name);
```

```
┌─────────────┬──────────────────┬─────────────────┬───────────────┬──────────────────────┬─────────────────────┐
│ column_name │ column_type[:10] │ null_percentage │ approx_unique │       min[:20]       │      max[:20]       │
│   varchar   │     varchar      │  decimal(9,2)   │     int64     │       varchar        │       varchar       │
├─────────────┼──────────────────┼─────────────────┼───────────────┼──────────────────────┼─────────────────────┤
│ arrayArea   │ INTEGER          │            0.00 │         14900 │ 30                   │ 20333350            │
│ avgAzimuth  │ DOUBLE           │           25.52 │          4295 │ 90.74                │ 269.58              │
│ avgLength   │ DOUBLE           │           25.52 │         11991 │ 4.02                 │ 390.755             │
│ avgSpace    │ DOUBLE           │           27.71 │          3522 │ 0.02                 │ 18.31               │
│ avgWidth    │ DOUBLE           │           25.52 │          3642 │ 0.6                  │ 83.13               │
│ capMWAC     │ DOUBLE           │            0.00 │          4397 │ 0.003                │ 1594.85             │
│ capMWACest  │ DOUBLE           │            0.00 │          7737 │ 0.003                │ 1594.85             │
│ capMWDC     │ DOUBLE           │            0.00 │          4945 │ 0.003                │ 2058.806            │
│ capMWDCest  │ DOUBLE           │            0.00 │          8433 │ 0.004                │ 2058.806            │
│ COUNTYFP    │ VARCHAR          │            0.00 │           251 │ 001                  │ 840                 │
│ effInit     │ DOUBLE           │            0.06 │            12 │ 0.1                  │ 0.21                │
│ fid         │ BIGINT           │            0.00 │         19646 │ 1                    │ 20565               │
│ GCR1        │ DOUBLE           │            0.00 │         17645 │ 0.00963725           │ 1.2369103139013453  │
│ GCR2        │ DOUBLE           │            0.00 │          9860 │ 0.1007               │ 0.9973              │
│ grndCvr     │ VARCHAR          │            0.00 │             3 │ impervious           │ vegetation          │
│ instYr      │ BIGINT           │            0.00 │            26 │ 1985                 │ 2026                │
│ latitude    │ DOUBLE           │            0.00 │         20037 │ 25.459615            │ 48.998991           │
│ longitude   │ DOUBLE           │            0.00 │         24847 │ -124.435093          │ -67.15071           │
│ modConfig   │ VARCHAR          │            0.00 │             4 │ 1P                   │ unknown             │
│ modType     │ VARCHAR          │            0.00 │             7 │ a-si                 │ thin-film-other     │
│ mount       │ VARCHAR          │            0.00 │             9 │ dual_axis            │ unknown             │
│ name        │ VARCHAR          │           68.69 │          5845 │ (3K) 59 Hetcheltown  │ Zumbro Solar Garden │
│ nativeID    │ VARCHAR          │            0.00 │         18682 │ 1                    │ unknown             │
│ numArray    │ BIGINT           │            0.00 │            54 │ 1                    │ 126                 │
│ numInvert   │ INTEGER          │            0.00 │            68 │ 0                    │ 270                 │
│ numMod      │ INTEGER          │            0.06 │          9670 │ 12                   │ 7916841             │
│ numRow      │ INTEGER          │            0.00 │          1756 │ 0                    │ 81222               │
│ projArea    │ INTEGER          │            0.00 │         12444 │ 113                  │ 20333351            │
│ projectID   │ INTEGER          │            0.00 │         19646 │ 1                    │ 20565               │
│ Source      │ VARCHAR          │            0.00 │            16 │ CCVPV                │ digMeta_v2_1        │
│ sourceConf  │ VARCHAR          │            0.00 │             3 │ high                 │ medium              │
│ STATEFP     │ VARCHAR          │            0.00 │            49 │ 01                   │ 56                  │
│ storage     │ VARCHAR          │            0.00 │             2 │ Unknown              │ Yes                 │
│ storInstYr  │ INTEGER          │           98.94 │            13 │ 2013                 │ 2025                │
│ storMW      │ DOUBLE           │           98.94 │            83 │ 1.0                  │ 500.0               │
│ storMWh     │ DOUBLE           │           98.94 │           133 │ 0.25                 │ 2000.0              │
│ storTech    │ VARCHAR          │           98.50 │            10 │ Battery              │ Zinc                │
│ tilt        │ DOUBLE           │           50.15 │           123 │ 0.0                  │ 80.0                │
│ tiltEst     │ DOUBLE           │           50.15 │            52 │ 24.999999999999996   │ 42.0                │
│ totRowArea  │ INTEGER          │            0.00 │         17638 │ 30                   │ 9995523             │
└─────────────┴──────────────────┴─────────────────┴───────────────┴──────────────────────┴─────────────────────┘
```

This is their coverage across the continental US.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_xtsa4qhqC5.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_xtsa4qhqC5.jpg)

This is an example record in Southern Nevada.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_KhPVibhudP.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_KhPVibhudP.jpg)

These are the source counts.

```
SELECT   Source,
         COUNT(*)
FROM     'GMSEUS_Projects_v3_0.parquet'
GROUP BY 1
ORDER BY 1;
```

```
┌────────────────────────────┬──────────────┐
│           Source           │ count_star() │
│          varchar           │    int64     │
├────────────────────────────┼──────────────┤
│ CCVPV                      │          197 │
│ CCVPV_metaGeoref_v2_1      │            1 │
│ CECSFC                     │         2102 │
│ CWSD                       │           81 │
│ CWSD_metaGeoref_v2_1       │            2 │
│ GMSEUSdigArraysPanels_v3_0 │         1292 │
│ GRW                        │          698 │
│ OSM                        │         5857 │
│ OSM_digMetaGeoref_v2_1     │            2 │
│ OSM_metaGeoref_v2_1        │           62 │
│ SATLAS                     │         1625 │
│ TZSAM                      │         2695 │
│ TZSAM_digMetaGeoref_v2_1   │            4 │
│ TZSAM_metaGeoref_v2_1      │            5 │
│ USPVDB                     │         5918 │
│ WestUS                     │            4 │
│ digMeta_v2_1               │           20 │
└────────────────────────────┴──────────────┘
```

These are the most common sources for any one hexagon.

```
COPY (
    SELECT geom: H3_CELL_TO_BOUNDARY_WKT(h3_4)::GEOMETRY,
           Source
    FROM   (
        FROM     (
            SELECT *,
                   ROW_NUMBER() OVER (PARTITION BY h3_4
                                      ORDER BY     num_recs DESC) AS rn
            FROM   (
                        SELECT num_recs: COUNT(*),
                               Source,
                               h3_4: H3_LATLNG_TO_CELL(
                                        ST_Y(centroid),
                                        ST_X(centroid),
                                        4)
                        FROM (
                            SELECT Source,
                                   centroid: ST_CENTROID(geometry)
                            FROM   'GMSEUS_Projects_v3_0.parquet'
                        )
                        GROUP BY 2, 3
                )
        )
        WHERE    rn = 1
        ORDER BY num_recs DESC
    )
    WHERE  ST_XMIN(H3_CELL_TO_BOUNDARY_WKT(h3_4)::geometry) BETWEEN -179 AND 179
    AND    ST_XMAX(H3_CELL_TO_BOUNDARY_WKT(h3_4)::geometry) BETWEEN -179 AND 179
) TO 'projects.sources.h3_4_stats.parquet' (
    FORMAT 'PARQUET',
    CODEC  'ZSTD',
    COMPRESSION_LEVEL 22,
    ROW_GROUP_SIZE 15000);
```

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_2zdemXVaZB.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_2zdemXVaZB.jpg)

## Panel Rows

The following will convert the panel rows dataset into Parquet.

```
$ ~/duckdb
```

```
COPY (
   SELECT   *,
            bbox: {'xmin': ST_XMIN(ST_EXTENT(geometry)),
                   'ymin': ST_YMIN(ST_EXTENT(geometry)),
                   'xmax': ST_XMAX(ST_EXTENT(geometry)),
                   'ymax': ST_YMAX(ST_EXTENT(geometry))}
   FROM (
       SELECT * EXCLUDE(geom, rowSpace),
              rowSpace: IF(rowSpace::TEXT='-9999.0', NULL, rowSpace::DOUBLE),
              geometry: ST_FLIPCOORDINATES(
                          ST_TRANSFORM(
                              geom,
                              '+proj=aea +lat_0=23 +lon_0=-96 +lat_1=29.5 +lat_2=45.5 +x_0=0 +y_0=0 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs',
                              'EPSG:4326'))
       FROM ST_READ('GMSEUS_PanelRows_v3_0.gpkg')
   )
   ORDER BY HILBERT_ENCODE([ST_Y(ST_CENTROID(geometry)),
                            ST_X(ST_CENTROID(geometry))]::double[2])
) TO 'GMSEUS_PanelRows_v3_0.parquet' (
   FORMAT            'PARQUET',
   CODEC             'ZSTD',
   COMPRESSION_LEVEL 22,
   ROW_GROUP_SIZE    15000);
```

There are 5,419,174 records in this dataset.

```
SELECT COUNT(*)
FROM   'GMSEUS_PanelRows_v3_0.parquet';
```

```
5,419,174
```

Below is a breakdown of unique values and NULL coverage across each column.

```
SELECT   column_name,
         column_type[:10],
         null_percentage,
         approx_unique,
         min[:20],
         max[:20]
FROM     (SUMMARIZE
          FROM 'GMSEUS_PanelRows_v3_0.parquet')
WHERE    approx_unique > 1
AND      column_name != 'geometry'
AND      column_name != 'bbox'
ORDER BY LOWER(column_name);
```

```
┌─────────────┬─────────────────┬─────────────────┬───────────────┬───────────┬─────────────┐
│ column_name │ column_type[:8] │ null_percentage │ approx_unique │ min[:20]  │  max[:20]   │
│   varchar   │     varchar     │  decimal(9,2)   │     int64     │  varchar  │   varchar   │
├─────────────┼─────────────────┼─────────────────┼───────────────┼───────────┼─────────────┤
│ arrayID     │ BIGINT          │            0.00 │         27536 │ 1         │ 33253       │
│ fid         │ BIGINT          │            0.00 │       5290214 │ 1         │ 5419174     │
│ panelID     │ INTEGER         │            0.00 │       5290214 │ 1         │ 5419174     │
│ rowArea     │ DOUBLE          │            0.00 │        104763 │ 15.01     │ 9982.68     │
│ rowAzimuth  │ DOUBLE          │            0.00 │         16047 │ 90.0      │ 270.0       │
│ rowLength   │ DOUBLE          │            0.00 │         32533 │ 3.96      │ 737.38      │
│ rowMount    │ VARCHAR         │            0.00 │             3 │ dual_axis │ single_axis │
│ rowSpace    │ DOUBLE          │            0.20 │          1823 │ 0.01      │ 19.99       │
│ rowWidth    │ DOUBLE          │            0.00 │          2258 │ 0.5       │ 136.45      │
│ Source      │ VARCHAR         │            0.00 │             9 │ CCVPV     │ PanelSeg    │
└─────────────┴─────────────────┴─────────────────┴───────────────┴───────────┴─────────────┘
```

This is their coverage across the continental US.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_TSVKq71ITT.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_TSVKq71ITT.jpg)

I've coloured these in Southern California by their azimuth.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_oRdoX8IYKN.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_oRdoX8IYKN.jpg)

The above image highlights that not all rows have been picked up by this dataset. I've noticed that even when a row has been picked up, it might not have its entire length highlighted. Some panel rows have been split across two records.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_KLtAdSNx7V.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_KLtAdSNx7V.jpg)

The azimuth values are all between 90 and 270.

```
$ ~/duckdb
```

```
SELECT   azimuth_bin: ROUND(ROUND(rowAzimuth)::INT / 10) * 10,
         COUNT(*)
FROM     'GMSEUS_PanelRows_v3_0.parquet'
GROUP BY 1
ORDER BY 1;
```

```
┌─────────────┬──────────────┐
│ azimuth_bin │ count_star() │
│   double    │    int64     │
├─────────────┼──────────────┤
│        90.0 │       943499 │
│       100.0 │      2086230 │
│       110.0 │       203615 │
│       120.0 │         2574 │
│       130.0 │         3461 │
│       140.0 │        14746 │
│       150.0 │         6318 │
│       160.0 │        19808 │
│       170.0 │       212699 │
│       180.0 │        50107 │
│       190.0 │       182179 │
│       200.0 │        29112 │
│       210.0 │        27321 │
│       220.0 │         4873 │
│       230.0 │         5315 │
│       240.0 │         7339 │
│       250.0 │        13370 │
│       260.0 │      1099566 │
│       270.0 │       507042 │
└─────────────┴──────────────┘
```

These are the most common azimuth bins for any one hexagon.

```
COPY (
    SELECT geom: H3_CELL_TO_BOUNDARY_WKT(h3_4)::GEOMETRY,
           azimuth_bin
    FROM   (
        FROM     (
            SELECT *,
                   ROW_NUMBER() OVER (PARTITION BY h3_4
                                      ORDER BY     num_recs DESC) AS rn
            FROM   (
                        SELECT num_recs: COUNT(*),
                               azimuth_bin,
                               h3_4: H3_LATLNG_TO_CELL(
                                        ST_Y(centroid),
                                        ST_X(centroid),
                                        4)
                        FROM (
                            SELECT azimuth_bin: ROUND(ROUND(rowAzimuth)::INT / 10) * 10,
                                   centroid: ST_CENTROID(geometry)
                            FROM   'GMSEUS_PanelRows_v3_0.parquet'
                        )
                        GROUP BY 2, 3
                )
        )
        WHERE    rn = 1
        ORDER BY num_recs DESC
    )
    WHERE  ST_XMIN(H3_CELL_TO_BOUNDARY_WKT(h3_4)::geometry) BETWEEN -179 AND 179
    AND    ST_XMAX(H3_CELL_TO_BOUNDARY_WKT(h3_4)::geometry) BETWEEN -179 AND 179
) TO 'azimuth_bin.h3_4_stats.parquet' (
    FORMAT 'PARQUET',
    CODEC  'ZSTD',
    COMPRESSION_LEVEL 22,
    ROW_GROUP_SIZE 15000);
```

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_Y8u1gNY3iw.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_Y8u1gNY3iw.jpg)

These are the source counts.

```
SELECT   Source,
         COUNT(*)
FROM     'GMSEUS_PanelRows_v3_0.parquet'
GROUP BY 1
ORDER BY 1;
```

```
┌───────────────────────────┬──────────────┐
│          Source           │ count_star() │
│          varchar          │    int64     │
├───────────────────────────┼──────────────┤
│ CCVPV                     │       202347 │
│ GMSEUS_NAIP_v1_0          │        36397 │
│ GMSEUS_NAIP_v2_0          │       430469 │
│ GMSEUS_NAIP_v3_0          │      3083007 │
│ GMSEUSv2_0_newlyDigPanels │        23034 │
│ GMSEUSv3_0_newlyDigPanels │         6231 │
│ OSM                       │      1424372 │
│ PanelSeg                  │       213317 │
└───────────────────────────┴──────────────┘
```

These are the most common sources for any one hexagon.

```
COPY (
    SELECT geom: H3_CELL_TO_BOUNDARY_WKT(h3_4)::GEOMETRY,
           Source
    FROM   (
        FROM     (
            SELECT *,
                   ROW_NUMBER() OVER (PARTITION BY h3_4
                                      ORDER BY     num_recs DESC) AS rn
            FROM   (
                        SELECT num_recs: COUNT(*),
                               Source,
                               h3_4: H3_LATLNG_TO_CELL(
                                        ST_Y(centroid),
                                        ST_X(centroid),
                                        4)
                        FROM (
                            SELECT Source,
                                   centroid: ST_CENTROID(geometry)
                            FROM   'GMSEUS_PanelRows_v3_0.parquet'
                        )
                        GROUP BY 2, 3
                )
        )
        WHERE    rn = 1
        ORDER BY num_recs DESC
    )
    WHERE  ST_XMIN(H3_CELL_TO_BOUNDARY_WKT(h3_4)::geometry) BETWEEN -179 AND 179
    AND    ST_XMAX(H3_CELL_TO_BOUNDARY_WKT(h3_4)::geometry) BETWEEN -179 AND 179
) TO 'sources.h3_4_stats.parquet' (
    FORMAT 'PARQUET',
    CODEC  'ZSTD',
    COMPRESSION_LEVEL 22,
    ROW_GROUP_SIZE 15000);
```

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_CmkPTvQx81.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_CmkPTvQx81.jpg)

## Inverters

The following will convert the inverters dataset into Parquet.

```
$ ~/duckdb
```

```
COPY (
   SELECT   *,
            bbox: {'xmin': ST_XMIN(ST_EXTENT(geometry)),
                   'ymin': ST_YMIN(ST_EXTENT(geometry)),
                   'xmax': ST_XMAX(ST_EXTENT(geometry)),
                   'ymax': ST_YMAX(ST_EXTENT(geometry))}
   FROM (
       SELECT * EXCLUDE(geom),
              geometry: ST_FLIPCOORDINATES(
                          ST_TRANSFORM(
                              geom,
                              '+proj=aea +lat_0=23 +lon_0=-96 +lat_1=29.5 +lat_2=45.5 +x_0=0 +y_0=0 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs',
                              'EPSG:4326'))
       FROM ST_READ('GMSEUS_Inverters_v3_0.gpkg')
   )
   ORDER BY HILBERT_ENCODE([ST_Y(ST_CENTROID(geometry)),
                            ST_X(ST_CENTROID(geometry))]::double[2])
) TO 'GMSEUS_Inverters_v3_0.parquet' (
   FORMAT            'PARQUET',
   CODEC             'ZSTD',
   COMPRESSION_LEVEL 22,
   ROW_GROUP_SIZE    15000);
```

There are 11,223 records in this dataset.

```
SELECT COUNT(*)
FROM   'GMSEUS_Inverters_v3_0.parquet';
```

```
11,223
```

Below is a breakdown of unique values and NULL coverage across each column.

```
SELECT   column_name,
         column_type[:10],
         null_percentage,
         approx_unique,
         min[:20],
         max[:20]
FROM     (SUMMARIZE
          FROM 'GMSEUS_Inverters_v3_0.parquet')
WHERE    approx_unique > 1
AND      column_name != 'geometry'
AND      column_name != 'bbox'
ORDER BY LOWER(column_name);
```

```
┌─────────────┬─────────────────┬─────────────────┬───────────────┬──────────────────────┬──────────┐
│ column_name │ column_type[:8] │ null_percentage │ approx_unique │       min[:20]       │ max[:20] │
│   varchar   │     varchar     │  decimal(9,2)   │     int64     │       varchar        │ varchar  │
├─────────────┼─────────────────┼─────────────────┼───────────────┼──────────────────────┼──────────┤
│ fid         │ BIGINT          │            0.00 │          9847 │ 1                    │ 11223    │
│ inverterID  │ INTEGER         │            0.00 │          9847 │ 1                    │ 11223    │
│ invType     │ VARCHAR         │            0.00 │             3 │ central              │ unknown  │
│ projectID   │ INTEGER         │            0.00 │          1040 │ 131                  │ 17067    │
│ Source      │ VARCHAR         │            0.00 │             3 │ GMSEUSdigInverters_v │ PanelSeg │
└─────────────┴─────────────────┴─────────────────┴───────────────┴──────────────────────┴──────────┘
```

This is their coverage across the continental US. There are a fair few states with no records.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_EEQY7IhE4Y.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_EEQY7IhE4Y.jpg)

These are two inverters at a solar farm in Texas.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_bY3cD4BCLK.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_bY3cD4BCLK.jpg)

These are the source counts.

```
SELECT   Source,
         COUNT(*)
FROM     'GMSEUS_Inverters_v3_0.parquet'
GROUP BY 1
ORDER BY 1;
```

```
┌─────────────────────────┬──────────────┐
│         Source          │ count_star() │
│         varchar         │    int64     │
├─────────────────────────┼──────────────┤
│ GMSEUSdigInverters_v3_0 │          915 │
│ OSM                     │         8256 │
│ PanelSeg                │         2052 │
└─────────────────────────┴──────────────┘
```

## Arrays

The following will convert the arrays dataset into Parquet.

```
$ ~/duckdb
```

```
COPY (
   SELECT   *,
            bbox: {'xmin': ST_XMIN(ST_EXTENT(geometry)),
                   'ymin': ST_YMIN(ST_EXTENT(geometry)),
                   'xmax': ST_XMAX(ST_EXTENT(geometry)),
                   'ymax': ST_YMAX(ST_EXTENT(geometry))}
   FROM (
       SELECT * EXCLUDE(geom,
                        avgAzimuth,
                        avgLength,
                        avgSpace,
                        avgWidth,
                        effInit,
                        instYrEst,
                        numMod,
                        tilt),
              avgAzimuth: IF(avgAzimuth::TEXT='-9999.0', NULL, avgAzimuth::DOUBLE),
              avgLength:  IF(avgLength::TEXT='-9999.0', NULL, avgLength::DOUBLE),
              avgSpace:   IF(avgSpace::TEXT='-9999.0', NULL, avgSpace::DOUBLE),
              avgWidth:   IF(avgWidth::TEXT='-9999.0', NULL, avgWidth::DOUBLE),
              effInit:    IF(effInit::TEXT='-9999.0', NULL, effInit::DOUBLE),
              instYrEst:  CASE WHEN instYrEst::INT = -9999 THEN NULL ELSE instYrEst END,
              numMod:     CASE WHEN numMod::INT = -9999 THEN NULL ELSE numMod END,
              tilt:       IF(tilt::TEXT='-9999.0', NULL, tilt::DOUBLE),
              tiltEst:    CASE WHEN tiltEst::INT = -9999 THEN NULL ELSE tiltEst END,
              geometry:   ST_FLIPCOORDINATES(
                            ST_TRANSFORM(
                                geom,
                                '+proj=aea +lat_0=23 +lon_0=-96 +lat_1=29.5 +lat_2=45.5 +x_0=0 +y_0=0 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs',
                                'EPSG:4326'))
       FROM ST_READ('GMSEUS_Arrays_v3_0.gpkg')
   )
   ORDER BY HILBERT_ENCODE([ST_Y(ST_CENTROID(geometry)),
                            ST_X(ST_CENTROID(geometry))]::double[2])
) TO 'GMSEUS_Arrays_v3_0.parquet' (
   FORMAT            'PARQUET',
   CODEC             'ZSTD',
   COMPRESSION_LEVEL 22,
   ROW_GROUP_SIZE    15000);
```

There are 33,253 records in this dataset.

```
SELECT COUNT(*)
FROM   'GMSEUS_Arrays_v3_0.parquet';
```

```
33,253
```

Below is a breakdown of unique values and NULL coverage across each column.

```
SELECT   column_name,
         column_type[:8],
         null_percentage,
         approx_unique,
         min[:20],
         max[:20]
FROM     (SUMMARIZE
          FROM 'GMSEUS_Arrays_v3_0.parquet')
WHERE    approx_unique > 1
AND      column_name != 'geometry'
AND      column_name != 'bbox'
ORDER BY LOWER(column_name);
```

```
┌─────────────┬─────────────────┬─────────────────┬───────────────┬─────────────────────┬────────────────────┐
│ column_name │ column_type[:8] │ null_percentage │ approx_unique │      min[:20]       │      max[:20]      │
│   varchar   │     varchar     │  decimal(9,2)   │     int64     │       varchar       │      varchar       │
├─────────────┼─────────────────┼─────────────────┼───────────────┼─────────────────────┼────────────────────┤
│ arrayArea   │ INTEGER         │            0.00 │         22391 │ 30                  │ 20333350           │
│ arrayID     │ INTEGER         │            0.00 │         30992 │ 1                   │ 33253              │
│ avgAzimuth  │ DOUBLE          │           28.05 │          4480 │ 90.74               │ 269.58             │
│ avgLength   │ DOUBLE          │           28.05 │         14058 │ 4.02                │ 404.26             │
│ avgSpace    │ DOUBLE          │           30.92 │          1957 │ 0.01                │ 18.31              │
│ avgWidth    │ DOUBLE          │           28.05 │          2357 │ 0.59                │ 83.13              │
│ capMWAC     │ DOUBLE          │            0.00 │          9919 │ 0.0                 │ 1594.85            │
│ capMWACest  │ DOUBLE          │            0.00 │         11996 │ 0.002               │ 1594.85            │
│ capMWDC     │ DOUBLE          │            0.00 │         12460 │ 0.001               │ 2058.806           │
│ capMWDCest  │ DOUBLE          │            0.00 │         13531 │ 0.003               │ 2058.806           │
│ COUNTYFP    │ VARCHAR         │            0.00 │           251 │ 001                 │ 840                │
│ effInit     │ DOUBLE          │            0.08 │            12 │ 0.1                 │ 0.21               │
│ fid         │ BIGINT          │            0.00 │         30992 │ 1                   │ 33253              │
│ GCR1        │ DOUBLE          │            0.00 │          6818 │ 0.1038              │ 1.0                │
│ GCR2        │ DOUBLE          │            0.00 │          6880 │ 0.0839              │ 0.9984             │
│ grndCvr     │ VARCHAR         │            0.00 │             3 │ impervious          │ vegetation         │
│ instYr      │ BIGINT          │            0.00 │            26 │ 1985                │ 2026               │
│ instYrEst   │ BIGINT          │            0.20 │            23 │ 2006                │ 2025               │
│ latitude    │ DOUBLE          │            0.00 │         35451 │ 25.459614696133393  │ 48.99899154570004  │
│ longitude   │ DOUBLE          │            0.00 │         24979 │ -124.43509302149906 │ -67.15071230300592 │
│ modConfig   │ VARCHAR         │            0.00 │             4 │ 1P                  │ unknown            │
│ modType     │ VARCHAR         │            0.00 │             7 │ a-si                │ thin-film-other    │
│ mount       │ VARCHAR         │            0.00 │             9 │ dual_axis           │ unknown            │
│ nativeID    │ VARCHAR         │            0.00 │         18682 │ 1                   │ unknown            │
│ newBound    │ BIGINT          │            0.00 │             2 │ 0                   │ 1                  │
│ numMod      │ INTEGER         │            0.08 │         17203 │ 2                   │ 4575124            │
│ numRow      │ INTEGER         │            0.00 │          1868 │ 0                   │ 48340              │
│ projectID   │ INTEGER         │            0.00 │         19646 │ 1                   │ 20565              │
│ Source      │ VARCHAR         │            0.00 │            16 │ CCVPV               │ digMeta_v2_1       │
│ sourceConf  │ VARCHAR         │            0.00 │             3 │ high                │ medium             │
│ STATEFP     │ VARCHAR         │            0.00 │            49 │ 01                  │ 56                 │
│ tilt        │ DOUBLE          │           61.73 │            51 │ 0.0                 │ 80.0               │
│ tiltEst     │ BIGINT          │            0.00 │            21 │ -9999               │ 42                 │
│ tiltEst_1   │ BIGINT          │           61.73 │            20 │ 25                  │ 42                 │
│ totRowArea  │ INTEGER         │            0.00 │         22878 │ 16                  │ 9995523            │
└─────────────┴─────────────────┴─────────────────┴───────────────┴─────────────────────┴────────────────────┘
```

This is their coverage across the continental US.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_al3an97BFA.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_al3an97BFA.jpg)

This is an example array in Nevada next to the Ivanpah Solar Power Facility.

[![US Solar Farms](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_XYClwCYg9x.jpg)](https://tech.marksblogg.com/theme/images/gmseusv3/qgis-bin_XYClwCYg9x.jpg)

The array capacity stats now run into 2026.

```
SELECT   instYr,

         count:  COUNT(*),

         ACavg:  AVG(capMWAC)::INT,
         DCavg:  AVG(capMWDC)::INT,

         ACmean: MEAN(capMWAC)::INT,
         DCmean: MEAN(capMWDC)::INT,

         ACmax:  MAX(capMWAC)::INT,
         DCmax:  MAX(capMWDC)::INT
FROM     'GMSEUS_Arrays_v3_0.parquet'
WHERE    instYr IS NOT NULL
GROUP BY 1
ORDER BY 1;
```

```
┌────────┬───────┬───────┬───────┬────────┬────────┬───────┬───────┐
│ instYr │ count │ ACavg │ DCavg │ ACmean │ DCmean │ ACmax │ DCmax │
│ int64  │ int64 │ int32 │ int32 │ int32  │ int32  │ int32 │ int32 │
├────────┼───────┼───────┼───────┼────────┼────────┼───────┼───────┤
│   1985 │     2 │     7 │     9 │      7 │      9 │     9 │    12 │
│   1990 │     6 │    28 │    29 │     28 │     29 │    60 │    63 │
│   2002 │     1 │     3 │     3 │      3 │      3 │     3 │     3 │
│   2003 │     6 │     0 │     0 │      0 │      0 │     2 │     2 │
│   2005 │     3 │     0 │     0 │      0 │      0 │     0 │     1 │
│   2006 │    59 │     3 │     4 │      3 │      4 │   109 │   141 │
│   2007 │    99 │     3 │     4 │      3 │      4 │   146 │   188 │
│   2008 │   179 │     2 │     2 │      2 │      2 │    45 │    58 │
│   2009 │   278 │     2 │     3 │      2 │      3 │   431 │   556 │
│   2010 │   395 │     2 │     3 │      2 │      3 │   254 │   328 │
│   2011 │   683 │     3 │     3 │      3 │      3 │   484 │   625 │
│   2012 │   967 │     2 │     2 │      2 │      2 │    79 │   103 │
│   2013 │  1089 │     2 │     3 │      2 │      3 │   280 │   280 │
│   2014 │  1352 │     4 │     5 │      4 │      5 │   370 │   370 │
│   2015 │  1490 │     4 │     5 │      4 │      5 │   158 │   203 │
│   2016 │  1931 │     6 │     8 │      6 │      8 │   733 │   947 │
│   2017 │  3193 │     3 │     4 │      3 │      4 │   336 │   434 │
│   2018 │  2840 │     3 │     4 │      3 │      4 │   365 │   471 │
│   2019 │  2417 │     4 │     5 │      4 │      5 │   207 │   267 │
│   2020 │  2807 │     6 │     7 │      6 │      7 │   521 │   672 │
│   2021 │  3120 │     6 │     8 │      6 │      8 │   949 │  1225 │
│   2022 │  2191 │     6 │     8 │      6 │      8 │   296 │   383 │
│   2023 │  2446 │    10 │    13 │     10 │     13 │  1595 │  2059 │
│   2024 │  3736 │    11 │    14 │     11 │     14 │   644 │   831 │
│   2025 │  1959 │    19 │    23 │     19 │     23 │   649 │   837 │
│   2026 │     4 │    66 │    85 │     66 │     85 │   250 │   323 │
└────────┴───────┴───────┴───────┴────────┴────────┴───────┴───────┘
```

Thank you for taking the time to read this post. I offer both consulting and hands-on development services to clients in North America and Europe. If you'd like to discuss how my offerings can help your business please contact me via [LinkedIn](https://uk.linkedin.com/in/marklitwintschik/).
