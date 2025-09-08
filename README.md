# Machine Learning Course Project (2023467)

This repository contains Jupyter notebooks and datasets for a Machine Learning course project focused on:

- Audio and image compression benchmarking
- Emotion recognition from speech and images

The `data/` directory contains large datasets (audio, images) used by the notebooks. To keep the repository lightweight, `data/` is ignored from version control.

## Repository Structure

- `2023467_a1 .ipynb`: Main project notebook
- `changerollno_a1.ipynb`: Utility/alternate notebook
- `data/`: Datasets (ignored in git)
  - `audiocomp/`: WAV/MP3/FLAC samples
  - `emotion/`: Speech files and derived images with labels (`dataset_metadata.csv`)
  - `imagecomp/`: Image sets in TIFF/JPEG/PNG
  - `Iris.csv`: Classic Iris dataset

## Environment

Recommended environment:

- Python 3.9+
- Jupyter Notebook or JupyterLab
- Common scientific Python stack: `numpy`, `pandas`, `matplotlib`, `scikit-learn`, and audio/image processing libs as needed (`librosa`, `Pillow`, `scikit-image`)

You can create a minimal environment with:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install numpy pandas matplotlib scikit-learn librosa pillow scikit-image jupyter
```

## How to Run

1. Place data under `data/` following the structure above. (Data is not tracked in git.)
2. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
3. Open the notebook `2023467_a1 .ipynb` and run cells top-to-bottom.

## Notes

- Results (e.g., accuracy, PSNR/SSIM, confusion matrices) depend on the local environment and may vary slightly.
- Large datasets are intentionally excluded from the repository to keep clone times reasonable.
- If you need small sample data for demonstration, add a `data_samples/` directory and update the notebook paths accordingly.
