# Installation

Aerie is distributed as a single Go binary with the TypeScript web UI embedded. Build the UI first by using `make build` (it runs `make web` automatically).

## Requirements

| Component | Needed for |
|---|---|
| Go 1.26+ | building the binary |
| Node.js 22+ and npm | building the web UI |
| ffmpeg | motion analysis, events, stills and ffmpeg-backed cameras |
| Docker 24+ / Compose v2 | optional container deployment |
| Android SDK + NDK | optional Android library build |

Ports:

- `5080/tcp` for the HTTP API and web UI
- `7946/udp` for mesh heartbeats and gossip (multicast `239.255.77.77:7946` and/or static peers)

## Build from source

```bash
git clone https://github.com/pitss-pm/aerie.git
cd aerie
make build
```

Outputs:

- `bin/aerie` - node binary with `web/dist` embedded
- `bin/aerie-devlab` - synthetic RTSP cameras and in-memory S3 for local testing

Useful targets:

```bash
make web          # build only the UI into web/dist
make test-short   # Go unit tests
make test         # all Go tests including end-to-end tests (needs ffmpeg)
make lint         # gofmt -l . && go vet ./...
make docker       # build the container image
```

## Local demo without cameras or cloud storage

```bash
make build
./bin/aerie-devlab
```

Copy the printed `pool:` block into `my-config.yml`, add a node/API section, then run:

```bash
AERIE_CONFIG="$(cat my-config.yml)" ./bin/aerie
```

Open <http://localhost:5080/aerie/>.

Check the node:

```bash
curl -s localhost:5080/api/health
curl -s localhost:5080/api/stats | jq .memory
```

## Docker

```bash
docker build -t aerie:latest .
docker run -d --name aerie \
  --restart unless-stopped \
  --network host \
  --read-only \
  --memory 2g \
  --env-file env \
  -v "$PWD/config/config.yml:/config.yml:ro" \
  -v "$PWD/state:/state" \
  aerie:latest -config /config.yml
```

The container runs as UID `65534`. Mount a writable state directory for `node.settings_file` and keep the rest of the container read-only. Use `network_mode: host` for mesh multicast discovery.

## Running without Docker

Install `bin/aerie` and `ffmpeg`, put configuration under `/etc/aerie/config.yml`, and point `node.settings_file` at a writable state directory. A systemd unit should use `Restart=always`, `NoNewPrivileges=true`, `ProtectSystem=strict` and a `TimeoutStopSec` longer than `node.shutdown_timeout` so buffered video can finish uploading on stop.

## Upgrading

1. Rebuild the binary or container.
2. Recreate the service or container. On shutdown Aerie stops cameras, uploads buffered video within `node.shutdown_timeout` and lets peers take over cameras.
3. Verify `curl -s http://host:5080/api/health` and load `/aerie/`.

Settings in `node.settings_file`, browser UI preferences and mesh/pool state survive restarts. Video still in RAM that was not uploaded is lost on a sudden stop.

## Troubleshooting

| Symptom | Check |
|---|---|
| `/aerie/` returns 503 and says the UI is not built | run `make web` before building the binary |
| 401 or redirect to `/login` | sign in as `admin` with `api.token`, or send `Authorization: Bearer <token>` |
| No motion analysis or events | ensure `ffmpeg` is on `PATH` and the Detection page switches are on |
| Too many motion events | raise detection sensitivity thresholds on the Detection page |
| Settings revert after restart | set `node.settings_file` to a writable path |
| Mesh does not see other nodes | same `mesh.secret`, UDP `7946` allowed, multicast enabled or static peers configured |
| Container cannot write state | mount `state/` writable for UID `65534` |

For the full guide see [INSTALLATION.md](https://github.com/pitss-pm/aerie/blob/main/INSTALLATION.md).
