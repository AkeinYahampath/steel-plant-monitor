# Data

Both files are written by the notebook. One row per satellite image, before cloud filtering.

- `raw_images.csv`: hot pixels for the whole plant (step 4)
- `raw_zones.csv`: the same, plus hot pixels in each tracked area (step 8)

| Column | Meaning |
|---|---|
| `date` | Image date |
| `tile` | Sentinel-2 tile |
| `hot_pixels` | Hot pixels in the whole plant |
| `clear` | Share of the plant that is cloud-free (0–1) |
| `coverage` | Share of the plant covered by the image (0–1) |
| `north_furnace`, `south_furnace`, `sinter` | Hot pixels in each area (`raw_zones.csv` only) |
