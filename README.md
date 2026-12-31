# Handwritten character recognition on EMNIST Balanced

I compared multilayer perceptrons (MLPs) and convolutional neural networks (CNNs) on 47 classes of handwritten digits and letters. The best CNN reached **89.85% test accuracy**, 2.58 percentage points above the best MLP.

## What I tried

In the [MLP notebook](notebooks/EMNIST_MLP_Architecture_Experiments.ipynb), I started with a small fully connected network and increased its capacity. I then tried batch normalization, dropout and different optimizer settings.

In the [CNN notebook](notebooks/EMNIST_CNN_Architecture_Experiments.ipynb), I explored how much spatial detail to preserve as the network gets deeper. For example, I compared three-layer CNNs with and without a second max-pooling step. I also varied the channel counts and tested data augmentation, learning-rate scheduling and global average pooling.

## Results

| Model | Best observed test accuracy |
|---|---:|
| MLP | 87.27% |
| CNN | 89.85% |

The highest-scoring CNN used two convolutional blocks with 32 and 64 channels, batch normalization, max pooling and dropout. Several settings changed across experiments, so the results don't isolate how much each change contributed.

I checked test accuracy during training and compared the best scores across runs. For a more reliable comparison, I would use a separate validation split to choose architectures and checkpoints, then evaluate the selected models on the test set across multiple random seeds.

## Running the notebooks

Open either notebook in Jupyter or VS Code with a Python environment that includes PyTorch, Torchvision, NumPy, Pandas and Matplotlib. Both notebooks download EMNIST Balanced through `torchvision.datasets.EMNIST`. The dataset contains 112,800 training images and 18,800 test images, each a 28 × 28 grayscale image.
