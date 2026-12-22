# Architecture

Aerie is a single Go binary built around an in-memory recording pipeline and a leaderless mesh.

## Packages

| Package | Role |
|---|---|
| `cmd/aerie` | node binary |
| `cmd/aerie-devlab` | local bench with RTSP cameras and in-memory S3 |
| `internal/config` | YAML parsing, `{AERIE_*}` substitution, defaults, validation, pool hashing |
| `internal/source` | native RTSP and ffmpeg-pipe camera readers and presets |
| `internal/tsseg` | keyframe-aligned MPEG-TS segmenter |
| `internal/buffer` | per-camera RAM rings and eviction |
| `internal/memory` | memory governor and runtime limit |
| `internal/sysmem` | system memory and cgroup readings |
| `internal/upload` | storage sinks and retrying priority uploader |
| `internal/mesh` | signed heartbeats, multicast, gossip and failure detection |
| `internal/placement` | deterministic weighted placement |
| `internal/node` | camera runners, handoff, pool sync and face queue |
| `internal/api` | HTTP API, WebSocket, live view, VOD, events, settings and UI |
| `internal/faces` | face detector, embeddings, library and people observations |
| `mobile` | gomobile binding for Android and iOS |

## Data path

1. A camera source writes MPEG-TS bytes into memory: native RTSP depacketizes H.264/H.265 and AAC, restores SPS/PPS/VPS on keyframes and muxes TS; ffmpeg sources pipe MPEG-TS from stdout.
2. The segmenter aligns 188-byte TS packets, tracks PAT/PMT, detects keyframes and cuts segments on keyframes.
3. The RAM ring appends bytes in chunks and hands closed segments to the uploader. Memory-only cameras keep retained video for live view.
4. The uploader retries pending segments with exponential backoff, uploads by priority and frees uploaded segments after the camera's `hot_window`.
5. The memory store evicts uploaded segments first, then pending video, lowest priority and oldest first, without evicting open or in-flight segments.

## Detection pipeline

```text
picture -> motion boxes -> detector -> tracker -> event
```

- Motion finds changed boxes and gates the expensive work.
- Detector produces boxes, using a pluggable model or motion boxes as the default label.
- Tracker associates boxes across frames and estimates box motion.
- Events keep track history, snapshots, clips, zones and matched faces.

## Mesh

- **Transport:** one UDP socket with multicast, static peers and gossip.
- **Authentication:** HMAC-SHA256 signed heartbeats with replay protection and a timestamp window.
- **Failure detection:** silent nodes are marked dead after `failure_timeout`; new nodes become eligible after `join_grace`.
- **Placement:** weighted rendezvous hashing with bounded load, applied identically by every node.
- **Handoff:** new owner starts immediately; old owner stops after the new owner reports the camera active or after `handoff_timeout`.
- **Pool sync:** heartbeats carry pool version and hash; newer pools are fetched encrypted with AES-256-GCM and applied in memory.

## Failure model

| Event | Effect |
|---|---|
| Camera drops | runner reconnects with backoff; partial segment is closed and uploaded |
| Camera stalls | source restarts after 20 seconds without bytes |
| Cloud unreachable | segments stay in RAM and retry; governor drops low-priority video first |
| Node killed | cameras move after `failure_timeout`; unuploaded RAM video is lost |
| Node stopped | uploads buffer within `node.shutdown_timeout`; peers take over |
| Node joins | takes its share with make-before-break handoff |
| Network partition | both sides record reachable cameras; duplicates are possible, gaps are not if the camera is reachable |

See [docs/ARCHITECTURE.md](https://github.com/pitss-pm/aerie/blob/main/docs/ARCHITECTURE.md) and [docs/SYSTEM_DESIGN.md](https://github.com/pitss-pm/aerie/blob/main/docs/SYSTEM_DESIGN.md) for the full design.
