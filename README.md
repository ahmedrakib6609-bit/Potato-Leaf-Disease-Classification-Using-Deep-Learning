# Comparative Evaluation of Lightweight CNN and Hybrid Vision Transformer Models for Potato Leaf Disease Classification

We compare **8 deep learning models** for classifying potato leaves into **Early Blight, Late Blight, Healthy**
using the potato subset of PlantVillage (2152 images), plus a real-world field-image test.

## Repository structure
| Folder | Contents |
|---|---|
| `proposal/` | Project proposal (PDF) |
| `dataset/PlantVillage_Potato/` | 3 classes: Early_blight (1000), Late_blight (1000), healthy (152) |
| `dataset/real_world_images/` | Real field images used for the generalization test |
| `code/` | Colab notebooks and result figures (graphs, confusion matrices) |
| `presentation/` | Presentation slides (PPTX) |
| `paper/` | IEEE conference paper: LaTeX source (`latex/`) and `Paper_LaTeX.zip` |

## Models and notebooks
| Model | Notebook |
|---|---|
| Custom CNN, ResNet50, VGG16, SE-MobileNetV2 | `code/CustomCNN_ResNet50_VGG16_SE-MobileNetV2/4model.ipynb` |
| MobileNetV2 | `code/MobileNetV2/MobileNetV2_e15.ipynb` |
| EfficientNetB0 | `code/EfficientNetB0/EfficientNetB0_e15.ipynb` |
| DenseNet121 | `code/DenseNet121/DenseNet121_e15.ipynb` |
| FastViT-T8 | `code/FastViT-T8/FastViT_T8_e15.ipynb` |

## How to run
1. Open a notebook in Google Colab.
2. Upload `dataset/PlantVillage_Potato` to Google Drive and set `dataset_path`
   (default in notebooks: `/content/drive/MyDrive/PlantVillage/`).
3. Upload `dataset/real_world_images` to Drive as `test_images` for the field-image test.
4. Run all cells (GPU runtime recommended).

## Dataset source
PlantVillage dataset (potato classes only). Real-world images are field photos collected for testing.

## Paper
Build `paper/latex/main.tex` on Overleaf .

## Author
Md. Rakib Ahmed  
Md. Abdullah Miah   
North East University Bangladesh (NEUB),  
Dept. of CSE, Sylhet, Bangladesh

## Supervisor
Razorshi Prozzwal Talukder (Lecturer, CSE)  
North East University Bangladesh (NEUB),  
Dept. of CSE, Sylhet, Bangladesh
