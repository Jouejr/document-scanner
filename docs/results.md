# Results

## Synthetic set (`python make_samples.py -n 30 -o samples30 && python evaluate.py samples30`)

| Set | Images | Detected (≤ 10 px) | Mean corner error |
|-----|--------|--------------------|-------------------|
| Synthetic: cast + shadow + noise | 30 | 30 (100 %) | 0.75 px |
| of which one corner occluded | 10 | 10 (100 %) | 0.4–3.1 px |

The occluded corners failed (18–20 px error) before step 5, the RANSAC side refinement, was added. That stage is what fixed them.

## Real phone photos (fill in)

Label the true corners with `python scan.py img.jpg --manual` and save them in `data/real/ground_truth.json`, in the same format as `samples/ground_truth.json`. Then run `python evaluate.py data/real`.

| Condition | Images | Detected | Mean error (px) | Notes |
|-----------|--------|----------|-----------------|-------|
| Dark desk, daylight | | | | |
| Light desk | | | | |
| Tungsten / warm light | | | | |
| Steep angle (> 45°) | | | | |
| ID card | | | | |
| Finger on a corner | | | | |
