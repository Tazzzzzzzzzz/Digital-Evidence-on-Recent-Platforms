# Digital Evidence on Recent Platforms: EXIF Evidence Mapper

A digital forensics tool that pulls hidden metadata (EXIF) out of JPEG photos and plots where each photo was taken on an interactive map. It shows how much a single shared photo can reveal: the device that took it, when it was taken, and GPS coordinates accurate to a few metres.

## Visuals

![Main window](Image%20Assets/75832ce4717c22a34e3f95b19b25698d.png)
![Help screen](Image%20Assets/Help.png)

## What it extracts

| Field | EXIF tag | Why it matters to an investigator |
|---|---|---|
| Device make and model | `Image Make`, `Image Model` | Links a photo to a specific phone or camera |
| Date and time taken | `EXIF DateTimeOriginal`, `Image DateTime` | Builds a timeline |
| GPS timestamp | `GPS GPSTimeStamp` | A UTC time that is independent of the device clock |
| Latitude and longitude | GPS IFD | Places the device at a location |

## How to use

```bash
pip install GPSPhoto exifread folium pillow
python exif_evidence_mapper.py
```

1. **Open → Select Image Display Data:** shows the device and time metadata.
2. **Open → Select Image GPS:** reads the coordinates and builds `ExifGPS.html`.
3. **Show → Show GPS Location:** opens the map in your browser.
4. **Save → Save Data:** exports the results panel to `Output.txt`.

## Forensic caveats

- **Many platforms strip EXIF data on upload.** Most social media sites remove GPS and device tags, so this works best on original files: device extractions, email attachments, cloud backups and some messaging exports.
- **EXIF can be edited.** Metadata supports other evidence but cannot prove anything on its own.
- **Device clocks can be wrong.** Compare `DateTimeOriginal` with the GPS timestamp when both exist.

## Roadmap

- [ ] Plot several images on one map with a timeline (each run currently creates a new map with one marker)
- [ ] Record a SHA-256 hash of every image when it's loaded, to keep the chain of custody
- [ ] Batch mode and CSV or JSON export for use in reports
- [ ] Show a thumbnail in each map marker's popup

## Author

Tazzzzzzzzzz
