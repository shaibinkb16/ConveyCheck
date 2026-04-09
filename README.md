# Ripik Belt Damage Detection — Anomaly Pipeline

This is the original anomaly-detection pipeline that uses the provided belt ROI polygons to focus on the belt surface and flag damage-like anomalies.

## Install
```
pip install -r requirements.txt
```

## Train (build memory bank)
```
python train.py \
  --image_dir /home/alignminds/Hackathon/Ripix/train/train/images \
  --label_dir /home/alignminds/Hackathon/Ripix/train/train/labels \
  --output_dir model
```

## Inference
Minimal (matches PDF CLI):
```
python pipeline.py --image_dir /home/alignminds/Hackathon/Ripix/train/train/images --output_dir outputs
```

Optional (explicit paths):
```
python pipeline.py \
  --image_dir /home/alignminds/Hackathon/Ripix/train/train/images \
  --label_dir /home/alignminds/Hackathon/Ripix/train/train/labels \
  --model_dir model \
  --output_dir outputs
```

Outputs per image:
- `<name>.jpg` annotated image
- `<name>.json` with bbox coordinates in pixels

## Notes
- The pipeline now uses contrast enhancement by default (good for faint scratches). Use `--no_enhance` to disable.
- Adjust sensitivity with `--threshold_percentile` in `train.py`.
- Filter tiny detections with `--min_area` in `pipeline.py`.
