# 旅行商问题

[English](README.md) · **简体中文**

在 [10 城市](TSP10cities.tsp)和 [100 城市](TSP100cities.tsp)输入上比较五种旅行商问题算法。仓库保留了路径记录与收敛曲线。

| 模拟退火 | 自组织映射 |
| --- | --- |
| ![SA](data/hw21-SA/hw21-SA收敛曲线-100.png) | ![SOM](data/hw22-SOM/hw22-SOM收敛曲线-100.png) |

| 主题 | 文件 |
| --- | --- |
| 贪心 | [hw11.py](hw11.py) · [data/hw11](data/hw11/) |
| 动态规划 | [hw12.py](hw12.py) · [data/hw12](data/hw12/) |
| 分支限界 | [hw13.py](hw13.py) · [data/hw13](data/hw13/) |
| 模拟退火 | [hw21-SA.py](hw21-SA.py) · [data/hw21-SA](data/hw21-SA/) |
| 自组织映射 | [hw22-SOM.py](hw22-SOM.py) · [data/hw22-SOM](data/hw22-SOM/) |

## 检查距离矩阵

```python
from load_data import load_data
distances = load_data("TSP10cities.tsp")
print(distances.shape)  # (10, 10)
```

[读取器](load_data.py)按全部三列计算距离，包含第一列城市编号。比较平面路径前请确认距离定义。运行 `python hw11.py` 验证确定性的贪心路径。模拟退火和 SOM 示例固定种子 42。若要保留归档路线和图表，请在副本中运行。
