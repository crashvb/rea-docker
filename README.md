# rea-docker

[![version)](https://img.shields.io/docker/v/crashvb/rea/latest)](https://hub.docker.com/repository/docker/crashvb/rea)
[![image size](https://img.shields.io/docker/image-size/crashvb/rea/latest)](https://hub.docker.com/repository/docker/crashvb/rea)
[![linting](https://img.shields.io/badge/linting-hadolint-yellow)](https://github.com/hadolint/hadolint)
[![license](https://img.shields.io/github/license/crashvb/rea-docker.svg)](https://github.com/crashvb/rea-docker/blob/master/LICENSE.md)

## Overview

This docker image contains [REA](https://github.com/morluto/rea) and serves its MCP catalog over Streamable HTTP. OpenJDK, [Ghidra](https://github.com/NationalSecurityAgency/ghidra), [Hopper](https://www.hopperapp.com/), and [Kuna](https://github.com/Noelo-Lab/kuna) are included for native analysis. [Copyparty](https://github.com/9001/copyparty) provides HTTP uploads, downloads, and file browsing in a separate supervised process within the same container.

The image builds REA from a pinned upstream source revision because Streamable HTTP support is newer than the current published npm package. Node.js and npm remain available in the runtime image; rebuild the image to make production upgrades reproducible.

The listener requires HTTP Basic authentication for both `/mcp` and `/file/`. Use a TLS proxy when exposing it over a network.

Ghidra is the default analysis provider. Select another configured provider with `REA_ANALYSIS_PROVIDER` or `open_binary.provider_id`.

## Entrypoint Scripts

### copyparty

The embedded entrypoint script at `/etc/entrypoint.d/copyparty` initializes the socket directory, `REA_UPLOADS`, and Copyparty's state directory with REA service-user ownership. It renders `/etc/copyparty/copyparty.conf` on each startup. Copyparty serves `REA_UPLOADS`; authentication is enforced by REA's listener.

### rea

The embedded entrypoint script is located at `/etc/entrypoint.d/rea` and performs the following actions:

1. The REA state and Kuna cache directories are initialized with service-user ownership.
2. Users from `REA_USERS` are written to `${REA_HOME}/.htpasswd` with bcrypt passwords.
3. The bundled Hopper launcher is detected at `/opt/hopper/bin/Hopper`.
4. A mounted IDA MCP registration is detected at `/etc/rea/ida-mcp.json`.

The following environment variables configure the service:

| Variable | Default Value | Description |
| -------- | ------------- | ----------- |
| COPYPARTY\_SOCKET | /run/rea/copyparty.sock | Private Unix socket shared by Copyparty and REA. |
| MCP\_HOST | 0.0.0.0 | MCP listener address. |
| MCP\_PORT | 8765 | MCP listener port. |
| GHIDRA\_INSTALL\_DIR | /opt/ghidra | Bundled Ghidra installation. |
| HOPPER\_LAUNCHER\_PATH | /opt/hopper/bin/Hopper | Bundled Hopper launcher. |
| REA\_ALLOW\_DELETE | false | Set to `true` to allow file rename, deletion, and explicit overwrite. |
| REA\_ANALYSIS\_PROVIDER | ghidra | Default native-analysis provider. |
| REA\_HOME | /var/lib/rea | Home and persistent state directory for the REA service user. |
| REA\_IDA\_MCP\_CONFIG | | IDA MCP registration; automatically set for `/etc/rea/ida-mcp.json`. |
| REA\_KUNA\_CACHE\_DIR | /var/lib/rea/cache/kuna | Kuna specification and project cache. |
| REA\_KUNA\_COMMAND | /usr/local/bin/kuna | Bundled Kuna executable. |
| REA\_UPLOADS | /uploads | Upload directory; mount persistent storage here when overriding. |
| REA\_USERS | admin | Comma-separated users allowed access. |

## File Transfers

Upload a target directly to Copyparty:

```shell
curl --fail --show-error --upload-file firmware.bin --user admin http://localhost:8765/file/firmware.bin
```

REA can open the uploaded file under `REA_UPLOADS` (`/uploads/firmware.bin` by default). Browse, upload, and download through `http://localhost:8765/file/`. The bare `/file` path redirects to `/file/`. Copyparty does not add a TCP listener or MCP tools.

## Analysis Providers

### Ghidra

Ghidra 12.1.4 and the full OpenJDK 21 are included. REA runs Ghidra headlessly; neither a display nor a GPU is required.

### Kuna

Kuna 1.833 is included. This is the version verified by the pinned REA revision. Select it explicitly with `REA_ANALYSIS_PROVIDER=kuna` or `provider_id: "kuna"`.

### Hopper

Hopper 6.6.0 for Linux is included from Hopper's public installer. Its license still governs use of the installed application. Xvfb supplies the display required by the Hopper bridge; a GPU is not required. Select it with `REA_ANALYSIS_PROVIDER=hopper` or `provider_id: "hopper"`.

### IDA

Mount an existing REA-compatible IDA MCP registration at `/etc/rea/ida-mcp.json`; the entrypoint detects it automatically:

```shell
docker run --volume=/path/to/ida-mcp.json:/etc/rea/ida-mcp.json:ro ... crashvb/rea
```

The commands and paths referenced by the registration must be accessible inside the container. An attached native IDA MCP endpoint can instead be used with an appropriate container network configuration.

## Standard Configuration

### Container Layout

```
/
├─ etc/
│  ├─ copyparty/
│  │  └─ copyparty.conf
│  ├─ entrypoint.d/
│  │  ├─ copyparty
│  │  └─ rea
│  ├─ healthcheck.d/
│  │  ├─ copyparty
│  │  └─ rea
│  ├─ rea/
│  │  └─ ida-mcp.json (optional bind mount)
│  └─ supervisor/
│     └─ conf.d/
│        ├─ copyparty.conf
│        └─ rea.conf
├─ opt/
│  ├─ ghidra/
│  └─ hopper/
├─ run/
│  └─ rea/
│     └─ copyparty.sock
├─ usr/
│  └─ local/
│     └─ bin/
│        ├─ copyparty
│        └─ kuna
├─ uploads/ (REA_UPLOADS)
└─ var/
   └─ lib/
      └─ rea/
         └─ .htpasswd
```

### Exposed Ports

1. `8765/tcp` - REA Streamable HTTP MCP at `/mcp` and Copyparty file transfers at `/file/`.

### Volumes

1. `REA_UPLOADS` (`/uploads`) - Shared upload and analysis-target directory.
2. `/var/lib/rea` - REA service-user home and persistent state directory, including Copyparty metadata.

Pass container paths to REA. Additional analysis targets can be mounted separately, preferably read-only.

## Development

[Source Control](https://github.com/crashvb/rea-docker)
