# Traveling salesman problem

**English** · [简体中文](README_zh.md)

Compare five solvers on the [10-city](TSP10cities.tsp) and [100-city](TSP100cities.tsp) inputs. The repository includes saved routes and convergence curves.

| Simulated annealing | Self-organizing map |
| --- | --- |
| ![SA](data/hw21-SA/hw21-SA收敛曲线-100.png) | ![SOM](data/hw22-SOM/hw22-SOM收敛曲线-100.png) |

| Topic | Files |
| --- | --- |
| Greedy | [hw11.py](hw11.py) · [data/hw11](data/hw11/) |
| Dynamic programming | [hw12.py](hw12.py) · [data/hw12](data/hw12/) |
| Branch and bound | [hw13.py](hw13.py) · [data/hw13](data/hw13/) |
| Simulated annealing | [hw21-SA.py](hw21-SA.py) · [data/hw21-SA](data/hw21-SA/) |
| Self-organizing map | [hw22-SOM.py](hw22-SOM.py) · [data/hw22-SOM](data/hw22-SOM/) |

## Inspect the distance matrix

```python
from load_data import load_data
distances = load_data("TSP10cities.tsp")
print(distances.shape)  # (10, 10)
```

The [loader](load_data.py) computes distances over all three columns, including the first column of IDs. Check this convention before comparing planar routes. Run `python hw11.py` for a deterministic greedy route. The annealing and SOM examples set seed 42 at startup. Run in a copy if you need to preserve the archived routes and plots.
