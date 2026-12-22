# Configuration

Start from the example configuration:

```bash
mkdir -p config
cp config/config.example.yml config/config.yml
```

A configuration file can be loaded from a path (`-config config.yml`), stdin (`-config -`), an HTTP(S) URL, or the `AERIE_CONFIG` environment variable. Values may reference environment variables as `{AERIE_NAME}`.

## Main sections

| Section | What it controls |
|---|---|
| `node` | node id, placement labels, ffmpeg path, shutdown grace, `settings_file`, `disks` |
| `memory` | RAM budget floor/ceiling, share of free memory, reserve, poll interval |
| `mesh` | shared secret, bind address, multicast group, static peers, timeouts |
| `discovery` | automatic camera discovery on the camera network |
| `api` | listen address and API token |
| `pool` | storage backend and cameras to record |
| `nvr` | optional NVR configuration (`nvr.config`) and optional static UI directory at `/` (`nvr.ui_dir`) |

## Important settings

- `api.listen` - defaults to `:5080`. Keep it on your LAN or behind a reverse proxy.
- `api.token` - when set, every API endpoint except `/api/health` requires `Authorization: Bearer <token>` or `?token=` for media players. The web UI signs in as `admin` with the token as password. Keep it in an environment variable.
- `mesh.secret` - at least 16 characters, identical on every node. Keep it secret.
- `node.settings_file` - writable path such as `/state/settings.yml` for changes made in Settings, Detection and camera discovery. Without it, changes are lost on restart.
- `node.disks` - directories the web UI may record to when storage type is `disk`.
- `nvr.config` - optional NVR configuration file for cameras, zones, labels and model defaults.
- `nvr.ui_dir` - optional directory of static files served at `/`; Aerie's own UI is always at `/aerie/`.
- `pool.storage` - one of `s3`, `gdrive`, `onedrive`, `dropbox`, `webdav`, `azure`, `http` or `discard`.

## Minimal example

```yaml
node:   { id: garage-pi, labels: [lan-a] }
memory: { min: 256MiB, max: 2GiB, max_percent: 50, reserve: 256MiB }
mesh:   { enabled: true, secret: "{AERIE_MESH_SECRET}" }
api:    { listen: ":5080", token: "{AERIE_API_TOKEN}" }
pool:
  version: 1
  storage: { type: s3, s3: { endpoint: https://…, bucket: cams, access_key: …, secret_key: … } }
  cameras:
    front_door:
      url: rtsp://user:{AERIE_CAM_PW}@192.168.1.20/stream1
      buffer: { hot_window: 60s, max_pending: 256MiB, priority: 10 }
```

## Memory budget

```text
budget = clamp((available + buffered - reserve) * max_percent%, min, max)
```

The governor recalculates the budget every few seconds and makes eviction decisions from RAM priority and age. The Go runtime memory limit follows the budget unless `GOMEMLIMIT` is set.

## Web UI paths

| Route | What |
|---|---|
| `/aerie/` | Aerie's embedded web UI |
| `/` | static UI from `nvr.ui_dir` when configured; otherwise use `/aerie/` |
| `/login` | sign-in page when `api.token` is set |
| `/api/*` | JSON, WebSocket, live MSE and VOD endpoints |

## Sensitive settings

Keep `api.token`, `mesh.secret` and storage credentials in an `env` file with mode `0600` or an environment manager. Never commit them to the repository.
