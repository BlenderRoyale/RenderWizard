# Render Network Wizard Developer Guide

Render Network Wizard is a Blender extension with a native N-panel UI. The extension targets Blender 4.5 and later. The current development checks use Blender 5.0 on Windows.

[User guide](USER_GUIDE.md)

## Work from source

1. Keep `reload_b3d_wizard.py` beside the `b3d_wizard/` folder.
2. In Blender, open the loader from disk in the **Text Editor** and click **Run Script**. Open **3D Viewport → N → Render Wizard**.
3. Run the loader again after edits. If the loader itself changed, reload that text from disk first. Reloads queue while an operation or render tracking is active.
4. Open **Edit → Preferences → Add-ons** for the development **Render Network Wizard** panel. Its folder settings and approval/download defaults persist across source reloads in the current Blender session. The installed extension stores defaults in Blender Preferences. Explicit render form choices are kept per scene for the session and survive development reloads. Use a separate Blender profile when testing an installed ZIP and development code.

## Code map

| File | Responsibility |
|---|---|
| `b3d_wizard/__init__.py` | Extension registration, Preferences, sidebar properties and panels, disposable scene snapshots, and render request construction. |
| `b3d_wizard/runtime.py` | Starts subprocesses, reads worker events, tracks scene/job state, and updates Blender on its main thread. |
| `b3d_wizard/worker.py` | Render Network HTTP client, ZIP retention and transfer, scene/job polling, thumbnails, and frame downloads. |
| `b3d_wizard/pack_scene.py` | Shared background packer. Stages resources, reopens the scene to validate relative paths, and optionally writes the ZIP. |
| `b3d_wizard/credentials.py` | Masked key input, Windows DPAPI storage, and session-only storage on other platforms. |
| `b3d_wizard/blender_manifest.toml` | Extension ID, display metadata, version, permissions, and build exclusions. |
| `package_scene_probe.py` | Standalone interface for testing the shared packer locally. |

**Upload lifecycle:** Save a disposable scene copy → pack and stage dependencies → reopen and verify → publish a unique local ZIP → upload → poll for scene readiness → populate the render form. Upload alone does not submit a job.

The ZIP keeps the main scene at the root under its original filename. Supported external dependencies are grouped under `VDB/`, `Sequence/`, `Libraries/`, `USD/`, `Alembic/`, `Caches/`, `UDIM/`, `Images/`, `Audio/`, `Video/`, `Fonts/`, or `Other/` when used. Source subfolders include a short hash to separate matching names. Embedded resources stay in their Blender files. Implicit `blendcache_<scene>` directories stay beside the Blender file that uses them because Blender resolves them by filename. **Scene Diagnostics** runs the same staging and verification without writing a permanent ZIP, reading a key, or making network requests.

Keep the internal ID `b3d_wizard` stable. Installed preferences use the extension’s full Blender namespace. The development loader registers the source package directly and exposes its own panel in **Preferences → Add-ons**.

## Validate and build

Run these commands from the project root. Put Blender on your PATH or substitute the full executable path. Use an existing output directory outside the extension source.

```powershell
blender --background --factory-startup --offline-mode --python-exit-code 7 --python reload_b3d_wizard.py --python reload_b3d_wizard.py
$outputDir = Join-Path $env:TEMP "render-wizard-build"
New-Item -ItemType Directory -Force -Path $outputDir | Out-Null
blender --factory-startup --command extension build --source-dir b3d_wizard --output-dir $outputDir
blender --factory-startup --command extension validate (Join-Path $outputDir "b3d_wizard-1.0.0-beta.1.zip")
```

For a UI pass, check both source loading and installation in an isolated profile. In **Upload & Render**, check the local scene view, an in-progress upload, and the ready form. Test the existing output presets through the new **Format** and **Bit Depth** controls. PNG should omit EXR-only fields. OpenEXR should serialize `compression` and `multilayered`. In **Scenes & Jobs**, check job inspection, thumbnail fallback, and download readiness. Run worker checks with a dummy key and mocked HTTP for failed uploads and downloads. Confirm that the local ZIP survives a failed request. Check diagnostic redaction with dummy credentials and signed URLs in both success and error responses. A live submission can spend credits and should be an explicit test.

## Credentials and network boundaries

- The API key input is masked and stays out of scenes and the extension archive. The saved-key mask is a display label. The editable field only holds a pending key and clears after a successful save. An installed Windows extension stores a DPAPI-encrypted blob in Blender’s extension user-data folder. Older encrypted blobs migrate from the Blender config directory. Native uninstall removes the extension user-data folder. Development loading and other platforms use session memory.
- A saved key is passed to the worker through standard input. Without one, the worker checks `RENDER_NETWORK_API_TOKEN` and then the existing legacy token-file fallback, which has no Preferences field. Keep keys and local config out of commits, logs, and test fixtures.
- Requests respect Blender’s **Allow Online Access** setting. Keep API bearer headers scoped to Render Network. Presigned storage transfers use separate requests without that header.

## Current limits

- The packer stages nested linked libraries, numbered image and Alembic sequences, VDBs, USD dependencies resolved by Blender’s OpenUSD libraries, and supported point and fluid cache folders. It reopens the staged files, including linked libraries, to check package-relative paths. Missing or unsupported paths can block packaging. The shared packer scans the root scene and readable linked libraries for Python text, external Python paths, and drivers outside Blender’s simple expression subset before publishing a ZIP. Background Blender runs with auto-execution disabled. Text marked as a module, Python file extensions or shebangs, and Python-like syntax in unnamed text are blocking signals. An opaque packed library blocks the check until unpacked. The scan is a compatibility check and does not certify arbitrary scene contents. Verification checks that dependencies resolve inside the staged package. Fluid Replay and unbaked implicit caches block packaging. So do unsupported Geometry Nodes disk bakes and USD paths that still resolve outside the staged project. Recognized node and custom-property file paths are remapped. Inferred strings carry a warning, and asset paths in ordinary text are reported as hints. Dynamic paths and third-party cache formats require separate review. It does not validate asset contents, render the result, or establish that Render Network accepts every multi-file package.
- Browsing shows the latest 25 scenes and jobs. The add-on tracks one submitted render at a time. Scene processing checks run about every five seconds and job checks about every ten. Automatic downloads require Blender to remain open.
- Path verification can pass with incomplete baked simulation frames. A missing fluid frame was reproduced in Blender 5.0. Confirm the cache covers the intended frame range separately.
- Automatic download has no readiness timeout after a job finishes. An expired job can keep polling if the API reports its expiration separately from the job state. A truncated storage response can be published if the server closes the stream without an error. The downloader currently does not verify the received length against the response header.
- Error-body redaction masks the active token and signed URLs. Successful response logging masks URL strings but does not yet mask a bare echo of the active token.
- The service determines eligible engines, render tiers, and download readiness. Treat the returned job details as the record of what the server accepted.
