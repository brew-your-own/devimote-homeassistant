..
   SPDX-FileCopyrightText: 2020-2026 Dimitris Lampridis <dlampridis@gmail.com>
   SPDX-FileCopyrightText: 2026 Renaud Bruyeron <bruyeron@gmail.com>
   SPDX-License-Identifier: CC0-1.0

=========
Changelog
=========

0.5.0
=====

Changed
-------
- The component requires the upstream library v0.3.0, renamed from ``pydevialet-expert-nonpro``
  to ``devimote`` (distribution and import package). This version decodes Expert Pro status
  packets, strips the NUL padding from device and input names, and shares the status port
  with other programs on macOS and BSD.

0.4.1
=====

Changed
-------
- The manifest links point to the repository's new name,
  https://github.com/brew-your-own/devimote-homeassistant.
- The README states which amplifiers are supported: Devialet Expert models from before the
  Core Infinity board, both Pro and non-Pro.
- The integration is named "Devialet Expert (pre Core Infinity) Remote", and the device model
  "Expert (pre Core Infinity)", instead of "(non-Pro)": Pro models are supported too.

0.4.0
=====

Changed
-------
- This repository now contains only the Home Assistant custom component. The
  ``pydevialet-expert-nonpro`` library, CLI, Kivy GUI and Wireshark dissectors are
  maintained upstream at https://github.com/gnulabis/devimote.
- The component requires ``pydevialet-expert-nonpro`` v0.2.0 from the upstream repository.
  With a configured host, this version ignores status broadcasts from other senders.
- The manifest now passes hassfest: keys are sorted, the requirement has no spaces, and the
  minimum Home Assistant version moved to ``hacs.json``. The brand icon is now 256 px, with a
  512 px ``icon@2x.png``.
- CI validates the integration with hassfest and the HACS action.
- The manifest declares the ``media_entertainment.speakers_audio`` category.
- A ``LICENSE`` file at the repository root, so GitHub and HACS detect the licence.

Added
-----
- Home Assistant custom component (``custom_components/devialet_expert_remote``), installable
  via HACS: exposes the amplifier as a ``media_player`` entity with power, mute, volume and
  source selection. Configured from the UI (config flow), polls every 30 seconds and refreshes
  after each command. Requires Home Assistant 2024.4.0 or later.
- ``deploy-ha-dev.sh``: copies the custom component to a Home Assistant host over SSH for
  development (target set via ``HA_SSH_TARGET`` in ``.env``).
