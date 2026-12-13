# OmniShell Widgets

Widgets for OmniShell, the Luau shell in [OmniWM](https://github.com/OmniNull/OmniWM), published by OmniNull. Install them from **Community** in OmniWM.

| Widget | Folder | What it shows |
|---|---|---|
| **Omni Monitor** | [`widgets/omni-monitor`](widgets/omni-monitor) | CPU, memory, network, disk and power in three looks: Readout, Orbit and Trace. |

## Layout

Each widget lives in `widgets/<name>/` with its `component.manifest.luau`, and the folder name is its install name. Community finds the widgets through this repository's `omniwm-package` topic and lists each one that passes its checks. See [Publish to Community](https://omniwm.app/omnishell/guides/publish/).

To publish a new version of a widget, raise `version` in its manifest and push. Community publishes the first commit where the new version passes its checks.

## Licence

Every widget here is licensed under the GNU General Public License, version 2 only (`GPL-2.0-only`). See [LICENSE](LICENSE); Community includes it in each published widget.
