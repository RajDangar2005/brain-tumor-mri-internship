# Brain Tumor Detection, Classification and MRI Image Segmentation

Internship project at BrainyBeam. The work is arranged in one folder per week.

| Week | Work | Notebook |
|---|---|---|
| 01 | Dataset audit | [Week01_Dataset_Audit.ipynb](week-01/Week01_Dataset_Audit.ipynb) |
| 02 | Patient-wise split, resizing, normalization, augmentation | [Week02_Preprocessing.ipynb](week-02/Week02_Preprocessing.ipynb) |
| 03 | Class counts, mask sizes, intensity, unusual slices | [Week03_Data_Analysis.ipynb](week-03/Week03_Data_Analysis.ipynb) |

## Dataset

[Figshare brain tumor dataset](https://figshare.com/articles/dataset/brain_tumor_dataset/1512427) by Jun Cheng: T1-weighted contrast-enhanced MRI with three tumor types (glioma, meningioma, pituitary).
The MRI files are not in this repository because of their size. Download them and extract them to `D:\figshare_data`, or change the paths at the top of the notebooks.

## How to run

```
pip install -r requirements.txt
```

Run the notebooks in order: week 01, week 02, week 03. Each week uses the output of the week before it.
The notebooks read and write in `D:\BrainyBeam`.

## Known issues

- The local data has 2298 of the 3064 slices, because one zip file (767-1532) was not downloaded completely.
- Some patient IDs differ only in the last letter and may be the same patient. 9 of these are in more than one split, so the week 02 split has to be checked again.
