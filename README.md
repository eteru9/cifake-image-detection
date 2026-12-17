# AI-Generated Image Detection on CIFAKE

CECS 456 Project 1, by Anthony Moctezuma (individual project).

A small CNN trained from scratch to label 32x32 images as real or AI-generated. It is tested on clean, JPEG-compressed, and blurred images.

## Run in Google Colab

1. In Colab, choose File > Upload notebook and pick `cifake_simple.ipynb`.
2. Choose Runtime > Change runtime type > T4 GPU.
3. Check that section 1 says `QUICK = False`.
4. Choose Runtime > Run all. The dataset downloads automatically, then training and evaluation both run in the notebook.

## Run locally

    pip install -r requirements.txt
    jupyter notebook cifake_simple.ipynb

To use an existing copy of the data, set the `CIFAKE_DIR` environment variable to the folder that contains `train/` and `test/`. A GPU is recommended.

## Outputs

The real results are saved in `results/`. `QUICK = True` is a short test that saves to `results_quick/`. The random seed is 456, but small differences between machines are expected.

## Sources

- CIFAKE: J. J. Bird and A. Lotfi, "CIFAKE: Image Classification and Explainable Identification of AI-Generated Synthetic Images," IEEE Access, 2024. https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images
- The real images come from CIFAR-10: A. Krizhevsky, "Learning Multiple Layers of Features from Tiny Images," 2009.
