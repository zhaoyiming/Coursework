# MNIST 与 notMNIST 卷积网络实验

[English](README.md) · **简体中文**

用小型卷积网络和 LeNet-5 变体识别手写数字与印刷字母。示例涵盖 TensorFlow 1.x、Keras 和 PyTorch。

[MNIST 数字](mnist/)　·　[notMNIST 字母](notMNIST_small/)　·　[数据读取](inputminst.py)

| 主题 | 文件 |
| --- | --- |
| 基础卷积网络 | [cnn_simpledemo.py](cnn_simpledemo.py) |
| LeNet-5 | [cnn_LeNet5.py](cnn_LeNet5.py) |
| 框架示例 | [Keras](keras.py) · [PyTorch](pytorch.py) |
| 超参数搜索 | [Hyperas](hyperas_sample.py) |

## 训练曲线示例

<p align="center"><img src="result.png" alt="训练及验证损失和准确率" width="490"></p>

TensorFlow 1.x 与 Keras 2.x 示例使用独立环境。PyTorch 示例另需 torchvision、Pillow 和 scikit-learn。MNIST 使用旧加载器，notMNIST 按 `notMNIST_small/` 下的父目录名确定字母类别。虚拟环境不纳入版本控制。
