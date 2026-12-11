# Work-Zone Safety Dataset

**Version 2.0.0** - 1,685 RGB images - 3,278 worker instances

This dataset supports *Worker Proximity Monitoring in Highway Work Zones Using Monocular Depth Estimation and Vision-Language Models*. The images show simulated work zones in an indoor garage and an outdoor paved area, with both stationary and moving cameras.

Each collection wave contains face-redacted RGB images (960 x 720 PNG) and one CSV file with a row for each worker in each image. Both waves provide bounding boxes, camera-to-worker distances where available, and proximity zones. Wave 1 also includes four visual safety attributes.

[Download the dataset (ZIP)](https://github.com/WhiteMuyi/work-zone-safety-rgbd-dataset/archive/refs/tags/v2.0.0.zip)

## Data files

| Collection | Images | Worker instances | LiDAR distance available | Manual zone only |
| --- | ---: | ---: | ---: | ---: |
| Wave 1 - [Images](wave1/images/) - [Annotations](wave1/annotations.csv) | 500 | 806 | 657 | 149 |
| Wave 2 - [Images](wave2/images/) - [Annotations](wave2/annotations.csv) | 1,185 | 2,472 | 2,356 | 116 |
| **Total** | **1,685** | **3,278** | **3,013** | **265** |

Both CSV files use the same columns. Resolve `image_path` from the repository root. The `worker_key` identifies one worker in one image. A worker may appear in several frames.

## Reference distances and zones

The distance reference is the straight-line distance from the camera to the worker, in meters. We back-projected LiDAR samples from a reviewed region into camera coordinates using the intrinsics for that frame. We calculated $\sqrt{X^2 + Y^2 + Z^2}$ for each selected point and took the median of those distances. Where body measurements were sparse, ground returns near the worker's feet could serve as a proxy.

Use rows with a numeric `lidar_distance_gt_m` for distance regression. All rows have a `distance_class_3` label. When a numeric reference was unavailable, a reviewer assigned the zone and the distance field is empty.

| CSV label | Zone | Distance from camera | Worker instances |
| --- | --- | --- | ---: |
| `<3` | Danger | Below 3 m | 559 |
| `3-6` | Caution | 3 m through 6 m, inclusive | 1,282 |
| `>6` | Lower-risk | Above 6 m | 1,437 |

## Training and validation

Use the `split` column to reproduce the study partition. We sampled 250 Wave 1 images for validation, stratified by recording sequence. The other 250 Wave 1 images and all 1,185 Wave 2 images form the training set. All workers in an image share its split. Different frames from the same recording can occur in both sets.

| Split | Images | Worker instances | LiDAR distance available | Manual zone only |
| --- | ---: | ---: | ---: | ---: |
| `train` | 1,435 | 2,863 | 2,674 | 189 |
| `validation` | 250 | 415 | 339 | 76 |

The counts above include all annotated workers. The study's comparisons use the subsets of workers matched across the methods evaluated for each task.

## Annotation fields

| Column | Definition |
| --- | --- |
| `image_id` | Image filename without the extension. |
| `image_path` | Relative path to the RGB PNG. |
| `worker_index` | One-based worker index within the image. |
| `worker_key` | Unique instance key in the form `image_id#worker_index`. |
| `split` | `train` or `validation`. |
| `bbox_x1`, `bbox_y1`, `bbox_x2`, `bbox_y2` | Upper-left and lower-right corners of the worker box in RGB pixel coordinates. The origin is the top-left corner of the image. |
| `lidar_distance_gt_m` | LiDAR-derived camera-to-worker distance in meters, blank when unavailable. |
| `distance_class_3` | Reference zone, encoded as `<3`, `3-6`, or `>6`. |
| `high_visibility_vest` | `true`, `false`, or `uncertain`. |
| `helmet_status` | `worn`, `absent`, or `uncertain`. A helmet carried in the hand counts as `absent`. |
| `orientation` | Upper-body orientation relative to the camera, encoded as `Facing`, `Side`, `Back`, or `uncertain`. |
| `occlusion_level` | `none`, `partial`, `heavy`, or `uncertain`. Occlusion includes truncation at the image boundary. |

A blank attribute in Wave 2 means the attribute was outside the annotation scope. In Wave 1, `uncertain` means the reviewer could not determine the attribute from the image. For semantic accuracy, exclude blank or uncertain reference labels separately for each attribute. Count an uncertain prediction against a definite reference as an error.

## License

See [LICENSE](LICENSE).
