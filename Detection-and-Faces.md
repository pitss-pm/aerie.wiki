# Detection and Faces

Aerie follows moving objects, turns their tracks into events and runs a pure-Go face pipeline on event frames.

## Motion, tracking and events

```text
picture -> motion boxes -> detector -> tracker -> event
```

- **Motion:** finds pixels that changed above the threshold and minimum contour area.
- **Detector:** turns a picture into objects. A model backend is pluggable; without a model, motion boxes are tracked as `motion`.
- **Tracker:** matches detections across frames, estimates each box edge and marks stationary objects.
- **Events:** keep a track from start to end with score, box, zones, thumbnail, snapshot, clip range and linked faces.

## Detection settings

The Detection page (`/aerie/#/detection`) controls:

- master detection switch
- detection types (built-in `motion` plus labels from `/api/labels`)
- pipeline stages (`motion`, `detection`, `events`)
- per-camera switches
- sensitivity thresholds: `motion_threshold`, `motion_contour_area`, `detection_min_share`, `detection_min_area`
- people counter, camera groups and face thresholds: `face_min_size`, `people_min_similarity`, `people_window_seconds`

Lower sensitivity values react to smaller changes. Higher values ignore small flickers from noise, rain or lighting.

## Face detection pipeline

1. **Trigger:** face work is queued when a track starts, ends or continues (at most once every 2 seconds per event). A copied grayscale luma frame is sent to a bounded queue processed by one background worker.
2. **Detect:** `faces.DetectGray` runs the embedded `pigo` `facefinder` cascade over the luma frame with `MinSize = face_min_size` (default 24 px), shift 0.1 and scale 1.1.
3. **Embed:** `faces.EmbedGray` cuts a square crop, resizes to 24x24 grayscale, normalizes contrast and appends horizontal and vertical gradients into an L2-normalized 1728-value vector.
4. **Match:** `faces.Library.Recognize` compares the descriptor by cosine similarity with every known person and unknown cluster. A score at or above `people_min_similarity` (default 0.70) joins that identity; otherwise a new unknown cluster `p_<hex>` is created.
5. **Link:** matches are merged into the event's optional `faces` array with `person_id`, `name`, `known` and `score`. Events can be filtered with `GET /api/events?face=<person_id>`.

Cluster anchor embeddings stay fixed so matching does not drift. The library is stored in memory and persisted to `faces.json` next to the settings file.

## People counter and camera groups

The people counter is off by default while face detection and observations continue. When enabled, `GET /api/aerie/people` reports distinct people seen within `people_window_seconds` per camera and per configured camera group.

```json
{
  "people": false,
  "groups": {"outside": ["yard", "door"]},
  "sensitivity": {
    "face_min_size": 24,
    "people_min_similarity": 0.7,
    "people_window_seconds": 30
  }
}
```

## Face library API

| Route | Purpose |
|---|---|
| `GET /api/aerie/faces` | list known people and unknown clusters |
| `POST /api/aerie/faces` | enroll a person from an image or name a cluster via `face_id` |
| `GET /api/aerie/faces/{id}` | person detail with live cameras and recordings |
| `PUT /api/aerie/faces/{id}` | rename or mark known |
| `DELETE /api/aerie/faces/{id}` | delete person and event links |
| `GET /api/aerie/faces/{id}/thumbnail.jpg` | face crop |
| `GET /api/aerie/people` | per-camera and per-group counts |

See [docs/DETECTION.md](https://github.com/pitss-pm/aerie/blob/main/docs/DETECTION.md) and [docs/FACES.md](https://github.com/pitss-pm/aerie/blob/main/docs/FACES.md).
