# Drone Test Data Dokan Tofa

![aoi](./drone-testdata-dokan-tofa-aoi.png)

View the AOI on a map [here](./aoi.geojson).

## Contents

- Images of Dokan Tofa, Nigeria. They are aligned in a grid.
- A GeoJSON AOI of the area.
- QGIS project to load and visually inspect.
- Images geopackage, to display inside QGIS easily.
- Image metadata CSV extracted via `exiftool`.

## Intentional Errors

- The imagery has a few intentional errors to be caught by DroneTM processing.
- As a result I would not recommend processing via tools like ODM, without
  first removing these files.
- Some have invalid EXIF, others blurry photos etc.

## Example Image

![example](./drone-testdata-dokan-tofa-example.jpg)

## Dataset Creation Process

This dataset was created by contractor [FeezyHendrix](https://github.com/FeezyHendrix),
as part of the [imagery uploader improvements in DroneTM](https://github.com/hotosm/drone-tm/discussions/635)

### Uploading To S3

```bash
docker run --rm -it --entrypoint=sh -v "/home/YOURUSER/rclone.conf:/config/rclone/rclone.conf" -v "$(pwd)/images:/images" rclone/rclone:latest

rclone sync --verbose /images dronetm-testdata:dronetm-testdata/dokan-tofa
```

### Downloading From S3

Total download size: **4.7 GiB** (800 images).

```bash
docker run --rm -it --entrypoint=sh -v "/home/YOURUSER/rclone.conf:/config/rclone/rclone.conf" -v "$(pwd)/images:/images" rclone/rclone:latest

rclone sync --verbose dronetm-testdata:dronetm-testdata/dokan-tofa /images
```

All imagery is licensed as CC-BY-4.0.
