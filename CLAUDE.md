<!--
SPDX-FileCopyrightText: 2026 Renaud Bruyeron <bruyeron@gmail.com>

SPDX-License-Identifier: CC0-1.0
-->

# Devialet Expert (pre Core Infinity) Remote for Home Assistant — project notes for Claude

## What this project is

A Home Assistant custom component (`custom_components/devialet_expert_remote`) for Devialet Expert amplifiers from
before the Core Infinity board (Pro and non-Pro models): a `media_player` entity with volume, mute, power and source
selection. Minimum HA 2024.4.0.

The UDP protocol is implemented by the `pydevialet-expert-nonpro` library, maintained upstream by Dimitris Lampridis at
https://github.com/gnulabis/devimote. This repository holds only the HA component; protocol changes belong upstream.

---

## Repository layout

```
custom_components/devialet_expert_remote/
  __init__.py     Integration setup/teardown (async_setup_entry, async_unload_entry).
  coordinator.py  DataUpdateCoordinator: polls amp every 30 s, runs commands via executor.
  config_flow.py  ConfigFlow: "Add Integration" UI in HA Settings.
  media_player.py MediaPlayerEntity: volume, mute, power, source selection.
  const.py        Domain, update interval, volume range constants.
  manifest.json   HA integration metadata; requires pydevialet-expert-nonpro.
  strings.json, translations/en.json  UI strings.
  brand/          Integration icons (256 px icon.png, 512 px icon@2x.png); licensed via REUSE.toml.
pyproject.toml    Dev environment only (pylint + the library); not a package.
.env.example      Documents supported environment variables.
deploy-ha-dev.sh  Deploys custom_components/ to HA over SSH.
hacs.json         HACS distribution metadata, including the minimum HA version.
REUSE.toml        Licence annotations for files that cannot have .license sidecars.
```

---

## Architecture

| File | HA concept | Role |
|------|-----------|------|
| `__init__.py` | `ConfigEntry` / `async_setup_entry` | Creates coordinator, forwards to platforms |
| `coordinator.py` | `DataUpdateCoordinator` | Polls amp every 30 s via executor; command helpers also run via executor |
| `config_flow.py` | `ConfigFlow` | Validates host at setup time; prevents duplicate entries via unique ID |
| `media_player.py` | `CoordinatorEntity` + `MediaPlayerEntity` | Exposes state and controls; reads live data from coordinator |

All library calls (`DeviMoteBackEnd.update`, `set_volume`, `toggle_power`, `toggle_mute`, `set_output`) are blocking
and must run in the executor.

HA's `volume_level` (0.0–1.0) maps linearly to −97.5..−10.0 dB (`db = volume * 87.5 - 97.5`, constants in
`const.py`). The library clamps volume at −10 dB and rounds to 0.5 dB.

The amp's status broadcasts on UDP 45454 must reach the HA host; across subnets this needs a UDP broadcast relay.

### Library dependency

The library is not on PyPI yet, so `manifest.json` requires it as a git URL pinned to an upstream tag
(`pydevialet-expert-nonpro@git+https://github.com/gnulabis/devimote@v0.2.0`, with no spaces: hassfest rejects them).
`pyproject.toml` pins the same reference for the dev environment, and `.github/workflows/pylint.yml` installs it too:
keep all three in step. Once the library is published, switch to a normal `pydevialet-expert-nonpro>=X.Y.Z`
requirement.

---

## Development

```
uv sync
uv run python -m pylint custom_components
uvx --from 'reuse[charset-normalizer]' reuse lint
```

CI: `pylint.yml` runs pylint, `reuse.yml` checks REUSE compliance, `hassfest.yml` and `hacs.yml` validate the integration
with Home Assistant's and HACS's validators. hassfest requires manifest keys in order (`domain`, `name`, then
alphabetical) and allows no `homeassistant` key: the minimum HA version lives in `hacs.json`.

**To do:** `hacs.yml` skips the HACS `brands` check (`ignore: brands`), since the domain is not in
home-assistant/brands. The icon ships in the component's own `brand/` folder, which HA supports for custom
integrations; it is untested whether the HACS action accepts that too. Try removing the `ignore` line: if HACS
validation still passes, keep it removed; otherwise restore it, or submit the icon to home-assistant/brands.

hassfest can be run locally (on Apple Silicon, `--platform linux/amd64` is needed):

```
docker run --rm --platform linux/amd64 -v "$PWD":/github/workspace ghcr.io/home-assistant/hassfest
```

`.env` holds `HA_SSH_TARGET=user@homeassistant.local`, the SSH target used by `deploy-ha-dev.sh`.

---

## Workflow

- **Do not commit unless explicitly asked.** Make changes, then wait for the user to say "commit".

## Style and conventions

- **No comments** unless the why is non-obvious.
- Pylint score must stay at **10.00/10**. HA component files use `# pylint: disable/enable=import-error` blocks around
  HA imports (unavailable outside HA). `max-line-length = 120` is set in `pyproject.toml`.
- SPDX licence headers on all files (GPL-3.0-or-later for Python, CC0-1.0 for config, CI and docs); binary files get a
  `.license` sidecar. REUSE compliance is checked by CI.
