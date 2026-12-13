# KiTS23 CT slice spacing

A paired comparison of TotalSegmentator on 20 KiTS23 CTs at original and doubled axial spacing. Both predictions are scored on the original scan grid against the KiTS23 kidney-and-masses reference. Each scan has one condition pair.

## Cases and comparison

`case_manifest.csv` lists the two resource-check cases and 18 added cases. A fixed seed of 42 selected the added cases from 369 non-pilot images at or below 100 MB compressed. The size limit reflects the memory and storage available for this Mac run. The primary comparison uses the 18 added cases. A summary for all 20 is also included.

The notebook averages neighboring CT slices to double their spacing, runs the same 6 mm TotalSegmentator `fastest` preset on CPU, and scores the masks after nearest-neighbor resampling back to the original grid. Model call times include checkpoint loading, preprocessing by the model, and prediction. A paired bootstrap resamples cases to describe the uncertainty in each mean difference. The KiTS23 reference includes kidney, tumor, and cyst. The model mask combines kidney and cyst predictions, so the scores describe agreement with that reference for this paired test.

The data are released under CC BY-NC-SA 4.0. Spatial spacing is treated as millimeters using the same convention as the KiTS23 evaluator. [KiTS23 dataset](https://kits-challenge.org/kits23) · [Evaluation code](https://github.com/neheller/kits23/blob/main/kits23/evaluation/metrics.py) · [TotalSegmentator](https://github.com/wasserth/TotalSegmentator)

## Results on the MacBook Air M2

| Metric, 18 added pairs | Original | Wider | Mean difference and 95% case bootstrap interval |
| --- | ---: | ---: | ---: |
| Model time (s) | 14.27 | 12.17 | -2.10 [-3.52, -0.83] |
| 3D Dice | 0.8547 | 0.8443 | -0.0104 [-0.0139, -0.0067] |
| Absolute volume error (mL) | 131.37 | 131.81 | +0.44 [-3.85, +5.38] |

The 40 timed CPU calls took 516.5 seconds. Peak notebook kernel RSS through scoring was 4.16 GiB. Dice decreased in 15 of the 18 added cases. All 40 estimates were below their reference volumes. The interval for the change in absolute volume error included zero.

![Paired changes after doubling CT slice spacing](results/paired_differences.png)

## Run the notebook

1. Open this folder in PyCharm and select a Python 3.11 interpreter with the packages in `requirements.txt`.
2. Open [KiTS23_CT_Spacing.ipynb](KiTS23_CT_Spacing.ipynb), set the working directory to this folder, and use **Run All**.
3. The notebook retrieves missing CTs, masks, and model weights. It checks every input CT and reference mask against its recorded SHA-256 checksum, including files already on disk. The repository includes the executed notebook, the case manifest, the score tables, and the figures. The notebook stores its input files in `data/` and its model weights in `.totalseg/`.

[Per-scan metrics](results/metrics.csv) · [Paired differences](results/differences.csv) · [Summary](results/summary.csv) · [Comparison plot](results/paired_differences.png) · [Example masks](results/overlays.png)

The slice overlays in `results/overlays.png` and the notebook adapt images and reference masks from the KiTS23 challenge organizers. Display windowing and reference and prediction contours were added. The adapted overlays are shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). [KiTS23 source and attribution](https://kits-challenge.org/kits23/)
