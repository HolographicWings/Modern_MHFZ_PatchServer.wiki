# Configuration

The server is configured through `config.json`, located next to the executable.

The configuration contains three main sections:

```json
{
  "GameData": {...},
  "WebServer": {...},
  "Logger": {...}
}
```

Example of Minimal configuration:

```json
{
  "GameData": {
    "RootFolder": "",
    "BasePackageVersion": "v1.0",
    "ChecksumThreads": 4,
    "ChecksumCache": true,
    "ForceUpdate": false,
    "GamePackages": []
  },
  "WebServer": {
    "Enabled": true,
    "Port": 8094,
    "Listener": "127.0.0.1",
    "MaxClients": 5,
    "BandwidthLimit": "20M",
    "AdminPanel": {
      "Enabled": true,
      "Username": "admin",
      "Password": "change-me"
    }
  },
  "Logger": {
    "WriteLog": true,
    "Debug": false,
    "PuTTYMode": false
  }
}
```

## GameData

`GameData` controls where the game files are located and which package versions are available.

Example:

```json
{
  "GameData": {
    "RootFolder": "",
    "BasePackageVersion": "v1.0",
    "ChecksumThreads": 4,
    "ChecksumCache": true,
    "ForceUpdate": false,
    "GamePackages": []
  }
}
```

### RootFolder

Path to the folder containing game packages.

```json
"RootFolder": ""
```

If empty, the server uses:

```text
Game/
```

next to the current working directory.

You can also use an absolute path:

```json
"RootFolder": "D:\\MHFZ\\PatchData"
```

On Linux:

```json
"RootFolder": "/srv/mhfz/patch-data"
```

### BasePackageVersion

Current version name for the base game package.

```json
"BasePackageVersion": "v1.0"
```

The matching folder must exist here:

```text
Game/Base/v1.0/
```

or, if `RootFolder` is customized:

```text
<RootFolder>/Base/v1.0/
```

If the folder doesn't exist, it will be created at the server's run.

### ChecksumThreads

Number of worker threads used while preparing files checksum.

```json
"ChecksumThreads": 4
```

Recommended values:

| Server type | Suggested value |
|---|---:|
| Small VPS | `2` |
| Regular dedicated server | `4` to `8` |
| Large server | up to the CPU core count |

If the value is higher than the number of CPU cores, the server clamps it to the available core count.

### ChecksumCache

Enables reuse/caching of previously calculated file information, based on last edit and size.

```json
"ChecksumCache": true
```

### ForceUpdate

Forces the launcher to verify file's integrity at every start.

```json
"ForceUpdate": false
```

This makes later startups faster when most files have not changed, but will miss a change if the file size and last edit haven't changed.

### GamePackages

Exposes optional or mandatory groups of files separately from the base package.
Use them for language packs, HD files, optional fixes, test branches, or any other launcher-controlled file group.

Example:
```json
"GamePackages": [
  {
    "Name": "LanguagePack",
    "Description": "Optional language files",
    "LatestVersion": "English",
    "Enabled": true,
    "Mandatory": false,
    "Multiple": false,
    "PackageVersions": [
      {
        "Name": "English",
        "Folder": "en",
        "Enabled": true
      },
      {
        "Name": "French",
        "Folder": "fr",
        "Enabled": true
      }
    ]
  }
]
```

Expected folders:

```text
Game/LanguagePack/en/
Game/LanguagePack/fr/
```

Expected endpoints:

```text
/packages/LanguagePack/English/...
/packages/LanguagePack/French/...
```

`LatestVersion` can also be used as Default package, it will serves the url `/packages/<PackageName>/latest/`.
`Enabled = false` will hide the package from the webserver endpoints.
`Mandatory = true` will tell the launcher that at least one version of this package must be used, and will select the version corresponding to LatestVersion by default.
`Multiple = true` will tell the launcher if it can select several packages at the time, or only one.

Example urls:

```text
/packages/EnglishPatch/v1.0/check
/packages/EnglishPatch/latest/mhfdat.bin
/packages/ConsoleGlyphs/PS/mhf.bin
```

## WebServer

`WebServer` controls the HTTP server.

Example:

```json
{
  "WebServer": {
    "Enabled": true,
    "Port": 8094,
    "Listener": "127.0.0.1",
    "MaxClients": 5,
    "BandwidthLimit": "20M",
    "AdminPanel": {
      "Enabled": true,
      "Username": "admin",
      "Password": "change-me"
    }
  }
}
```

### Enabled

Turns the built-in web server on or off.

```json
"Enabled": true
```

For normal use, keep it enabled.
If disabled, the `check`, `check2`, `packages` and `ButterVersion.txt` endpoints will be physically created.

### Port

HTTP port used by the server.

```json
"Port": 8094
```

Common choices:

| Port | Use |
|---:|---|
| `8094` | Default application port |
| `80` | Direct public HTTP hosting |
| `8080` | Reverse proxy backend |

Ports below `1024` may require administrator/root privileges depending on the operating system.

### Listener

Address the server listens on.

```json
"Listener": "127.0.0.1"
```

Common values:

| Value | Meaning |
|---|---|
| `127.0.0.1` | Local machine only, IPv4 |
| `localhost` | Local machine only, hostname |
| LAN IP, eg `192.168.1.X` | One specific LAN interface |
| Public server IP | One specific public interface |
| Domain name, eg `example.com` | One specific hostname |
| `*` | All hosts, weak wildcard |
| `+` | All hosts, strong wildcard (if `*` doesn't work) |
| `::1` | Local machine only, IPv6 |

For public hosting without a reverse proxy, use:

```json
"Listener": "*"
```

or (safer)

```json
"Listener": "example.com"
```

For hosting behind reverse proxy or cloudflare tunnel, keep:

```json
"Listener": "127.0.0.1"
```

and let the proxy expose the public domain.

### MaxClients

Maximum number of simultaneous clients.

```json
"MaxClients": 5
```

Use `0` for unlimited clients:

```json
"MaxClients": 0
```

A too high value can saturate disk or network bandwidth.

### BandwidthLimit

Maximum bandwidth per file download.

```json
"BandwidthLimit": "20M"
```

Supported suffixes:

| Suffix | Meaning |
|---|---:|
| None | B/s |
| `K` | KiB/s |
| `M` | MiB/s |
| `G` | GiB/s |
| `T` | TiB/s |

Examples:

```json
"BandwidthLimit": "512K"
"BandwidthLimit": "5M"
"BandwidthLimit": "0"
```

Use `0` for no limit.

## AdminPanel

Controls the web admin panel available at:

```text
/admin
```

Example:

```json
"AdminPanel": {
  "Enabled": true,
  "Username": "admin",
  "Password": "change-me"
}
```

Please change the default password before exposing the server publicly. Keeping `change-me` in production is exposing your server.

## Logger

Controls console and file logging.

Example:

```json
{
  "Logger": {
    "WriteLog": false,
    "Debug": true,
    "PuTTYMode": false
  }
}
```

### WriteLog

Writes logs to files when enabled.

```json
"WriteLog": true
```

### Debug

Enables verbose logs.

```json
"Debug": true
```

Useful during setup. Disable it for normal public operation.

### PuTTYMode

Adjusts console output colors for PuTTY compatibility (Only revelant when Debug is true).

```json
"PuTTYMode": false
```

Enable this if colors in console shows badly (Like through PuTTY).
