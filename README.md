# PneumoniaMNIST classification
Open PneumoniaMNIST.ipynb in Google Colab and run all cells. A GPU runtime is recommended. The notebook downloads the official MedMNIST splits and trains a two-block PyTorch CNN for five epochs. The checkpoint with the lowest validation loss is evaluated on the test split. The notebook prints test ROC AUC, per-class metrics, and the confusion matrix.

Dataset: [MedMNIST](https://medmnist.com/).
