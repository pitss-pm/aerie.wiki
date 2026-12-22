# Aerie Wiki

Aerie is a **cloud-first, self-hosted network video recorder (NVR)**. It records cameras into memory and uploads straight to cloud or network storage. The local disk is only used when you explicitly choose disk storage. Multiple nodes form a leaderless mesh and share the camera pool.

Aerie also includes:

- pure-Go face detection, a face library and people counting
- camera groups with combined people counts
- motion detection, tracking and events with snapshots and clips
- live view, playback, review, events, detection, faces, system, mesh and settings screens
- an Android companion app and gomobile binding

## Quick links

| Page | What it covers |
|---|---|
| [Installation](Installation) | build from source, Docker, homeserver deployment, upgrade and troubleshooting |
| [Configuration](Configuration) | main config sections, secrets, ports and web UI paths |
| [Architecture](Architecture) | packages, data path, memory governor, mesh and failure model |
| [Detection and Faces](Detection-and-Faces) | motion pipeline, events, face detection, face library and people counter |
| [Storage](Storage) | S3, Google Drive, OneDrive, Dropbox, WebDAV, Azure, HTTP and disk backends |
| [API](API) | core endpoints, authentication and examples |
| [Development](Development) | tests, build commands, contribution policy and security notes |

## Quick start

```bash
make build
./bin/aerie-devlab        # synthetic RTSP cameras and in-memory S3; prints a pool block
```

Put the printed `pool:` block into a config file, then run:

```bash
AERIE_CONFIG="$(cat my-config.yml)" ./bin/aerie
```

Open <http://localhost:5080/aerie/> for the web UI.

## Repository documentation

- [README](https://github.com/pitss-pm/aerie/blob/main/README.md)
- [Installation and deployment](https://github.com/pitss-pm/aerie/blob/main/INSTALLATION.md)
- [System design](https://github.com/pitss-pm/aerie/blob/main/docs/SYSTEM_DESIGN.md)
- [Architecture](https://github.com/pitss-pm/aerie/blob/main/docs/ARCHITECTURE.md)
- [Detection and events](https://github.com/pitss-pm/aerie/blob/main/docs/DETECTION.md)
- [Faces and people counter](https://github.com/pitss-pm/aerie/blob/main/docs/FACES.md)
- [Storage backends](https://github.com/pitss-pm/aerie/blob/main/docs/STORAGE.md)
- [UI documentation](https://github.com/pitss-pm/aerie/blob/main/docs/UI.md)
- [Feature status](https://github.com/pitss-pm/aerie/blob/main/docs/FEATURES.md)

## Contributing

Read [CONTRIBUTING.md](https://github.com/pitss-pm/aerie/blob/main/CONTRIBUTING.md) before opening a pull request. Work on a branch and open a pull request against `main`. AI-generated pull requests, patches, issues and commits are not accepted.
