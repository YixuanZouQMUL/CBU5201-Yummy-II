# CBU5201 Yummy Dataset II (2026/27)

An anonymised, student-contributed food-image dataset for the CBU5201 Machine Learning mini-project. The primary task is image-based classification into `vegan`, `vegetarian`, and `non_vegetarian`.

This course dataset and mini-project build on the [MLEnd Datasets initiative](https://mlenddatasets.github.io/), particularly [MLEnd Yummy](https://mlend.readthedocs.io/en/latest/#mlend-yummy), developed by the Data Science and AI Teaching Group at Queen Mary University of London. The images in this repository were collected separately by CBU5201 students.

## Download and layout

The [v1.0.0 image release](https://github.com/YixuanZouQMUL/CBU5201-Yummy-II/releases/tag/v1.0.0) contains five ZIP parts and `release_manifest.json`. The [v1.1.0 metadata release](https://github.com/YixuanZouQMUL/CBU5201-Yummy-II/releases/tag/v1.1.0) contains the current spreadsheet and fixed benchmark split. Run the [mini-project notebook](CBU5201_Mini_Project_Stage2_Report_Template_2627.ipynb) to download and verify both automatically. The image download is approximately 8.4 GB; the notebook caches it for later runs.

After extraction:

```text
image_descriptions_3class_v1_1.xlsx
CBU5201_Yummy_II_Stage2_Dataset/
  000001.jpg
  ...
```

The spreadsheet has one row per image, matched by `image_filename`. It contains 5,235 rows and 5,235 images. `image_id` is a stable identifier and is not necessarily consecutive. `student_index` is an anonymous contributor identifier.

## Labels and benchmark

`Diet` uses three labels: `non_vegetarian` (3,799), `vegetarian` (885), and `vegan` (551). `Healthiness rating` and `How much did you like it?` retain the original student-entered values. Each has 26 distinct entries in this version, including spelling variants, ordinal scores, and short comments. `Home / restaurant` and `Cuisine` remain free-text descriptions.

`Benchmark_A` is a fixed contributor-disjoint split: 4,328 `Train` images and 907 `Test` images. The dataset and labels were contributed by students and have not been independently verified; some labels or images may be imperfect.

The image-only task has an inherent limitation: ingredients and preparation methods are often not visible in a photograph. Results should be interpreted as predictions of the recorded labels, not as verified dietary advice.
