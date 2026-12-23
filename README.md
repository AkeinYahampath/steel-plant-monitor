# Steel plant activity monitor: Duisburg

**Can free satellite images show when a single blast furnace is switched off?**
I tested this on the thyssenkrupp steel plant in Duisburg, using 2019–2026 Sentinel-2 images and two documented furnace shutdowns.

**Result:** yes, at furnace level, though the sample is small. Each furnace area dropped to zero hot pixels during its own shutdown while the other stayed hot. The whole-plant total showed no clear signal.

![Three-panel chart of hot pixels per area](images/zones.png)
*Hot pixels per area, 2019–2026. Grey = single image, red = monthly mean. Blue band = Schwelgern 1 shutdown, green band = Schwelgern 2 shutdown (planned end date).*

## Results

Mean number of hot pixels, compared with the same weeks in 2019, 2020 and 2022–2025:

| Shutdown | Area | Shutdown year | Normal years (mean) | Normal range |
|---|---|---|---|---|
| Schwelgern 1, 2021 | **South** | **0.0** | 3.2 | 1.4–4.4 |
| Schwelgern 1, 2021 | North | 4.5 | 3.5 | 2.3–6.1 |
| Schwelgern 2, 2026 | South | 3.4 | 3.4 | 1.0–5.0 |
| Schwelgern 2, 2026 | **North** | **0.0** | 5.7 | 3.0–9.0 |

How often did these areas read zero?

| Area and shutdown | Shutdown images at zero | Normal images at zero | One-sided Fisher's exact test |
|---|---|---|---|
| South, 2021 | 4 of 4 | 8 of 38 | p = 0.004 |
| North, 2026 | 4 of 4 | 1 of 19 | p = 0.0006 |

This suggests that the south area is Schwelgern 1 and the north area is Schwelgern 2.

The two tests are not equally strong. I marked the south area on a map of the 2021 change, so its 2021 drop is partly built in. The 2026 drop in the north was predicted before I looked at that data.

![Heat map of the whole plant](images/heatmap_plant.png)
*How often each 20 m pixel was hot in mostly clear images from 2025. Yellow = most images, purple = few.*

![The tracked areas](images/zones_map.png)
*The areas I tracked. Colours show the change from July–September 2020 to the same months in 2021: blue = hot less often, red = hot more often. The bottom box is a possible sinter plant. It stayed within its normal range in both shutdowns.*

## Method

1. **Images:** Sentinel-2 Level-1C from Google Earth Engine, 1,275 images from 2019 to 2026.
2. **Cloud filter:** keep an image if at least 70 % of the plant is clear (Cloud Score+ ≥ 0.60), one image per day. That leaves **216 usable images**.
3. **Hot pixels:** Normalized Hotspot Index from the two short-wave infrared bands, using radiance:

   `NHI = (L_B12 - L_B11) / (L_B12 + L_B11)`; a pixel is hot if NHI > 0 and B12 reflectance > 0.05

4. **Areas:** marked by hand around the hot spots at the Schwelgern site.
5. **Comparison:** each shutdown against the same weeks in other years.

## What went wrong first

- **The whole-plant count didn't work.** The rest of the plant stays hot when one furnace stops, so I tracked each furnace area separately.
- **My first comparison was misleading.** I compared each shutdown with the 90 days before and after it, but hot pixel counts peak in winter. A likely reason is that less reflected sunlight lets weaker heat pass the threshold. I switched to comparing the same season across years.

![Whole-plant chart](images/hot_pixels.png)
*Whole plant: strong winter peaks, no clear shutdown signal.*

## Limitations

- Only **4 usable images per shutdown**, and only two shutdowns.
- The test treats images as independent, but images taken close together are not fully independent.
- The **2026 end date is the planned one** (about six weeks from 30 August). I found no confirmed restart date.
- The furnace labels are my interpretation. I had no access to plant data.
- Clouds leave gaps, and the satellite always passes at about the same time of day.
- Hot pixels show visible heat, **not production or CO₂ emissions**.

## My notes

**Why I chose this project.** I'm taking a course on Future Technologies and Sustainability at university. It made me think about how easily climate change, a pandemic or another crisis could disrupt steelmaking and bring a whole production system to a halt. I wanted to see whether anyone could follow that from the outside, by watching how a plant's heat changes over time.

**What surprised me.** First, how much heat a steel plant gives off: enough to see from space. Second, how much depends on a few machines. The two shutdowns I looked at were planned repairs, but each one took a huge furnace offline for weeks or months. It made me realise how brittle these supply chains could be if a stop like that came without warning.

**What I would do next.** I'd like to monitor several steel plants instead of one, and check whether unplanned events such as the 2020 pandemic show up in the data. I'd also like to add satellite measurements of gases such as NO₂ and CO, to look at emissions as well as heat.

## Run it yourself

1. Register a free noncommercial Google Earth Engine project.
2. Open `steel_plant_monitor.ipynb` in Google Colab.
3. Set `PROJECT_ID` to your own project ID and run the cells from top to bottom.

```
├── README.md
├── steel_plant_monitor.ipynb
├── data/
│   ├── raw_images.csv
│   └── raw_zones.csv
└── images/
    ├── heatmap_plant.png
    ├── hot_pixels.png
    ├── zones.png
    └── zones_map.png
```

## Sources and credits

- Contains modified Copernicus Sentinel data 2019–2026, processed in Google Earth Engine. Cloud mask: Google Cloud Score+.
- Map background: Esri and its data providers (see the credit line on each map).
- Schwelgern 1 shutdown, 7 July to 1 October 2021: [thyssenkrupp Steel, 4 October 2021 (PDF, German)](https://www.thyssenkrupp-steel.com/media/content_1/presse/dokumente/2021/oktober_5/20211004_pressemitteilung_zustellung_hochofen_1.pdf)
- Schwelgern 2 shutdown from 30 August 2026: [thyssenkrupp Steel, 31 August 2026](https://www.thyssenkrupp-steel.com/en/newsroom/press-releases/thyssenkrupp-steel-launches-partial-refurbishment-of-the-schwelgern-2-blast-furnace.html)
- Related research using the same index on steel plants: [preprint on ArcelorMittal Asturias, 2026](https://www.preprints.org/manuscript/202602.1291)
- Project idea: an Instagram reel by @dylancodes. Starter code and the analysis code were written with help from Claude (AI). I ran the analysis, marked the areas and checked the results.

This is an independent student project and is not affiliated with thyssenkrupp.
