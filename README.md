# Brain Tumor MRI Classifier

An educational demo that classifies an uploaded brain MRI image into one of four labels using an ONNX image classifier and Gradio.

> **Not for medical diagnosis.** Model predictions can be wrong. Do not use this demo to make medical decisions.

## Run locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Open the local address printed by Gradio (normally `http://127.0.0.1:7860`).

## Model

The app loads `brain_tumor_classifier.onnx`. It expects 224×224 RGB images and returns scores for these classes, in order:

1. Glioma
2. Meningioma
3. No Tumor
4. Pituitary

The model was trained with the public [BDNeuro-MRI dataset release](https://data.mendeley.com/datasets/zwr4ntf94j/9). Dataset images are not included in this repository. Refer to the source page for its terms and attribution; do not redistribute the images from this repository.

## Evaluation

On the dataset's 889-image held-out test split, this checkpoint reached **82.6% accuracy**. Per-class recall was 84% for glioma, 62% for meningioma, 86% for no tumor, and 98% for pituitary. Meningioma errors remain substantial, and performance on other scanners, hospitals, and image types may differ.

These results are from a research dataset split and are not clinical validation.

## Acknowledgements

- [BDNeuro-MRI dataset, Mendeley Data](https://data.mendeley.com/datasets/zwr4ntf94j/9)
- [Gradio](https://www.gradio.app/)
- [ONNX Runtime](https://onnxruntime.ai/)
