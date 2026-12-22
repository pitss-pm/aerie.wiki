# API

All routes are on the node's API port, default `5080`. When `api.token` is set, every endpoint except `GET /api/health` requires `Authorization: Bearer <token>` or a session cookie. Media players may use `?token=`.

## Core endpoints

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | liveness check, no token required |
| `GET /api/aerie/stats` | memory, buffer, uploads, mesh members and camera state |
| `GET /api/aerie/overview` | UI summary for status bar and system page |
| `GET /api/cameras` | configured cameras |
| `GET /api/cameras/{name}/latest.jpg` | recent still (requires ffmpeg) |
| `GET /api/cameras/{name}/live.ts` | live MPEG-TS stream from RAM |
| `GET /api/cameras/{name}/segments[/{seq}]` | segments in RAM and segment bytes |
| `GET /api/pool` | current pool with secrets masked |
| `PUT /api/pool` | replace the pool (requires `api.token`) |
| `GET /metrics` | Prometheus metrics |
| `GET /mesh/pool` | encrypted pool for mesh peers |

## Events

| Endpoint | Purpose |
|---|---|
| `GET /api/events` | list events with filters: `cameras`, `labels`, `zones`, `face`, `after`, `before`, `min_score`, `max_score`, `has_clip`, `has_snapshot`, sorting and paging |
| `GET /api/events/summary` | counts per day, camera, label and zones |
| `GET /api/events/{id}` | one event |
| `GET /api/events/{id}/thumbnail.jpg` | event thumbnail |
| `GET /api/events/{id}/snapshot.jpg` | event snapshot |
| `GET /api/events/{id}/clip.mp4` | event clip |
| `DELETE /api/events/{id}` | remove the event, keep recordings |

## Detection, faces and people

| Endpoint | Purpose |
|---|---|
| `GET /api/aerie/settings` | settings including detection extras, people, groups and sensitivity |
| `PUT /api/aerie/settings/extras` | update detection extras, people, groups and sensitivity |
| `GET /api/aerie/faces` | list known people and unknown clusters |
| `POST /api/aerie/faces` | enroll from image or name a cluster |
| `GET /api/aerie/faces/{id}` | person detail with live cameras and recordings |
| `PUT /api/aerie/faces/{id}` | rename or mark known |
| `DELETE /api/aerie/faces/{id}` | delete person and event links |
| `GET /api/aerie/faces/{id}/thumbnail.jpg` | face thumbnail |
| `GET /api/aerie/people` | people counts per camera and group |

## WebSocket

`/ws` pushes `new`, `update` and `end` messages for events.

## Example

```bash
curl -s -H "Authorization: Bearer $AERIE_API_TOKEN" \
  http://localhost:5080/api/aerie/stats | jq .
```

See [docs/UI.md](https://github.com/pitss-pm/aerie/blob/main/docs/UI.md) and [docs/DETECTION.md](https://github.com/pitss-pm/aerie/blob/main/docs/DETECTION.md) for full route details.
