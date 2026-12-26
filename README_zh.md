# 用深度学习框架实现机器学习算法

[English](README.md) · **简体中文**

用深度学习框架实现传统分类器和循环神经网络。以 MNIST 为例，从单层 softmax 分类开始逐步比较不同模型。

| 主题 | 文件 |
| --- | --- |
| 线性分类 | [Softmax](lr/lr_train.py) · [SVM](svm/svm-train.py) |
| 概率模型与树模型 | [Naive Bayes](naivebayes/) · [Random forest](randomforest/) |
| 聚类 | [K-means](kmeans/) |
| 前馈网络 | [BP](bp/) |
| 序列模型 | [Simple RNN](simpleRNN/) · [GRU](GRU/) · [LSTM](lstm/) |

## 阅读示例

可对照阅读 [lr_train.py](lr/lr_train.py) 和 [lr_test.py](lr/lr_test.py)。训练脚本将 784 个像素值映射到 10 个类别，使用早期 TensorFlow MNIST 加载器、Keras 及相对 `lr/` 的路径。建议使用 Python 3.7、TensorFlow 1.15 与 Keras 2.2.4 的独立旧环境。请在各示例自己的目录中运行，保存前自动创建 `data/`。
