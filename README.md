# PointLess Pointcloud

PointLess Pointcloud is Windows desktop software for sections, measurements and classification in LAS, LAZ and COPC point clouds; the basic edition is free.

**[Download for Windows](https://indir.3dpointcloud.online/PointLess-1.1.0-Setup.exe)** (version 1.1.0, 168 MB) | [Website](https://3dpointcloud.online/PointLess/) | [Tool guide](https://3dpointcloud.online/PointLess/tools/) | [Türkçe](README.tr.md)

![PointLess Pointcloud main window showing an aerial LiDAR point cloud](images/overview.jpg)

## What it does

- **Viewing:** opens LAS, LAZ and COPC files. Points can be colored by the color in the file, intensity, class, height, return type and number, flight line or GPS time. The screen splits into one, two or three views. Orthophotos, vector basemaps and textured OBJ models are added as layers.
- **Sections and measuring:** a section box is drawn in View 1 with three clicks and shown at full resolution in View 2 or 3. Distance, area and height measurements, and control point reports.
- **Manual classification:** fence, brush and above / below line tools with undo. The source file changes only when you save.
- **AI classification:** the general model (G262) classifies ground, low / medium / high vegetation, buildings, walls, low and high wires, thin poles, poles and noise in one pass. Separate Tree, Vehicle and Noise tasks find only their own classes. The model comes from the server for each run; your point cloud is never uploaded.
- **Surfaces and analysis:** DTM and DSM as GeoTIFF, contour lines, volume calculation, thinning and height above ground.
- **Processing:** noise filters, geometry tools, subsampling, alignment with ICP and surface meshes.
- **GIS mode:** OpenStreetMap buildings, roads, water and power lines draped on the cloud; building, pole and wire extraction from the cloud; rainwater flow and ponding; 3D city model; vector export.

![Section in three views: data in View 1 and 2, the section in View 3](images/sections.jpg)

## Supported formats

| | Input | Output |
|---|---|---|
| Point clouds | .las .laz .copc.laz | .las .laz .xyz .csv .ply |
| Orthophotos | .tif .ecw .jp2 (ECW and JP2 need GDAL installed) | |
| Vector basemaps | .dxf .shp .geojson .kml .kmz | |
| 3D models | .obj (textured, with .mtl) | |
| Elevation models | | .tif (GeoTIFF, DTM and DSM) |
| Contours and profiles | | .dxf .csv |
| Surface meshes | | .ply .obj .dxf |
| GIS vectors | | .gpkg .shp .geojson .kml .dxf .xlsx |
| Images | | .png .jpg (up to 8192 px) |

The source file changes only when you save; outputs are always new files.

## System requirements

- Windows 10 or 11, 64-bit
- A graphics card with OpenGL; a discrete GPU is used when available
- Installs into Program Files for all users and asks for administrator permission
- The cache is written to a `PointLess_cache` folder next to the opened file and can take a few GB per cloud; a fixed folder can be set in Settings → Performance
- Interface languages: Turkish, English

## Editions and license

| | Basic (free) | General AI (licensed) |
|---|:---:|:---:|
| Viewing, layers, orthophotos, vector basemaps, OBJ models | ✓ | ✓ |
| Sections, measuring and control points | ✓ | ✓ |
| Manual classification, undo and Save | ✓ | ✓ |
| Processing: noise, geometry, subsampling, alignment, meshes | ✓ | ✓ |
| DTM, DSM, contours, volume, thinning | ✓ | ✓ |
| GIS: OpenStreetMap, buildings, poles, wires, rainwater, 3D city model, vector export | ✓ | ✓ |
| AI: Tree, Vehicle and Noise tasks | ✓ | ✓ |
| General AI model G262 (G261 selectable) | | ✓ |

The license for the general AI model is also free today. Request it with the License button at the top right of the app. A license is tied to one computer and has an end date.

## Internet and privacy

The basic features work offline after registration at first start. Internet is needed for registration (a 6-digit code is sent to your e-mail), for every AI run and for OpenStreetMap data in GIS mode. Your point cloud is never uploaded. Details: [Privacy Notice](https://3dpointcloud.online/PointLess/hukuk/privacy-notice/1.0/en/).

![GIS panel with OpenStreetMap data and object extraction](images/gis.jpg)

## Installation

1. Download [PointLess-1.1.0-Setup.exe](https://indir.3dpointcloud.online/PointLess-1.1.0-Setup.exe) and run it.
2. Because the installer is not code-signed yet, Windows may show "Windows protected your PC" on the first run. Click More info, then Run anyway.
3. You can compare the file with its SHA-256 hash:
   `967266f5f05cd1eb4591dce9e07855cd9161aca659011af3cf65b47d57e9b419`

## Documentation

- Tool guide, one page per tool: [English](https://3dpointcloud.online/PointLess/tools/) | [Türkçe](https://3dpointcloud.online/PointLess/tr/araclar/)
- [Frequently asked questions](https://3dpointcloud.online/PointLess/#sss)
- [Release notes](CHANGELOG.md)

## About this repository

PointLess Pointcloud is closed-source software; this repository holds its description, screenshots and release notes. Use of the software is governed by the [Terms of Use](https://3dpointcloud.online/PointLess/hukuk/kullanim-kosullari/1.0/en/). The open source components it uses and their licenses are listed on the [open source page](https://3dpointcloud.online/PointLess/hukuk/acik-kaynak/).

## Contact

License and support questions: pointless.g261@gmail.com, or the [contact form](https://3dpointcloud.online/PointLess/iletisim/).

© 2026 Enes Kaplan
