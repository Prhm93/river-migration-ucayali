# Channel migration of the Ucayali River near Pucallpa, Peru

A small, honest demonstration that measures how a fast-moving Amazon river shifted over about
30 years, using free Landsat-based water maps in Google Earth Engine.

This is a demonstration project, not a research paper or a new method.

![Channel change 1990-1992 to 2019-2021](figures/fig1_channel_change.png)

## Results

| Measure | Value |
|---|---|
| Reach length (hand-traced centreline) | 99.3 km |
| Area of interest | 3,097.6 km² |
| Eroded land (land in 1990-1992, channel in 2019-2021) | 114.91 km² |
| New land (channel in 1990-1992, no longer main channel in 2019-2021) | 116.74 km² |
| Years between period mid-points (1991 to 2020) | 29 |
| **Average bank migration rate** | **39.9 m per year** |
| Built-up land (GHSL 1990) inside the eroded zone | 0.029 km² |
| Built-up land (GHSL 2020) within 1 km of the 2019-2021 channel | 3.04 km² |

Average migration rate = eroded area ÷ reach length ÷ years.

**How to read these numbers**

- The migration rate is an **average of area change**, not a steady speed for every bank.
  Much of the eroded area comes from cutoffs, where the river cut through the neck of a bend
  in one step (bends C and D below).
- Eroded land and new land are almost equal. This fits a meandering river that cuts one bank
  while it builds land on the other.
- "New land" means "no longer part of the main channel". Some of it is abandoned channel or
  cut-off lake that may still hold water.
- The river took very little land that was built on in 1990 (about 2.9 hectares). By 2020,
  about 3 km² of built-up land lay within 1 km of the channel, including the edge of Pucallpa,
  where the main channel moved west towards the city (bend B). This is a simple exposure
  screen, not a flood-risk estimate.

## Method

1. **Data:** JRC Global Surface Water Yearly History v1.4 (30 m, 1984-2021) in Google Earth Engine.
2. **Area of interest:** a box drawn by hand around Pucallpa to include the active meander
   belt and the city, extended south so the reach is about 100 km.
3. **Reach length:** the 2021 channel centreline was traced by hand, clipped to the box, and
   saved to `data/centreline_2021.geojson`, so every rerun uses the same reach.
4. **Two snapshots:** for 1990-1992 and 2019-2021, a pixel counts as channel if it was water
   (seasonal or permanent) in most of the years with valid data. Years with no data do not vote.
5. **Main channel only:** water was split into connected patches, and only the largest patch
   was kept. This removes cut-off lakes.
6. **Change:** eroded land = land before, channel after. New land = channel before, land after.
   Areas were summed with true pixel areas.
7. **Visual check:** four bends were compared with dry-season (June to September) Landsat 5
   and Landsat 8 true-colour composites.
8. **Settlement exposure:** GHSL built-up surface (100 m) was converted to a built-up fraction
   and summed inside the eroded zone (1990 epoch) and within 1 km of the 2019-2021 channel
   (2020 epoch).

**Method decision:** a first version counted permanent water only. The channel then broke into
pieces wherever stretches were seasonal (for example sandbars), and "largest water body" picked
a cut-off lake instead of the river. Counting seasonal or permanent water by majority vote kept
the channel continuous. The notebook keeps this diagnosis step.

## Visual check at four bends

![Visual check at four bends](figures/fig2_bend_checks.png)

| Bend | Old channel matches 1990-92 image? | New channel matches 2019-21 image? | Erosion / new land look right? | Notes |
|---|---|---|---|---|
| A Pucallpa bend | Yes | Yes | Yes | Straight channel became an S-bend; sandbars counted as channel |
| B tight loop | Mostly | Yes | Mostly | Main channel shifted west to the city edge; haze in old image; a thin creek along the city is counted as channel, adding small false erosion |
| C eastern loop | Yes | Yes | Yes | Cutoff: new channel crosses the neck of the old loop |
| D southern reach | Mostly | Yes | Yes | Cutoff: sinuous bends replaced by a straighter channel; haze in old image |

## Limits

- 30 m pixels cannot see changes smaller than about one pixel.
- Water levels differ between years, which can move channel edges without real bank change.
- Counting seasonal water keeps the channel continuous, but it also counts sandbars as channel.
- The centreline was traced by hand. Straight pieces cut corners, so the true length may be
  slightly longer and the migration rate slightly lower.
- Parts of the 1990-1992 Landsat images are hazy, which makes the visual check harder there.
- Thin creeks joined to the river (near Pucallpa, and a small stream in the south-east corner
  of the area) are counted as channel, adding a small amount of false erosion.
- GHSL is 100 m and its 1990 values are partly interpolated. Built-up land is assumed to be
  spread evenly within each 100 m cell. The 1 km distance is a chosen screening distance.

## Relation to other work

This project uses standard satellite change detection. It is not new. Deep learning models that
predict river planform change already exist. For example, JamUNet (Magherini, 2024; Magherini
et al., 2025) is a U-Net trained on the Global Surface Water dataset to predict the planform
evolution of the braided Brahmaputra-Jamuna River, and it is compared against a "no change"
benchmark. A possible future question is whether such models still work on a different river,
such as a fast meandering river like the Ucayali, against the same "no change" baseline.

## How to reproduce

1. Open `notebooks/01_channel_migration.ipynb` in Google Colab (or VS Code with the Colab extension).
2. Sign in to Earth Engine with a Cloud project registered for non-commercial use (see the
   sign-in note at the top of the notebook), and set `PROJECT_ID` in Cell 1.
3. Run all cells. A fresh run reproduced the main results above exactly.

Tested with earthengine-api 1.7.57 and geemap 0.39.1.

## Data, credits and references

- Pekel, J.-F., Cottam, A., Gorelick, N. and Belward, A.S. (2016) High-resolution mapping of
  global surface water and its long-term changes. *Nature* 540, 418-422.
  doi:10.1038/nature20584. Source: EC JRC/Google.
- Pesaresi, M. and Politis, P. (2023) GHS-BUILT-S R2023A - GHS built-up surface grid, derived
  from Sentinel2 composite and Landsat, multitemporal (1975-2030). European Commission,
  Joint Research Centre. doi:10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA
- Landsat 5 and Landsat 8 Collection 2 Level-2 surface reflectance, courtesy of the
  U.S. Geological Survey.
- Magherini, A. (2024) *JamUNet: predicting the morphological changes of braided sand-bed
  rivers with deep learning.* MSc thesis, Delft University of Technology.
- Magherini, A., Mosselman, E., Chavarrías, V. and Taormina, R. (2025) Deep learning for
  planform predictions of braided rivers. EGU General Assembly 2025, Vienna, EGU25-650.
  doi:10.5194/egusphere-egu25-650