# Dataset

Raw images are **not** stored in this repository (they are large and owned by their creators). The notebook downloads them automatically from the sources below.

| Use | Dataset | Subset used | Images | Source |
| --- | --- | --- | --- | --- |
| Training, validation, lab test | PlantVillage | 10 tomato classes (9 diseases + healthy), colour images | 18,160 (12,712 train / 1,816 val / 3,632 test, stratified, seed 42) | https://github.com/spMohanty/PlantVillage-Dataset |
| Field test (never used in training) | PlantDoc | Tomato folders (real-world photos) | 746 | https://github.com/pratikkayal/PlantDoc-Dataset |

## Classes

Bacterial spot, Early blight, Late blight, Leaf mold, Septoria leaf spot, Spider mites, Target spot, Yellow leaf curl virus, Mosaic virus, Healthy.

PlantDoc has no Target spot photos and only 2 Spider mite photos, so the field scores cover 9 classes.

## Citations

- Hughes, D. P. and Salathé, M. (2015). An open access repository of images on plant health to enable the development of mobile disease diagnostics. arXiv:1511.08060. (PlantVillage)
- Mohanty, S. P., Hughes, D. P. and Salathé, M. (2016). Using deep learning for image-based plant disease detection. *Frontiers in Plant Science*, 7, 1419. https://doi.org/10.3389/fpls.2016.01419
- Singh, D., Jain, N., Jain, P., Kayal, P., Kumawat, S. and Batra, N. (2020). PlantDoc: A Dataset for Visual Plant Disease Detection. CoDS-COMAD 2020. arXiv:1911.10317. https://arxiv.org/abs/1911.10317

## Licenses

Both datasets are public research datasets used here for academic, non-commercial purposes. The terms of use are those stated in each source repository (see the LICENSE / README in the links above); please check them before reusing the images.

## How the data is loaded

See `code/HOW_TO_RUN.md` and `code/FasalRakshak_Milestone2.ipynb`, which clones both repositories, keeps only the tomato classes and builds the splits.
