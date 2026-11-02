# HW1 – Intro to Computer Vision

**Ronen Hrisotoforov**

Image classification on CIFAR-10 with k-Nearest Neighbor, Softmax, a two-layer neural net, image features, and fully-connected networks.

## Contents

| File | Description |
|------|-------------|
| `knn.ipynb` | k-Nearest Neighbor classifier |
| `softmax.ipynb` | Softmax linear classifier |
| `two_layer_net.ipynb` | Two-layer fully-connected neural network |
| `features.ipynb` | Training on image features (HOG + color histogram) |
| `FullyConnectedNets.ipynb` | Modular fully-connected networks and update rules (SGD+momentum, RMSProp, Adam) |
| `icv83551/` | Python package with the implementations used by the notebooks |
| `icv83551/classifiers/` | `k_nearest_neighbor.py`, `linear_classifier.py`, `softmax.py`, `fc_net.py` |
| `icv83551/layers.py`, `optim.py`, `solver.py` | Layers, optimizers, and training loop |
| `icv83551/saved/` | Saved weights of the best trained models |

## Requirements

- Python 3.8+
- `numpy`, `scipy`, `matplotlib`, `imageio`, `future`, `six`, `jupyter`

```bash
pip install numpy scipy matplotlib imageio future six jupyter
```

## Dataset

The notebooks expect CIFAR-10 at `icv83551/datasets/cifar-10-batches-py/`. The dataset (~170 MB) is not included in this repository. To download it, run from the repository root:

```bash
mkdir -p icv83551/datasets
cd icv83551/datasets
curl -O http://www.cs.toronto.edu/~kriz/cifar-10-python.tar.gz
tar -xzvf cifar-10-python.tar.gz
rm cifar-10-python.tar.gz
cd ../..
```

## Running the notebooks

### Option A: Google Colab (how the notebooks were run)

1. Upload this folder to your Google Drive.
2. Open a notebook in Colab.
3. In the first cell, set `FOLDERNAME` to this folder's path in your Drive, e.g.
   ```python
   FOLDERNAME = '/content/drive/MyDrive/<path-to-this-folder>'
   ```
4. Run the cells in order. The first cell mounts Drive and adds the folder to `sys.path`. If it fails on `get_datasets.sh`, download the dataset as described in [Dataset](#dataset) instead.

### Option B: Locally with Jupyter

1. Download the dataset (see [Dataset](#dataset)).
2. Start Jupyter from the repository root:
   ```bash
   jupyter notebook
   ```
3. Open a notebook, **skip the first cell** (the Google Drive / Colab setup cell), and run the rest in order.

### Suggested order

`knn.ipynb` → `softmax.ipynb` → `two_layer_net.ipynb` → `features.ipynb` → `FullyConnectedNets.ipynb`

All notebooks must be run from the repository root so that `import icv83551` and the relative dataset path work.
