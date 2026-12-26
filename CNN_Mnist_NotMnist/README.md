# CNNs on MNIST and notMNIST

**English** · [简体中文](README_zh.md)

Compare handwritten digits with printed letters using a small CNN and a LeNet-5 variant. The examples cover TensorFlow 1.x, Keras and PyTorch.

[MNIST digits](mnist/)　·　[notMNIST letters](notMNIST_small/)　·　[Data loader](inputminst.py)

| Topic | Files |
| --- | --- |
| Simple CNN | [cnn_simpledemo.py](cnn_simpledemo.py) |
| LeNet-5 | [cnn_LeNet5.py](cnn_LeNet5.py) |
| Framework examples | [Keras](keras.py) · [PyTorch](pytorch.py) |
| Hyperparameter search | [Hyperas](hyperas_sample.py) |

## Example learning curves

<p align="center"><img src="result.png" alt="Training and validation loss and accuracy" width="490"></p>

Use separate environments for the TensorFlow 1.x and Keras 2.x examples and for PyTorch with torchvision, Pillow and scikit-learn. MNIST comes from the legacy loader. The notMNIST loader reads each letter from its parent directory in `notMNIST_small/`. Keep virtual environments outside Git.
