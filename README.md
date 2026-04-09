# ConveyCheck - Belt Damage Detection

ConveyCheck is an anomaly-detection pipeline for conveyor belt surface inspection.
It learns normal belt texture from training images and then highlights possible damage regions on new images.

## Features

- ROI-based processing using belt polygon labels.
- ResNet feature extraction + memory bank anomaly scoring.
- Auto-generated bounding boxes for detected anomaly regions.
- Output as both annotated images and JSON coordinates.

## Project Structure

```text
.
|-- train.py             # Builds model artifacts (memory bank + threshold)
|-- pipeline.py          # Runs inference and writes outputs
|-- ripix_utils.py       # Shared utility functions
|-- requirements.txt
|-- train/
|   `-- train/
|       |-- images/
|       `-- labels/
`-- README.md
```

## Requirements

- Python 3.9+
- pip

Install dependencies:

```bash
pip install -r requirements.txt
```

## Training

Build the model artifacts from training data:

```bash
python train.py \
  --image_dir train/train/images \
  --label_dir train/train/labels \
  --output_dir model
```

Useful options:

- `--threshold_percentile` (default: `98.5`) to control sensitivity.
- `--max_patches` (default: `20000`) to control memory bank size.
- `--no_enhance` to disable contrast enhancement.

## Inference

Run anomaly detection:

```bash
python pipeline.py \
  --image_dir train/train/images \
  --output_dir outputs
```

Explicit-path version:

```bash
python pipeline.py \
  --image_dir train/train/images \
  --label_dir train/train/labels \
  --model_dir model \
  --output_dir outputs
```

Useful options:

- `--min_area` (default: `80`) to ignore very small detections.
- `--no_enhance` to disable preprocessing enhancement.

## Output Format

For each input image, the pipeline creates:

- `outputs/<image_name>.jpg`: annotated result image.
- `outputs/<image_name>.json`: detected bounding boxes in pixel coordinates.

Example JSON:

```json
{
  "1": {
    "bbox_coordinates": [120, 44, 260, 118]
  }
}
```

## Add Output Images to GitHub README

To show your model outputs nicely on GitHub:

1. Create an image folder:

```bash
mkdir -p docs/images
```

2. Copy a few output images:

```bash
cp outputs/*.jpg docs/images/
```

3. Keep only 2-4 representative images and rename them:

```text
docs/images/output_1.jpg
docs/images/output_2.jpg
docs/images/output_3.jpg
```

4. Use this gallery block in README (already included below).

## Sample Results

> Replace these files with your real output images from `outputs/`.

| Input/Result 1 | Input/Result 2 |
|---|---|
| ![Result 1](docs/images/output_1.jpg) | ![Result 2](docs/images/output_2.jpg) |

Optional third example:

![Result 3](docs/images/output_3.jpg)

## Notes

- If CUDA is available, scripts automatically switch to GPU.
- If a label file is missing at inference time, the full image is used.
- You can tune detection strictness using `threshold_percentile` and `min_area`.
