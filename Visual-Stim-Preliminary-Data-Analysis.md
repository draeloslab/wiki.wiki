All preliminary visual stim data can be accessed on the _umma-adraelos_ Turbo volume.

## Visualization Demo Notebook
In the Bayes Opt repo, under the demo notebook folder, the `visualization_demo.ipynb` notebook is a demo notebook used to visualize our collaborator's experimental data.

## Savier Lab Data
**Savier Lab's raw data path**: umms-adraelos/savier/Data/originalData/Mouse_001_20231005/Recording1

There are 5 different stimulus types and their associated trials:
* TSeries-10052023-2003_WFD_DriftingGrating-005
* TSeries-10052023-2004_WFD_FlashingSpots-006
* TSeries-10052023-2007_WFD_Looming-009
* TSeries-10052023-2008_WFD_MovingDots-010
* TSeries-10052023-2009_WFD_MovingSpot-011

Each of these contains .tif files of the raw calcium images. 

**Savier lab stimulus video path**: umms-adraelos/StimulusVideo

**Savier lab processed data path**:umms-adraelos/savier/processed_data

## Burgess Lab Data
**Burgess raw data path**: umms-adraelos/burgess

There are two different types of experiements. The A-type mouse experienced 16 different stimulus types with varying funkiness, orientation (vertical/horizontal), and contrast (as shown in the table below).

AC02 and AC03 are experiments with two different trials in each. AC03, however, still does not have .tif files associated with it so it has not yet been run through CaIman online analysis.

| **Funkiness** | **Orientation (L/H)** | **Contrast** |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |
| 1 | 1 | 1 |
| 2 | 0 | 0 |
| 2 | 0 | 1 |
| 2 | 1 | 0 |
| 2 | 1 | 1 |
| 3 | 0 | 0 |
| 3 | 0 | 1 |
| 3 | 1 | 0 |
| 3 | 1 | 1 |

The *T-type* mouse experienced 16 different stimulus types varying the angle (from 0&deg; to 337.5&deg; in increments of 22.5&deg;).

**Burgess processed data path**: umms-adraelos/burgess/processed_data
