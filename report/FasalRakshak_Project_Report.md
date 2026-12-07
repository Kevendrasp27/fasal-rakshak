---
title: "FasalRakshak: Explainable Crop Disease Detection"
subtitle: "CSET400C Capstone Project Report"
---

# FasalRakshak: Explainable Crop Disease Detection — Project Report

## Project overview

|  |  |
| --- | --- |
| Course | CSET400C Capstone Project |
| Project | FasalRakshak: explainable tomato leaf disease detection with Hindi advice |
| Team | Kevendra Singh Parihar, Vansh Gahlyan, Ankur Dwivedi |
| Guide | Dr Debjani Ghosh, SCSET, Bennett University |

**Summary.** FasalRakshak is a working prototype. A farmer uploads a photo of a tomato leaf and gets the disease name, a confidence score, a heatmap showing which part of the leaf drove the decision, and treatment advice in Hindi or English with voice. The model is a MobileNetV2 network trained by transfer learning on 10 tomato classes. We test it twice: on unseen lab photos and on real-world field photos from a different dataset, and report both numbers honestly.

## Changes since Milestone-1

The Milestone-1 review said the proposal was not clear enough and relied on old research. We made four changes.

| Milestone-1 feedback | What we changed |
| --- | --- |
| Problem not clear | One-sentence problem statement and a narrower scope: one crop (tomato), 10 classes, leaf photos only |
| Research papers were old | Literature review rebuilt on 7 papers from 2023 to 2026 |
| Plan was too broad | Built and tested a working prototype instead of planning three crops |
| Claims without evidence | Every claim in this report is backed by a measured result, a test case or a screenshot |

**Problem statement.** Small farmers cannot identify tomato leaf diseases early and reliably, and published AI models that score about 99% on lab photos drop sharply on real field photos. FasalRakshak diagnoses a leaf from a phone photo, shows why, says when it is not sure, and reports its accuracy on field photos, not only lab photos.

## Finalized system requirements

Requirements are fixed for the tomato MVP. Each has a test case in the testing section.

**Functional requirements**

| ID | Requirement | Status |
| --- | --- | --- |
| FR1 | Accept a leaf photo by upload or camera, any size or format (JPG, PNG, grayscale) | Done |
| FR2 | Classify the leaf into 10 classes (9 diseases + healthy) with a confidence score and top-3 results | Done |
| FR3 | Show a Grad-CAM heatmap of the leaf region that drove the prediction | Done |
| FR4 | Give treatment advice in Hindi or English, prevention and low-cost steps first | Done |
| FR5 | Read the advice aloud (text-to-speech) | Done |
| FR6 | If confidence is below 60%, give no diagnosis; ask for a retake and show the Kisan Call Centre number (1800-180-1551) | Done |
| FR7 | Store diagnosis history | Planned for final |

**Non-functional requirements**

| ID | Requirement | Target |
| --- | --- | --- |
| NFR1 | Accuracy on unseen lab photos | at least 95% |
| NFR2 | Accuracy on real-world field photos | measured and reported; improve for final |
| NFR3 | Response time per photo | under 5 seconds |
| NFR4 | Model size, to run on low-cost cloud | under 15 MB |
| NFR5 | Usability | result in 2 taps; Hindi by default |
| NFR6 | Privacy | no login, no personal data stored |

## Literature review (2023–2026)

Recent work agrees on one point: models reach about 99% on lab photos but lose 25 to 50 points on field photos, and few studies test on field data at all. That gap is what FasalRakshak measures and targets.

| Paper | What they did | Key result | What we take from it |
| --- | --- | --- | --- |
| Kochhar et al., 2026, Discover Artificial Intelligence 6:358 | Three-tier system (CNN/VGG-16 models, Flask API, Flutter app) for 5 Indian crops, field photos from PAU Ludhiana | Server inference 0.5–3 s, under 5 s end to end; rice only 44% | Same cloud-API design works in India; small datasets hurt accuracy |
| Salman, Muhammad and Han, 2025, Frontiers in Plant Science 16:1522985 | Vision Transformer + Mixture of Experts trained on PlantVillage, tested on PlantDoc | 99.96% on PlantVillage, 74% on PlantDoc (ViT-Base 69%) | Even the newest models lose ~25 points in the field; field testing is essential |
| Assaduzzaman et al., 2025, MethodsX (XSE-TomatoNet) | EfficientNetB0 + squeeze-and-excitation for tomato leaves, with Grad-CAM, LIME, SHAP | 99.11% accuracy | Grad-CAM is an accepted way to explain tomato diagnoses |
| Kumar et al., 2025, arXiv:2508.10817 | Benchmarked 6 mobile CNNs on 101 classes mixing lab and in-the-wild photos | MobileNetV2: 3.4M parameters, 90.9%; EfficientNet-B1: 94.7% | MobileNetV2 is a sound small backbone for an MVP |
| Jelali, 2024, Frontiers in Plant Science 15:1493322 | Review of tomato disease detection studies that use real field data | Lab-only PlantVillage results are "overoptimistic"; few studies use field data | Report field accuracy separately |
| Khan et al., 2023, Frontiers in Plant Science 14:1308528 | Quantized MobileNetV3-small for edge devices | 99.5% on PlantVillage, about 0.93M parameters | Small models are enough for lab accuracy; future offline version |
| Ahmad, El Gamal and Saraswat, 2023, IEEE Access | Cross-dataset tests on 5 corn datasets, lab and field | Best generalization 81.6%; mixing lab and field data gave 77.5–80.3% | Next step: add field images to training |

**Gap we address.** Most recent tomato models report only lab accuracy, do not say when they are unsure, and give advice in English. FasalRakshak reports lab and field accuracy side by side, refuses to guess below 60% confidence, explains each result with Grad-CAM, and speaks Hindi.

## System architecture, module design and data design

The system has three parts: a browser app on the farmer's phone, a cloud service that runs the model, and storage for history (planned for the final). The API receives the photo, the model scores it, and the confidence check decides between advice and a retake request. Grad-CAM, advice and voice are added to the result before it goes back to the phone.

*The architecture, use-case, data flow and sequence diagrams are in the online version of this report: https://claude.ai/artifact/VcS2hBv1jAmbxuT3bKq1ky*

**Modules**

| Module | Input | Output | Owner |
| --- | --- | --- | --- |
| M1 Data pipeline | PlantVillage, PlantDoc images | Train, validation, test and field sets (224 × 224, augmented) | Vansh Gahlyan |
| M2 Model | 224 × 224 image | 10 class probabilities | Vansh Gahlyan |
| M3 Explainability | Image + model | Grad-CAM heatmap overlay | Vansh Gahlyan |
| M4 Decision and advice | Probabilities, language | Diagnosis or retake message; Hindi/English advice | Ankur Dwivedi |
| M5 Voice | Advice text | MP3 audio | Ankur Dwivedi |
| M6 Web app and API | Photo from browser | Result page | Kevendra Singh Parihar |
| M7 Cloud deployment and storage | Model file, requests | Hosted API, stored history | Kevendra Singh Parihar |

**Data design.** The MVP stores nothing about the user. For the final version, two stores are planned.

*Diagnosis record (Azure Cosmos DB, one document per diagnosis)*

| Field | Type | Example |
| --- | --- | --- |
| id | string (UUID) | 7f3c… |
| created_at | ISO date-time | 2026-12-01T10:15:00Z |
| crop | string | tomato |
| predicted_class | string | Early blight |
| confidence | number 0–1 | 0.93 |
| top3 | list of {class, probability} | [...] |
| language | string | hi |
| image_url | string, only if user consents | Blob Storage link |
| user_says_correct | boolean or empty | true |

*Advice table (stored with the app)*: class_key, name_en, name_hi, advice_en, advice_hi.

*Model files*: fasal_rakshak_tomato.keras (trained model) and results.json (class names and test results).

## Technology implementation and working MVP

The MVP runs end to end: photo in, diagnosis, heatmap, and spoken Hindi advice out. It is built in Python on Google Colab (T4 GPU) and served as a web app through a public Gradio link.

| Layer | Technology | Why |
| --- | --- | --- |
| Dataset (training) | PlantVillage (official GitHub copy), 10 tomato classes, 18,160 photos | Largest public labelled tomato leaf set |
| Dataset (field test) | PlantDoc, tomato folders, real-world photos | Independent field photos never used in training |
| Model | MobileNetV2 (ImageNet weights), transfer learning, TensorFlow/Keras | Small (about 2.3M parameters), fast on CPU |
| Training | 4 epochs frozen backbone (lr 1e-3), then 4 epochs fine-tuning the top 30 layers with BatchNorm kept frozen (lr 1e-4); augmentation: flips, rotation, zoom, contrast, brightness. Training took 20.1 minutes on a T4 GPU | Augmentation mimics field conditions |
| Explainability | Grad-CAM on the last convolution layer | Shows the leaf region behind each prediction |
| App | Gradio web UI: upload or camera, language switch, results, heatmap, audio | Works in any phone browser, no install |
| Voice | gTTS (Google Text-to-Speech), Hindi and English | Reaches farmers who read little |
| Cloud (final) | Microsoft Azure: model API on Azure App Service or Container Apps, photos in Blob Storage, history in Cosmos DB | Scales on demand; student credits cover cost |

**Data split.** The 18,160 tomato images are split at random but stratified by class (seed 42): 12,712 training (70%), 1,816 validation (10%) and 3,632 test (20%). The test images are never seen during training. The 746 PlantDoc tomato field photos are a second, independent test set.

**How a diagnosis works.**

1. The photo is converted to RGB and resized to 224 × 224.
2. MobileNetV2 returns a probability for each of the 10 classes.
3. Grad-CAM produces a heatmap from the last convolution layer's gradients.
4. If the top probability is at least 60%, the app shows the disease and its advice; otherwise it asks for a retake and shows the Kisan Call Centre number.
5. The advice text is converted to speech in the chosen language.

The notebook with all code is `code/FasalRakshak_Milestone2.ipynb`.

## Test cases and validation results

**Model results.** The model scores 93.2% on unseen lab photos but only 25.3% on real field photos, a gap of 68 points. These numbers come from the full GPU run of the notebook on 2 December 2026 (`code/results/results.json`).

| Measure | Lab test (PlantVillage) | Field test (PlantDoc) |
| --- | --- | --- |
| Images tested | 3,632 | 746 |
| Accuracy | 93.2% | 25.3% |
| Macro F1 | 0.912 | 0.146 |
| Photos below 60% confidence (app says "not sure") | 3.9% | 16.6% |
| Accuracy on photos the app did answer | — | 26.2% |
| Inference time per image (median, T4 GPU) | 142 ms | — |

**What the numbers show.**

- **Lab:** final validation accuracy was 93.8% and test accuracy 93.2%, just under the 95% target (NFR1). The weakest classes were Target spot (F1 0.806), Early blight (0.811) and Spider mites (0.842). The best were Yellow leaf curl (0.992) and Healthy (0.973).
- **Field:** accuracy falls to 25.3%. This matches the recent papers, where PlantVillage-trained models lose 25 to 50 points or more on field photos. PlantDoc has no Target spot photos and only 2 Spider mite photos, so field scores cover 9 classes.
- **The 60% rule helps only a little in the field.** It rejects 16.6% of field photos, but accuracy on the rest is still 26.2%. On field photos the model is often confidently wrong.
- **Other requirements met:** the model file is 9.7 MB (NFR4, under 15 MB), with 2.27M parameters. End-to-end time per photo was 0.29 s (NFR3, under 5 s).

**Functional test cases.** All run automatically in notebook cell 9.

| ID | Test | Expected | Result |
| --- | --- | --- | --- |
| TC1 | Valid tomato leaf photo | Diagnosis with top-3 classes | Pass (Septoria leaf spot, correct) |
| TC2 | Probability output | Each value 0–1, sum 1 | Pass (sum = 1.0000) |
| TC3 | Very large photo (4000 × 3000) | Resized and diagnosed | Pass |
| TC4 | Grayscale photo | Converted and diagnosed | Pass |
| TC5 | PNG with transparency (RGBA) | Handled without error | Pass |
| TC6 | Hindi selected | Advice in Devanagari | Pass |
| TC7 | Grad-CAM heatmap | Same size as input (224 × 224) | Pass |
| TC8 | End-to-end speed | Under 5 seconds | Pass (0.29 s) |
| TC9 | Random noise image (not a leaf) | Observe confidence and fallback | Ran, but found a problem: 97% confidence, the app named a disease |
| TC10 | Advice coverage | All 10 classes have Hindi and English advice | Pass |

9 of 10 tests pass. TC9 runs without error, but it shows that a high confidence score does not mean the photo is a leaf. A leaf / not-leaf check is planned.

## Risk analysis

| Risk | Status now | Mitigation |
| --- | --- | --- |
| Low accuracy on field photos | Confirmed: field accuracy 25.3% vs lab 93.2% | Add PlantDoc field images to training; background removal; report both numbers |
| Wrong diagnosis harms the crop | Reduced | 60% confidence threshold, retake advice, Kisan Call Centre fallback, advisory disclaimer |
| Non-leaf or poor photos | Confirmed by TC9: a random-noise image got 97% confidence and a disease name | Add a leaf / not-leaf check before diagnosis; keep photo tips in the app |
| Demo link expires (Gradio link lasts 72 hours) | Open | Move to Azure |
| Advice accuracy | Open | Advice follows general integrated pest management guidance; to be checked with a KVK expert |
| Cloud cost | Low | Small model, Azure student credits, scale-to-zero hosting |

## Screenshots and demo evidence

All figures come from the full GPU run on 2 December 2026. The app screenshots come from the demo notebook, which loads the same trained model.

![Figure 1. Training curves: accuracy and loss over 8 epochs. The dashed line marks the start of fine-tuning. Validation accuracy ends at 93.8%.](../code/results/fig_training_curves.png)

![Figure 2. Lab confusion matrix on 3,632 unseen PlantVillage photos (93.2% accuracy). The biggest error is 68 Spider mite photos predicted as Target spot.](../code/results/fig_confusion_lab.png)

![Figure 3. Field confusion matrix on 746 PlantDoc real-world photos (25.3% accuracy).](../code/results/fig_confusion_field.png)

![Figure 4. The lab-to-field gap: accuracy and macro-F1 drop from 93.2% and 91.2% in the lab to 25.3% and 14.6% in the field.](../code/results/fig_lab_vs_field.png)

![Figure 5. Grad-CAM examples: two lab photos and two field photos. The bottom row shows where the model looked; red means more important.](../code/results/fig_gradcam.png)

![Figure 6. App, Hindi result: a Septoria leaf spot photo diagnosed at 100% confidence, with top 3 classes, heatmap, Hindi advice, disclaimer and voice player.](../code/results/app_hindi.png)

![Figure 7. App, English result: the same photo with English selected.](../code/results/app_english.png)

![Figure 8. App, "not sure" case: a photo that is not a leaf gets only 51% confidence. Below the 60% threshold the app gives no diagnosis, asks for a retake and shows the Kisan Call Centre number.](../code/results/app_not_sure.png)

## Completed work and future work

**Completed**

- Finalized functional and non-functional requirements
- Architecture, module, data design, use-case, sequence and DFD diagrams
- Trained tomato disease model (10 classes) with lab and field evaluation
- Grad-CAM explanations for every prediction
- Working web app: upload or camera, Hindi and English advice, voice, low-confidence fallback
- 10 automated test cases
- Literature review updated to 2023–2026

**Future work**

| Work | Why |
| --- | --- |
| Add PlantDoc field images to training and re-test | Close the lab-to-field gap |
| Deploy the model API on Azure with Blob Storage and Cosmos DB | Permanent link instead of a 72-hour demo link |
| Diagnosis history (FR7) | Farmers can track a disease over time |
| Wider user testing with farmers and a KVK expert review of advice | Real feedback and safe advice |
| Leaf / not-leaf check before diagnosis | TC9: a noise image got 97% confidence |
| Optional: add potato | Second crop |

## References

1. Kochhar, A., Narang, G., Patel, S., Kaur, H., Singla, C., Pateriya, B. and Galdelli, A. (2026). A three-tier deep learning framework with mobile application integration for multicrop disease diagnosis. *Discover Artificial Intelligence*, 6, 358. https://iris.univpm.it/retrieve/503bac6f-261e-4c45-9f98-54e1db7f5b0f/Kochhar_A%20three-tier%20deep%20learning_VoR_2026.pdf
2. Salman, Z., Muhammad, A. and Han, D. (2025). Plant disease classification in the wild using vision transformers and mixture of experts. *Frontiers in Plant Science*, 16, 1522985. https://www.frontiersin.org/articles/10.3389/fpls.2025.1522985/full
3. Assaduzzaman, M., Bishshash, P., Nirob, M. A. S., Al Marouf, A., Rokne, J. G. and Alhajj, R. (2025). XSE-TomatoNet: An explainable AI based tomato leaf disease classification method using EfficientNetB0 with squeeze-and-excitation blocks and multi-scale feature fusion. *MethodsX*. https://library.kab.ac.ug/Record/doaj-art-62c2da52422f4fc39c19fa437d43144c/Description
4. Kumar, A., Monga, H. P., Brahma, T., Kalra, S. and Sherif, N. (2025). Mobile-Friendly Deep Learning for Plant Disease Detection: A Lightweight CNN Benchmark Across 101 Classes of 33 Crops. arXiv:2508.10817. https://arxiv.org/abs/2508.10817
5. Jelali, M. (2024). Deep learning networks-based tomato disease and pest detection: a first review of research studies using real field datasets. *Frontiers in Plant Science*, 15, 1493322. https://pmc.ncbi.nlm.nih.gov/articles/PMC11543466/
6. Khan, A. T., Jensen, S. M., Khan, A. R. and Li, S. (2023). Plant disease detection model for edge computing devices. *Frontiers in Plant Science*, 14, 1308528. https://frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1308528/pdf
7. Ahmad, A., El Gamal, A. and Saraswat, D. (2023). Toward Generalization of Deep Learning-Based Plant Disease Identification Under Controlled and Field Conditions. *IEEE Access*. https://docs.lib.purdue.edu/fund/58
8. Datasets: PlantVillage (GitHub copy, spMohanty/PlantVillage-Dataset) and PlantDoc (https://github.com/pratikkayal/PlantDoc-Dataset).
