# London Underground Resilience and Supermarket Site Selection

**UCL CASA0002 Urban Simulation · 2026**

![Network collapse under targeted station removal and predicted flows to two supermarket candidates](figures/main_figure.png)

Two linked urban modelling problems: which Underground stations would most damage the network if they failed, and which of two candidate sites a new supermarket in Havering should choose.

## Key findings

**Part I – Network resilience**
- Removing the 10 stations with the highest **betweenness** shrank the largest connected network from 401 to 170 stations (**42.4%**), compared with 84.0% under degree-based removal.
- Damage is sudden: after five removals the network still holds over 93% of stations, then drops to about 57% at the sixth, when a bridge station separates whole branches.

**Part II – Retail location**
- A production-constrained spatial interaction model was calibrated on 80,604 observed trips (best α = 0.2, β = 5×10⁻⁵, flows conserved exactly).
- **Site A captures more demand** in every scenario: 1,359 vs 1,097 trips (small store) and 2,133 vs 1,724 (large store). Its lead widens under a transport-cost shock and holds for β × 0.75 to 1.5.
- **Site B serves more residents on foot**: 6,589 people within a 15-minute walk vs 4,517 for A.
- The recommendation depends on the client's goal: A for commercial capture, B for local accessibility.

## Methods

- Graph construction and degree, betweenness and closeness centrality (NetworkX); sequential targeted node removal; largest-connected-component tracking.
- Production-constrained gravity model with grid-search calibration (RMSE, MAE, R²), store-size and transport-cost scenarios, β sensitivity, cannibalisation of existing stores.
- 15-minute walking accessibility for each candidate, using Census 2021 population and the LOAC classification.
- Walking-route alternatives for a closed station on the OSM street network (OSMnx).

## Repository structure

```
notebooks/        Part1_Network.ipynb, Part2_SIM.ipynb
data/             input data (open data: GEOLYTIX Retail Points, Census 2021, LOAC, OD flows)
outputs_network/  Part I tables and figures
outputs_SIM/      Part II tables and figures
report/           submitted report (PDF)
figures/          main figure
```

## How to run

```bash
pip install pandas numpy geopandas networkx osmnx pyproj matplotlib jupyter
jupyter notebook notebooks/
```

Run Part I, then Part II. Paths are relative to the repository root.

## Data credits

GEOLYTIX UK Retail Points (open data licence in `data/part2_sim/Geolytix_metadata/`), ONS Census 2021, London Output Area Classification.

## Author

Qian Guo · MSc Urban Spatial Science, UCL · [LinkedIn](https://www.linkedin.com/in/qian-guo-6816813a3/) · [Guoqian02141@outlook.com](mailto:Guoqian02141@outlook.com)
