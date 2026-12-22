# Storage

Aerie uploads segments from RAM to the configured backend. The default layout is `prefix/camera/YYYY/MM/DD/HH/...ts`.

Supported `pool.storage.type` values:

- `s3` (AWS, R2, B2, MinIO, GCS)
- `gdrive`
- `onedrive`
- `dropbox`
- `webdav` (Nextcloud, ownCloud, NAS)
- `azure`
- `http`
- `disk`
- `discard`

## S3-compatible storage

```yaml
storage:
  type: s3
  prefix: aerie
  s3:
    endpoint: https://s3.example.com
    bucket: recordings
    region: auto
    access_key: "{AERIE_S3_ACCESS_KEY}"
    secret_key: "{AERIE_S3_SECRET_KEY}"
```

Playback and retention work from `s3`, `gdrive` and `disk`. Other backends store recordings only.

## Google Drive, OneDrive and Dropbox

Each OAuth backend needs a client id, client secret and refresh token. Tokens can be referenced with `{AERIE_*}` environment variables. For Google Drive and OneDrive, obtain the refresh token with `rclone authorize` against a desktop OAuth client.

## WebDAV

```yaml
storage:
  type: webdav
  webdav:
    url: https://cloud.example.com/remote.php/dav/files/me/cams
    username: me
    password: "{AERIE_WEBDAV_PASSWORD}"
```

Use an application password where possible.

## Azure Blob

```yaml
storage:
  type: azure
  azure:
    container_url: "{AERIE_AZURE_SAS_URL}"
```

The container SAS needs create and write permissions.

## Local disk

```yaml
storage:
  type: disk
  disk: { path: /disks/big/aerie }
```

Disk is the only backend that writes recordings to local storage. It stops when free space falls below 1 GB and retries later. It is not available in a mesh because other nodes cannot reach the disk.

## File size and retention

```yaml
storage:
  min_file_size: 8MiB
  max_file_wait: 5m
  retention:
    enabled: true
    days: 30
```

`min_file_size` joins short segments into larger files. `retention` deletes old recordings only when enabled; deletion is permanent and skips the trash.

## Choosing storage in the UI

Settings > Storage changes the backend after testing it. Settings > Memory controls memory limits, chunk size and recording cuts. Set `node.settings_file` to persist UI choices. Secrets matching the configuration are not copied into the settings file.

See [docs/STORAGE.md](https://github.com/pitss-pm/aerie/blob/main/docs/STORAGE.md) for all fields.
