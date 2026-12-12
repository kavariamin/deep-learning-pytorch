# Deep Learning in PyTorch: from MLPs to Variational Autoencoders

Five hands-on projects that build up deep learning step by step in **PyTorch**: training and regularizing MLPs, then CNNs, RNNs, Transformers and generative models.

Completed as part of the *Deep Learning* course (MSc Cybersecurity, University of Padova).

![python](https://img.shields.io/badge/python-3.10+-blue) ![pytorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![numpy](https://img.shields.io/badge/NumPy-013243?logo=numpy)

| # | Project | Topics | Data | Result |
|---|---|---|---|---|
| 01 | [Training & regularization](01-training-and-regularization/) | Custom activation functions, overfitting on purpose, L1/L2 regularization, class-imbalance oversampling | CoLA (grammatical acceptability) | Compared baseline vs. regularized models |
| 02 | [CNN image classification](02-cnn-image-classification/) | Conv layers, parameter counting, filter visualization, hyper-parameter tuning, data augmentation | SVHN (street-view digits) | **88.3 % test accuracy** |
| 03 | [RNN & Transformer sentiment](03-rnn-transformer-sentiment/) | Embeddings, vanilla RNN vs. LSTM/GRU, word-embedding similarity, Transformer encoder | IMDB reviews (50k) | **83.8 % test accuracy** |
| 04 | [Autoencoders](04-autoencoders/) | SVD baseline, shallow linear/non-linear AEs, deep AE, denoising AE | Images | Test reconstruction MSE **0.009** |
| 05 | [Variational Autoencoder](05-variational-autoencoder/) | Reparameterization trick, ELBO (reconstruction + KL), latent-space sampling and interpolation | MNIST | Generates new digits from latent space |

## Highlights

- **Experiment hygiene.** Fixed seeds, train/validation/test splits, learning curves, and comparisons against a baseline.
- **Model analysis, not just training.** Visualizing learned CNN filters, inspecting embedding neighbourhoods, comparing SVD with autoencoders, and sampling from a VAE's latent space.

## Running

Every notebook is self-contained and downloads its own data.

```bash
pip install torch torchvision numpy matplotlib scikit-learn skorch datasets
jupyter lab
```

The notebooks were developed on Google Colab, and a GPU runtime is recommended for 02–05. You can open any of them directly in Colab with:
`https://colab.research.google.com/github/kavariamin/deep-learning-pytorch/blob/main/<path-to-notebook>`

## Acknowledgements

The assignment structure and starter code come from the Deep Learning course by Prof. Alessandro Sperduti, Prof. Nicolò Navarin and Prof. Luca Pasa (University of Padova). The completed sections, experiments and analysis are my own.
