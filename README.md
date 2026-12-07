# FasalRakshak: Explainable Tomato Leaf Disease Detection

CSET400C Capstone Project, Bennett University · Guide: Dr Debjani Ghosh
Team: Kevendra Singh Parihar, Vansh Gahlyan, Ankur Dwivedi

A farmer uploads a photo of a tomato leaf and gets the disease name (10 PlantVillage classes), a confidence score, a Grad-CAM heatmap, and treatment advice in Hindi or English with voice. Below 60% confidence the app gives no diagnosis, asks for a retake and shows the Kisan Call Centre number (1800-180-1551).

## Submission contents

| # | Item | Link |
| --- | --- | --- |
| 1 | Plagiarism / similarity report | [plagiarism/](plagiarism/) |
| 2 | Project report | [PDF](report/FasalRakshak_Project_Report.pdf) · [Markdown](report/FasalRakshak_Project_Report.md) |
| 3 | Presentation (PPT) | [presentation/FasalRakshak_Presentation.pptx](presentation/FasalRakshak_Presentation.pptx) |
| 4 | Code | [code/](code/) · [how to run](code/HOW_TO_RUN.md) |
| 5 | Dataset | [dataset/README.md](dataset/README.md) |

## Code

- [`code/FasalRakshak_Milestone2.ipynb`](code/FasalRakshak_Milestone2.ipynb): full pipeline in Google Colab: data download, training (MobileNetV2), lab and field evaluation, Grad-CAM, 10 test cases, Gradio app.
- [`code/FasalRakshak_Demo.ipynb`](code/FasalRakshak_Demo.ipynb): loads the trained model and runs the app.
- [`code/results/`](code/results/): figures and [`results.json`](code/results/results.json) from the full GPU run (2 Dec 2026).

## Key results

| Measure | Lab (PlantVillage, 3,632 images) | Field (PlantDoc, 746 images) |
| --- | --- | --- |
| Accuracy | 93.2% | 25.3% |
| Macro F1 | 0.912 | 0.146 |
| "Not sure" (below 60%) | 3.9% | 16.6% |

Model: MobileNetV2, 2.27M parameters, 9.7 MB; 142 ms median inference on a T4 GPU; 0.29 s end to end.

## Tech stack

Python, TensorFlow/Keras, Grad-CAM, Gradio, gTTS. Planned deployment: Microsoft Azure.
