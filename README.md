# CBU5201 Yummy Dataset II (2026/27)

An anonymised, student-contributed food-image dataset for the CBU5201 Machine Learning mini-project. The primary task is image-based classification into `vegan`, `vegetarian`, and `non_vegetarian`.

## Download and layout

The [v1.0.0 release](https://github.com/YixuanZouQMUL/CBU5201-Yummy-II/releases/tag/v1.0.0) contains five ZIP parts and `release_manifest.json`. Download **all five** parts and extract them into the same folder, or run the [mini-project notebook](CBU5201_Mini_Project_Stage2_Report_Template_2627.ipynb), which downloads and verifies the parts automatically. The full download is approximately 8.4 GB, and the notebook caches it for later runs on the same computer.

After extraction:

```text
image_descriptions_3class.xlsx
CBU5201_Yummy_II_Stage2_Dataset/
  000001.jpg
  ...
```

The spreadsheet has one row per image, matched by `image_filename`. It contains 5,235 rows and 5,235 images. `image_id` is a stable identifier and is not necessarily consecutive. `student_index` is an anonymous contributor identifier.

## Labels and benchmark

`Diet` uses three labels: `non_vegetarian` (3,799), `vegetarian` (885), and `vegan` (551). `Healthiness rating` uses `very unhealthy`, `unhealthy`, `neutral`, `healthy`, and `very healthy`. `How much did you like it?` uses `strongly dislike`, `dislike`, `neutral`, `like`, and `strongly like`. These three fields were standardised from student entries; original free-text variants are not included in the published table. `Home / restaurant` and `Cuisine` remain free-text descriptions, including canteen and restaurant names.

`Benchmark_A` is a fixed contributor-disjoint split: 4,187 `Train` images and 1,048 `Test` images. Use `Train` for model development and make any validation split by `student_index`. Evaluate the final model on the fixed `Test` set. The dataset and labels were contributed by students and have not been independently verified; some labels or images may be imperfect.

If you consider an image unsuitable for training, list its `image_id` and reason in the notebook's `EXCLUSIONS` cell. Exclude it from training only. Do not delete files from the shared dataset or remove images from the fixed test set. This preserves a reproducible benchmark for marking. A separately reported sensitivity analysis may use a different subset.

## Submission and marking

Run the notebook from a fresh kernel, save outputs, and submit the completed notebook, trained model or model package, and short presentation video according to the course instructions on QMplus. Use relative paths for your own files and state any extra software dependencies. The shared dataset should not be included in your submission. Markers can download it once and reuse the local cache when running multiple notebooks.

The image-only task has an inherent limitation: ingredients and preparation methods are often not visible in a photograph. Results should be interpreted as predictions of the recorded labels, not as verified dietary advice.
