<!--
SPDX-FileCopyrightText: 2020-2026 Dimitris Lampridis <dlampridis@gmail.com>
SPDX-FileCopyrightText: 2026 Renaud Bruyeron <bruyeron@gmail.com>

SPDX-License-Identifier: CC0-1.0
-->

# Devialet Expert (pre Core Infinity) Remote for Home Assistant

Unofficial Home Assistant custom component for Devialet Expert amplifiers from before the
Core Infinity board: both Pro and non-Pro models. Amplifiers with the Core Infinity board are
not supported.

It exposes the amplifier as a `media_player` entity with power, mute, volume and source
selection. The UDP protocol is implemented by the
[`pydevialet-expert-nonpro`](https://github.com/gnulabis/devimote) library, maintained
upstream by Dimitris Lampridis; this repository contains only the Home Assistant
integration.

![Home Assistant integration](doc/images/ha-integration.png)

## Network requirements

The amp broadcasts UDP status packets on port 45454. Home Assistant must be able to receive
these broadcasts. If HA is on a different subnet, configure a **UDP broadcast relay** on your
router/firewall to forward port 45454 broadcasts to the HA host. Port 45455 (commands) must
be reachable from HA to the amp — a standard firewall allow rule is sufficient.

## Installation

**Via HACS** — add this repository as a custom repository, then install
"Devialet Expert (pre Core Infinity) Remote".

**Manually** — copy `custom_components/devialet_expert_remote/` into your HA
`config/custom_components/` directory and restart Home Assistant.

Then go to Settings → Integrations → Add Integration → search for "Devialet".

Requires Home Assistant 2024.4.0 or later. The component polls the amplifier every 30
seconds and also refreshes immediately after any command (volume, mute, power, source).

## Development

```bash
uv sync                                         # installs pylint and the library
uv run python -m pylint custom_components       # must stay at 10.00/10
uvx --from 'reuse[charset-normalizer]' reuse lint
```

Deploy directly to a local HA instance over SSH:

```bash
cp .env.example .env   # set HA_SSH_TARGET=homeassistant@<your-ha-host>
./deploy-ha-dev.sh
```
