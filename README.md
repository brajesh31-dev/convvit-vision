# ConvViT Vision

[Brajesh Kumar](https://github.com/brajesh31-dev) | [Project repository](https://github.com/brajesh31-dev/convvit-vision)

[Open the notebook](cnn-vision-transformer.ipynb) to compare two pretrained image classifiers on HAM10000. EfficientNet-B0 is the CNN baseline and ViT-Small uses 16 x 16 patches. The notebook trains the models separately and compares their predictions across seven skin lesion classes.

## Run on Kaggle

1. Import `cnn-vision-transformer.ipynb` into Kaggle. Attach [Skin Cancer MNIST HAM10000](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000).
2. Check that `/kaggle/input/skin-cancer-mnist-ham10000/` contains `HAM10000_metadata.csv`, `HAM10000_images_part_1/` and `HAM10000_images_part_2/`.
3. Enable internet access for the package installation and pretrained weights. Select a GPU if available and run the cells in order.

## Run locally

From PowerShell with Python 3.11 installed, run

```powershell
git clone https://github.com/brajesh31-dev/convvit-vision.git
cd convvit-vision
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt jupyterlab
.\.venv\Scripts\python.exe -m jupyterlab cnn-vision-transformer.ipynb
```

Extract the dataset with the layout above. In a working copy of the notebook, replace every occurrence of `/kaggle/input/skin-cancer-mnist-ham10000` with your local dataset directory using forward slashes. The inference cells also use absolute paths. Run all cells with the virtual environment kernel.

## Read the results

The notebook resizes images to 224 x 224 and uses a stratified 70/15/15 train, validation and test split. Class-weighted cross-entropy gives rare diagnoses more weight during training. Macro-F1 gives each class equal weight during evaluation.

The training loops save checkpoints in the working directory. Review the test metrics and normalized confusion matrices for each model. The combined chart uses fixed values from a previous run. Update its `results` dictionary to plot your own scores.
