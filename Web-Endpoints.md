# HTTP endpoints

Default base URL:

```text
http://127.0.0.1:8094/
```

## Base endpoints

| Endpoint | Method | Description | Response Type |
| --- | --- | --- | --- |
| `/` | `GET` | Basic health response. | `text/plain; charset=utf-8` |
| `/check` | `GET` | Legacy base manifest: SHA-256 hash and file path. | `text/plain; charset=utf-8` |
| `/check2` | `GET` | Newer base manifest: SHA-256 hash, file path and file size. | `text/plain; charset=utf-8` |
| `/ButterVersion.txt` | `GET` | Current base package version. | `text/plain; charset=utf-8` |
| `/<file>` | `GET` | Serves a file from the active base package. | `application/octet-stream` |

Examples:

```text
/check
/check2
/ButterVersion.txt
/bin/mhfo.dll
```

## Package endpoints

| Endpoint | Method | Description | Response Type |
| --- | --- | --- | --- |
| `/packages` | `GET` | Lists enabled package/version pairs. | `text/plain; charset=utf-8` |
| `/packages/<package>/<version>/check` | `GET` | Legacy manifest for a package version. | `text/plain; charset=utf-8` |
| `/packages/<package>/<version>/check2` | `GET` | Newer manifest for a package version. | `text/plain; charset=utf-8` |
| `/packages/<package>/<version>/ButterVersion.txt` | `GET` | Returns the package version name. | `text/plain; charset=utf-8` |
| `/packages/<package>/<version>/<file>` | `GET` | Serves a file from a package version. | `application/octet-stream` |

The version name `latest` maps to the package's `LatestVersion`.

Examples:

```text
/packages
/packages/EnglishPatch/latest/check2
/packages/EnglishPatch/v1.0/ButterVersion.txt
/packages/ConsoleGlyphs/PS/mhf.bin
```

## Raw file endpoints

| Endpoint | Method | Description | Response Type |
| --- | --- | --- | --- |
| `/files/<file>` | `GET` | Lists enabled package/version pairs. | `application/octet-stream` |

Files placed inside `Files/` are available under `/files/`.

Example file:

```text
Files/launcher-assets/banner.png
```

Available at:

```text
/files/launcher-assets/banner.png
```

## Admin endpoint

| Endpoint | Method | Description | Response Type |
| --- | --- | --- | --- |
| `/admin` | `GET` | Displays the minimal admin panel. Requires Basic Auth. | `text/html; charset=utf-8` |
| `/admin` | `POST` | Submits a command through the admin panel. Requires Basic Auth. | `text/html; charset=utf-8` |

If the admin panel is disabled, `/admin` returns:

```text
Admin Panel disabled.
```

as a `text/plain; charset=utf-8`.

## Status endpoint

| Endpoint | Method | Description | Response Type |
| --- | --- | --- | --- |
| `/status` | `GET` | Placeholder endpoint. Currently returns `Not implemented yet...`. | `text/plain; charset=utf-8` |
