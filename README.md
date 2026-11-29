# Render Network Wizard

An unofficial, community-built Blender add-on for sending Cycles scenes to the Render Network for GPU rendering. Package your scene and its assets, check your render settings, submit a job, and download approved frames from Blender.

[Visit the website](https://blenderroyale.github.io/RenderWizard/) · [Download the Blender add-on](downloads/b3d_wizard-0.1.8.zip) · [Read the user guide](https://blenderroyale.github.io/RenderWizard/user-guide.html) · [Report an issue](https://github.com/BlenderRoyale/RenderWizard/issues)

## What it does

- **Prepare and check your scene.** Scene Diagnostics checks a disposable copy for missing or unsupported dependencies. The packer stages supported external assets, including linked libraries and image sequences. The original scene and asset paths stay intact.
- **Package and upload.** The Wizard saves a local ZIP, uploads it, and shows processing status. The ZIP stays on disk if the upload fails.
- **Review and submit.** Once the scene is ready, check the frame range, resolution, samples, engine version, tier, and output settings before submitting a render.
- **Track jobs and download frames.** Find recent jobs, check progress, open a job in the Render Network portal, and download approved frames to a folder you choose.

## Get started

You'll need **Blender 4.5 or later**, a Render Network account, and a [Render Network API key](https://know.rendernetwork.com/getting-started/using-the-render-network-manager-app-and-render-network-api/render-network-api-access).

1. Download the release ZIP and keep it intact. In Blender, go to **Edit → Preferences → Add-ons**, then choose **Install from Disk…** from the top-right menu.
2. Expand **Render Network Wizard**, enter your key, and click **Save API Key**. Set your package and download folders there if you want to choose where files are saved.
3. In the 3D Viewport, press **N**, open **Render Wizard**, and click **Connect to Network**.
4. Run **Scene Diagnostics**, then **Package and Upload**. Once the scene is ready, render one representative frame and check it before submitting the full range.

> [!WARNING]
> This add-on is in beta. Always run a test frame. Check the lighting, textures, and output before committing credits to a full render. Keep API keys out of screenshots, logs, and issue reports.

## Repository files

This repository hosts the GitHub Pages site, documentation, and installable release. The extension's Python modules are inside the ZIP.

| File or folder | What it contains |
| --- | --- |
| [`index.html`](index.html) | Download page, quick start, and tutorial section |
| [`user-guide.html`](user-guide.html) | Full web guide for installation, rendering, and troubleshooting |
| [`styles.css`](styles.css) | Shared styles, responsive layouts, and hero animation |
| [`assets/`](assets/) | Website logos and artwork |
| [`downloads/`](downloads/) | Installable Blender extension ZIP |
| [`docs/`](docs/) | Markdown user and developer guides |
| [`.nojekyll`](.nojekyll) | Serves the static site directly from the repository root |

The extension archive contains the Blender manifest and sidebar, the background worker and scene packer, and credential storage. See the [developer guide](docs/DEVELOPER_GUIDE.md) for the module map and development workflow.

## Feedback and license

For a bug report, include your Blender and Wizard versions, the steps to reproduce it, and what you expected to see. For a packaging problem, include the dependency type and any relevant error text with private paths and credentials removed. [Open a GitHub issue](https://github.com/BlenderRoyale/RenderWizard/issues).

The Blender extension manifest declares **GPL-3.0-or-later** for the extension.
