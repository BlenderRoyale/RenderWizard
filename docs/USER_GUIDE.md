# Render Network Wizard User Guide

**Beta v1**

Render Network Wizard uploads a Blender scene to Render Network, submits render jobs, and downloads approved frames. Open it from **3D Viewport → N → Render Wizard**.

## Install and connect

1. In Blender 4.5 or later, open **Edit → Preferences → Add-ons**. From the top-right menu, choose **Install from Disk…** and select the extension ZIP. Enable **Render Network Wizard** if needed.
2. Expand **Render Network Wizard** in **Add-ons**. Enter your Render Network API key and click **Save API Key**. Use **Open Render Network** in Preferences to open the website in your default browser. A fixed mask confirms that a key is saved. To change it, enter a new value in **Replacement API Key** and click **Replace API Key**.
3. Set the folders below, then save Blender Preferences if automatic preference saving is off.
4. Open the **Render Wizard** sidebar and click **Connect to Network**. The account name and available RNDR Credits appear above **Select Section**. This button also refreshes the recent scene and job lists.

| Preference | What it controls |
|---|---|
| **Default Package Folder** | Where scene ZIPs are kept. If blank, the add-on creates `Documents/Render Wizard/Packages` under your home folder as needed. |
| **Default Download Folder** | An existing folder for rendered files. A **Folder Override** takes precedence. |

In Preferences, **Approval and Downloads** lets you set **Default Auto-Approve Frames** and **Default Auto-Download Frames**. Both default to off. Explicit choices in a scene’s render form override these defaults for that scene during the current session.

On Windows, an installed extension encrypts the saved API key for your Windows account. Blender’s native uninstall removes the extension’s key file. The development loader and other platforms keep the key in memory for the current session.

**Working from source?** Open `reload_b3d_wizard.py` from the project folder in Blender’s **Text Editor** and click **Run Script**. The panel appears in the same place. Look for **Render Network Wizard** in **Preferences → Add-ons** to find the development settings. Development folder settings survive source reloads and reset when Blender closes.

## Uninstall

In **Edit → Preferences → Add-ons**, expand **Render Network Wizard**, click **Uninstall**, and confirm. Blender disables and removes that installed extension, including its saved key. A separate token file or environment variable you configured remains under your control. If you use the development loader, close Blender to end the source-loaded session.

## Package and upload

In **Select Section**, choose **Upload & Render**. Check the open scene’s frame range, FPS, resolution, and samples where shown. Packaging uses a disposable copy of the scene. The original file and asset paths remain unchanged.

Click **Scene Diagnostics** for a local check before uploading. It checks a disposable copy and shows embedded resources, staged linked libraries, external files such as image sequences, UDIMs, VDBs, Alembic sequences, USD layers and assets, and supported simulation caches. Missing paths block packaging. For the full list, open the add-on’s Preferences.

**Scene Python blocks packaging.** Remove Python Text Editor blocks and external script references from a copy intended for rendering. This includes development scripts still open as Text datablocks. Closing the editor alone keeps the datablock. For drivers that need Python, bake the result to keyframes or rewrite the driver as a simple Blender expression. If the report names a linked library, fix that file or create a render-safe copy of it.

Bake simulation caches before packaging. For fluid and smoke, use **Modular** or **All**. The wizard can offer to check the last saved file if taking a snapshot of the current scene could write live caches. Unsaved edits are excluded when you choose that option. Text notes that look like asset paths are shown as hints. Review them separately because their references are not rewritten.

Click **Package and Upload**. Follow the packaging, upload, and processing status in **Prepare Scene**. The ZIP has a unique filename and remains on disk even if the upload fails. Inside it, the main `.blend` keeps its original filename. External files appear in folders such as `VDB/`, `Sequence/`, and `Libraries/`. Keep the whole folder structure when extracting the archive. Look for **Saved Scene ZIP** in **Prepare Scene** or in the add-on’s Preferences.

## Review and submit

When the uploaded scene is **Ready**, one form shows **Scene and Advanced Settings**, **Render Settings**, and **Submit Render**. **Prepare Scene** collapses below it. Reopen it when you want to package another scene.

- Confirm the Blender scene, width, height, FPS, and samples. Then check **Frames**, **Engine version**, **Render tier**, **Format**, and **Bit Depth**. PNG offers 8 or 16 bits. OpenEXR offers 16 or 32 bits, with **Compression** and **Multilayer** under **OpenEXR Options**. For a one-frame test, enter a single number such as `1`. The API can assign Economy to Blender jobs without a render plugin.
- Under **Approval and Downloads**, **Auto-approve frames** and **Auto-download** initially follow Preferences, and you can change them for this scene. To download automatically, enable both and set a destination. Otherwise, approve frames in the Render Network portal when needed.
- Click **Submit Render** and confirm. Submission may spend RNDR Credits. **Tracked Render** shows progress and provides **Open Job in Browser**. Keep Blender open for automatic download.

## Find and download a job

1. Choose **Scenes & Jobs** under **Select Section**. Click **Connect to Network** if the lists need refreshing.
2. Select a row under **Recent Jobs** and click **Inspect Selected Job**. Check the status and thumbnail when available. **Open Job in Browser** opens that specific job in your default browser.
3. When approved frames are available, click **Download Frames**. Use **Folder Override** if needed. The add-on creates a new subfolder for the files.
4. To reuse an existing upload, select it under **Recent Scenes** and click **Inspect Selected Scene**. A ready Blender scene opens in **Upload & Render**. If processing outlasts the add-on’s wait, use this same list to check again.

## Troubleshooting

| What you see | What to check |
|---|---|
| Online access is blocked | Enable **Allow Online Access** in Blender’s Preferences and reconnect. |
| The account doesn’t load | Check that the key is saved and has access to the account, scenes, and jobs. A saved API key is enough for normal use. |
| Packaging stops on dependencies | Open the add-on’s Preferences and read the listed paths. Relink missing files or bake unsupported caches, then rerun Scene Diagnostics. Check sequence and simulation-cache frame ranges against the frames you expect to render, even if Diagnostics reports the package is portable. |
| The report lists a packed library | Unpack the library in a working copy, then rerun Scene Diagnostics so its contents can be checked. |
| Upload failed after packaging | Look for **Saved Scene ZIP**. The completed archive remains in the package folder. Use **Connect to Network** and inspect the scene if Render Network already created it. |
| **Download Frames** is missing | Inspect the job again and check in the portal that it has approved frames and has not expired. Verify the destination folder before downloading. |
| Auto-download keeps waiting | Open the job in the browser and check whether downloads are still available. If Blender reports that it saved your files, open a frame locally to confirm it is readable. |

[Developer guide](DEVELOPER_GUIDE.md)
