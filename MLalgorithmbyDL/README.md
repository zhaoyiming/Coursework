# Classical machine learning with neural network tools

**English** · [简体中文](README_zh.md)

MNIST exercises that express traditional classifiers and recurrent networks using deep-learning APIs. Start with a single softmax layer, then compare more complex models.

| Topic | Files |
| --- | --- |
| Linear classification | [Softmax](lr/lr_train.py) · [SVM](svm/svm-train.py) |
| Probabilistic and tree models | [Naive Bayes](naivebayes/) · [Random forest](randomforest/) |
| Clustering | [K-means](kmeans/) |
| Feedforward network | [BP](bp/) |
| Sequence models | [Simple RNN](simpleRNN/) · [GRU](GRU/) · [LSTM](lstm/) |

## Reading the examples

Open [lr_train.py](lr/lr_train.py) and [lr_test.py](lr/lr_test.py) together. The trainer maps 784 pixel values to 10 classes. It uses the legacy TensorFlow MNIST loader, Keras and paths relative to `lr/`. Use an isolated legacy Python 3.7 environment with TensorFlow 1.15 and Keras 2.2.4. The training examples create `data/` before saving. Run each script from its own directory.
