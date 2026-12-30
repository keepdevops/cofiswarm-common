# cofiswarm-common

Shared Cofiswarm contracts: well-known ports, ZeroMQ topic names, coordinator config shapes, host env references, and an XDG-shaped test sandbox layout.

## What it does

This repository is not a runnable service or Go module. It holds cross-component reference material that other Cofiswarm pieces are expected to align with:

| Path | Contents |
|------|----------|
| `ports/well-known.yaml` | Named TCP/ZMQ ports (UI `8026`, dispatch `8010`, mode services, ZMQ `5555`/`5556`, etc.). Marks `gateway_legacy_proxy: 3002` as archived. |
| `zmq/topics.yaml` | Topic prefix `swarm` and the listed pub/sub subject names (kvpool, slot, dispatch, infer metrics, observer control plane). |
| `schemas/coordinatorSchema.js` | ESM exports: `REGISTERED_MODE_NAMES`, `MODE_CONFIG_SHAPE`, `PRESET_SHAPE` for coordinator/mode/preset tooling. |
| `env/MATRIX_HOSTS.md` | Documented `MATRIX_*` / `COFISWARM_*_HOST` defaults. |
| `env/matrix-env.sh.reference` | Example shell exports (`MATRIX_CASCADE_AGENT_DEADLINE_SECS`, `MATRIX_BIND_HOST`) plus optional local override sourcing. |
| `spec/backend-routing.md` | Design notes for pluggable inference backends / smart routing. References C++ and test paths that are **not** in this repo. |
| `test/standalone/` | Empty XDG-shaped directory tree (`config/`, `share/`, `state/`, plus `opt/` and `run/`) kept with `.gitkeep` files. |
| `test/scripts/` | Layout assertion and sandbox env exports used by tests. |

## How it fits in Cofiswarm

[Part of Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/). Author: Bret Kuhne, Coficube LLC.

Cofiswarm Go services are self-supporting modules of a larger Go application. This repo is the shared contracts/layout companion: ports, bus topics, and schema shapes other components can copy or import, plus a sandbox layout for standalone checks. Nothing here starts a network service.

## Requirements

- Bash (for `make test` / layout scripts)
- Optional: Node.js (to import `schemas/coordinatorSchema.js` as ESM)
- Optional: a YAML parser (e.g. PyYAML) if you want to load the YAML files programmatically

There is no language package manifest (`go.mod`, `package.json`, etc.) and nothing to compile.

## Install / build

Clone the repository. There is no install or build step.

```bash
git clone https://github.com/keepdevops/cofiswarm-common.git
cd cofiswarm-common
```

## Usage

### Layout check (only automated test)

```bash
make test
# equivalent:
./test/scripts/assert-layout.sh common
```

Verified output:

```text
ok: standalone layout for common
```

The script requires the role directory tree under `test/standalone/` (`opt`, `config`, `share`, `state` for that role, and `run/cofiswarm`). A missing role fails, e.g. `./test/scripts/assert-layout.sh nope` → `missing: .../opt/cofiswarm/nope`.

### Sandbox environment for tests

```bash
source ./test/scripts/env.sh
```

This sets (paths relative to the repo’s `test/standalone/`):

- `COFISWARM_TEST_ROOT`
- `COFISWARM_OPT_ROOT`, `COFISWARM_RUN_ROOT`
- `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME` (services are expected to append `cofiswarm` under these)

### Coordinator schema (optional)

```bash
node --input-type=module -e 'import * as m from "./schemas/coordinatorSchema.js"; console.log(m.REGISTERED_MODE_NAMES)'
```

Verified output: `[ 'flat', 'pipeline', 'cascade', 'router' ]`.

## Configuration

This repo does not read runtime config of its own. Reference material:

- **Ports** — edit or consume `ports/well-known.yaml`.
- **ZMQ topics** — edit or consume `zmq/topics.yaml`.
- **Host / bind env** — see `env/MATRIX_HOSTS.md` and `env/matrix-env.sh.reference` (the reference file looks for a sibling `matrix-env.local.sh`, which is not shipped here).
- **Test sandbox** — source `test/scripts/env.sh` so XDG vars point at `test/standalone/` instead of the real home directories.

`.gitignore` ignores `.env`, `*.log`, and runtime contents under the sandbox while keeping the directory skeleton via `.gitkeep`.

## Status / limitations

- **No service binary** — layout assertion is the only shipped executable behavior.
- **`spec/backend-routing.md`** — documentation only here; it points at `cpp_core/`, `scripts/build_cpp_binaries.sh`, and pytest paths that are not present in this tree. Those commands were not run here.
- **`env/matrix-env.sh.reference`** — reference/example; nothing in this repo sources it automatically.
- **`schemas/coordinatorSchema.js`** — advisory shapes for tooling; comments say the authoritative C++ validation lives elsewhere (`coordinator_config_validate.cpp` / mode routes), which are not in this repo.
- **No CI workflow** in-tree (removed previously).
- Sandbox dirs under `test/standalone/` are empty placeholders aside from `.gitkeep`.

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Bret Kuhne, Coficube LLC.
