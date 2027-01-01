# Week 02 - Preprocessing

Splits the data by patient, resizes to 224 x 224, normalizes the intensity and augments the training images.

- `Week02_Preprocessing.ipynb`: the preprocessing
- `results/manifests/`: train, validation and test lists
- `results/before_after_grid.png`: images before and after preprocessing
- `results/preprocessing_config.json`, `submission_report.md`: settings and counts

| Split | Patients | Slices |
|---|---|---|
| train | 135 | 1627 |
| validation | 29 | 343 |
| test | 30 | 328 |
