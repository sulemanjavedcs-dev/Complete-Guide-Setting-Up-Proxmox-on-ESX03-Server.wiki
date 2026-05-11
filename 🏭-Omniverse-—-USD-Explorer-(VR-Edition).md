## 📋 Table of Contents
 
- [Overview](#-overview)
- [Why Explorer Instead of Composer?](#-why-explorer-instead-of-composer)
- [System Requirements](#-system-requirements)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Building the App](#-building-the-app)
- [Launching the App](#-launching-the-app)
- [Connecting a VR Headset (Pico via SteamVR)](#-connecting-a-vr-headset-pico-via-steamvr)
- [Connecting to Nucleus Server](#-connecting-to-nucleus-server)
- [Project Structure](#-project-structure)
- [Configuration Reference](#-configuration-reference)
- [Troubleshooting](#-troubleshooting)
- [Known Limitations](#-known-limitations)
- [Additional Resources](#-additional-resources)
---
 
## 🔍 Overview
 
**Smart Factory Lab USD Explorer** is a customised NVIDIA Omniverse application built on the [Kit App Template](https://github.com/NVIDIA-Omniverse/kit-app-template). It provides a **protected, immersive viewing environment** for OpenUSD-based factory digital twin scenes.
 
Key capabilities:
 
- **Read-only by design** — visitors cannot move, delete, or modify scene objects, making it safe for guided VR walkthroughs and stakeholder presentations
- **VR support via OpenXR** — works with Pico headsets through SteamVR as the OpenXR runtime
- **Nucleus integration** — connects to an enterprise Nucleus server for live, shared scene access
- **Collaboration tools** — includes Markup, Waypoint, Measure, Section, and Screenshot tools for reviewing scenes without editing them
---
 
## 🛡️ Why Explorer Instead of Composer?
 
| Feature | USD Explorer (this app) | USD Composer |
|---|---|---|
| View & navigate scenes | ✅ | ✅ |
| VR walkthrough | ✅ | ✅ |
| Edit / move objects | ❌ Protected | ✅ |
| Safe for presentations | ✅ Ideal | ⚠️ Risk of accidental edits |
| Markup, Measure, Waypoints | ✅ | Limited |
| Designed for large scenes | ✅ Primary purpose | Secondary |
 
> **Use case:** When presenting factory layouts to stakeholders or running team walkthroughs in VR, USD Explorer prevents accidental scene modifications that are difficult to undo.
 
---
 
## 💻 System Requirements
 
| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| GPU | NVIDIA RTX (8 GB VRAM) | RTX 3070 or better, 12 GB+ VRAM |
| GPU Driver | 551.78 | **581.42** (Game Ready or Studio) |
| RAM | 16 GB | 32 GB |
| Storage | 20 GB free | 50 GB+ (for scene assets and cache) |
| Internet | Required (initial setup) | Broadband recommended |
| VR Headset | Any OpenXR-compatible | Pico 4 / Pico Neo 3 via SteamVR |
 
> ⚠️ **Driver Warning:** NVIDIA driver versions **570.00–573.39** are in a known broken range for Omniverse RTX. The app will launch but the RTX viewport will be stuck at `0.00%`. Install driver **581.42** or newer before using this app.
 
---
 
## 📦 Prerequisites
 
Install the following before building:
 
### Required
 
1. **[Git](https://git-scm.com/downloads)** — version control
2. **[Git LFS](https://git-lfs.com/)** — for large file support (required by Kit SDK)
   ```powershell
   git lfs install
   ```
 
3. **NVIDIA GPU Driver 581.42+** — [Download here](https://www.nvidia.com/Download/index.aspx)  
   Choose **Game Ready** or **Studio** driver. Perform a **Clean Install**.
### For VR (Pico headset)
 
4. **[SteamVR](https://store.steampowered.com/app/250820/SteamVR/)** — installed via Steam
5. **[Pico Connect](https://www.picoxr.com/global/software/pico-link)** — PC streaming client for Pico headsets
6. Set SteamVR as your system OpenXR runtime:
   - Open SteamVR → **Settings → OpenXR**
   - Click **"Set SteamVR as OpenXR Runtime"**
### Optional
 
- **[VS Code](https://code.visualstudio.com/)** — recommended IDE for `.kit` file editing
---
 
## 🚀 Installation
 
### Step 1 — Clone the Repository
 
```powershell
git clone https://github.com/NVIDIA-Omniverse/kit-app-template.git
cd kit-app-template
```
 
### Step 2 — Create the Smart Factory Explorer App
 
Run the interactive template wizard:
 
```powershell
.\repo.bat template new
```
 
When prompted, enter the following:
 
| Prompt | Value |
|---|---|
| Select what to create | `Application` |
| Select desired template | `USD Explorer` |
| Name of .kit file | `smartfactorylab.usd_exp` |
| Application display name | `Smart Factory Lab USD Explorer` |
| Version | `0.1.0` |
| Accept licensing terms | `Yes` |
| Add application layers | `No` |
 
> **Note:** On first run you will be asked to accept the [NVIDIA Software License Agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/) and [Product-Specific Terms for NVIDIA Omniverse](https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/).
 
### Step 3 — Enable XR/VR Support
 
Open the generated kit file at:
```
source/apps/smartfactorylab.usd_exp.kit
```
 
Add the following to the `[dependencies]` section:
 
```toml
[dependencies]
"omni.kit.xr.bundle.generic" = {}
```
 
> ⚠️ **Important:** Do **not** add `omni.kit.xr.plugin.steamvr` or `omni.kit.xr.profile.vr` — these packages are not available in the Kit 110 registry and will cause a build failure. VR connectivity is handled through the OpenXR path via SteamVR as the system runtime.
 
---
 
## 🔨 Building the App
 
```powershell
.\repo.bat build
```
 
**What happens during build:**
- Downloads the Omniverse Kit SDK (several GB — takes 15–30 min on first run)
- Resolves and caches all extension dependencies
- Compiles the application
**Successful output:**
```
BUILD (RELEASE) SUCCEEDED (Took XX.XX seconds)
```
 
> If you encounter a PowerShell execution policy error, run:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```
 
---
 
## ▶️ Launching the App
 
```powershell
.\repo.bat launch
```
 
Select `smartfactorylab.usd_exp` from the list when prompted.
 
> ⏱️ **First launch takes 5–8 minutes** as shaders compile for the first time. Subsequent launches are significantly faster.
 
On successful launch, the app opens with:
- A 3D viewport with RTX rendering
- Stage hierarchy panel (right side)
- Toolbar: Orbit, Teleport, Markup, Waypoint, Measure, Section, Screenshot
- **XR tab** in the Properties panel for VR connection
---
 
## 🥽 Connecting a VR Headset (Pico via SteamVR)
 
### One-Time Setup
 
1. Install **Pico Connect** on your PC and pair your headset
2. In SteamVR → **Settings → OpenXR** → click **"Set SteamVR as OpenXR Runtime"**
3. Update SteamVR to the latest version (required for OpenXR API 1.1.x compatibility)
### Per-Session Connection
 
1. Put on your Pico headset and open **Pico Connect** from inside the headset
2. Launch **Pico Connect** on your PC and confirm the connection
3. Open **SteamVR** — confirm the headset appears as connected (green indicator)
4. Launch the USD Explorer app: `.\repo.bat launch`
5. Open your USD scene file from the Nucleus server
6. In the right panel, click the **XR** tab
7. Confirm settings:
   | Setting | Value |
   |---|---|
   | Select Experience Type | Virtual Reality Experience |
   | Selected Output Plugin | OpenXR |
   | OpenXR Runtime | System OpenXR |
   | Quality Preset | Balanced (or Quality) |
   | Dominant Hand | Right (or Left) |
8. Click **"Start XR"**
### Stopping VR
 
Click **"Stop XR"** in the XR panel to return to desktop mode.
 
---
 
## 🔗 Connecting to Nucleus Server
 
This app connects to an enterprise Nucleus server for shared USD asset access.
 
1. In the **Content Browser** (bottom panel), navigate to `omniverse://`
2. Select your Nucleus server from the list
3. Authenticate if prompted
4. Browse to your scene file (`.usd` / `.usda` / `.usdc`) and open it
**Connection status** appears in the bottom-left of the Content Browser:
- 🟢 Green dot — Connected
- 🔴 Red dot — Disconnected (check network or Nucleus service status)
---
 
## 📁 Project Structure
 
```
kit-app-template/
├── source/
│   ├── apps/
│   │   └── smartfactorylab.usd_exp.kit              # Main app configuration
│   └── extensions/
│       └── smartfactorylab.usd_explorer_setup_extension/  # Setup extension
├── tools/                                            # Build and repo tooling
├── _build/
│   └── windows-x86_64/
│       └── release/
│           ├── kit/                                  # Kit SDK runtime
│           ├── extscache/                            # Cached extensions
│           └── logs/                                 # Application logs
├── repo.bat                                          # Windows build entry point
└── repo.toml                                         # Repo configuration
```
 
---
 
## ⚙️ Configuration Reference
 
### Key `.kit` File Settings
 
```toml
[dependencies]
# Core USD Explorer template
"omni.kit.usd_explorer" = {}
 
# XR / VR support — OpenXR path, compatible with SteamVR runtime
# NOTE: omni.kit.xr.plugin.steamvr is NOT available in Kit 110 — do not add it
"omni.kit.xr.bundle.generic" = {}
 
[settings]
# Disable persistent user settings (keeps app clean between sessions)
app.settings.persistent = false
 
# Mute non-critical USD diagnostics
persistent.app.usd.muteUsdDiagnostics = true
```
 
### Performance Tuning for Large Scenes
 
Add these to your `.kit` file under `[settings]` for scenes larger than ~50 MB:
 
```toml
[settings]
# Suppress geometry streaming transform warnings
rtx.hydra.readTransformsFromFabricInRenderDelegate = false
 
# Increase texture streaming budget (in MB)
rtx.texturestreaming.streamingBudgetMB = 4096
```
 
---
 
## 🔧 Troubleshooting
 
### RTX viewport stuck at 0.00% on launch
 
**Cause:** NVIDIA driver version is in the known broken range (570.00–573.39).  
**Fix:** Install driver **581.42** or newer using the **Clean Install** option.
 
```
Unsupported range: [570.00, 573.39]
Recommended:       581.42 (Game Ready / Studio / RTX-Quadro)
```
 
---
 
### SteamVR does not appear in the XR output plugin dropdown
 
**Cause:** `omni.kit.xr.plugin.steamvr` is not available in the Kit 110 registry.  
**Fix:** Use **OpenXR** as the output plugin. Set SteamVR as the system OpenXR runtime in SteamVR settings. Do not add the SteamVR plugin to your `.kit` dependencies.
 
---
 
### `XR_ERROR_API_VERSION_UNSUPPORTED` when clicking Start XR
 
**Cause:** Installed SteamVR version is too old for OpenXR API 1.1.x.  
**Fix:** Update SteamVR: Steam → Library → SteamVR → right-click → Update.
 
---
 
### Build fails: `No versions of omni.kit.xr.profile.vr`
 
**Cause:** `omni.kit.xr.profile.vr` does not exist in the Kit 110 registry.  
**Fix:** Remove it from your `.kit` dependencies. Use only `omni.kit.xr.bundle.generic`.
 
---
 
### Build fails: `No versions of omni.kit.xr.plugin.steamvr`
 
**Cause:** Same as above — not available for this Kit SDK version.  
**Fix:** Remove it. Use the OpenXR path described in the installation steps.
 
---
 
### First launch is very slow
 
**Cause:** Normal — shaders compile on first run.  
**Expected:** 5–8 minutes on first launch. Under 2 minutes on subsequent launches.
 
---
 
### Scene loads but materials appear grey or missing
 
**Cause:** Asset paths pointing to Nucleus are not resolving correctly.  
**Fix:** Confirm the Nucleus server is connected (green dot in Content Browser). Check that all `omniverse://` references in the `.usd` file point to the correct server address.
 
---
 
### PowerShell script execution blocked
 
**Cause:** Windows execution policy prevents running scripts.  
**Fix:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
 
---
 
## ⚠️ Known Limitations
 
- **Read-only by design** — no object manipulation, transform editing, or property changes. This is intentional for safe presentations.
- **No SteamVR plugin** — Kit SDK 110 (Feature Branch) does not ship `omni.kit.xr.plugin.steamvr`. VR works through the OpenXR pathway only.
- **No multi-user editing** — collaboration is view-only. For multi-user editing workflows, use USD Composer.
- **Feature Branch SDK** — this build is based on Kit 110 Feature Branch, which is regularly updated and best suited for testing and prototyping. For stable production deployments, use the [Production Branch on NGC](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/omniverse/collections/omniverse_enterprise_25h1).
- **Windows only** — this guide covers Windows 10/11. Linux builds are possible via `repo.sh` but are not documented here.
---
 
## 📚 Additional Resources
 
| Resource | Link |
|---|---|
| Kit App Template (GitHub) | https://github.com/NVIDIA-Omniverse/kit-app-template |
| Kit SDK Companion Tutorial | https://docs.omniverse.nvidia.com/kit/docs/kit-app-template/latest/docs/intro.html |
| Omniverse Release Notes | https://docs.omniverse.nvidia.com/dev-overview/latest/omniverse-releases.html |
| NVIDIA Driver Downloads | https://www.nvidia.com/Download/index.aspx |
| SteamVR on Steam | https://store.steampowered.com/app/250820/SteamVR/ |
| Pico Connect Download | https://www.picoxr.com/global/software/pico-link |
| NGC Production Branch | https://catalog.ngc.nvidia.com/orgs/nvidia/teams/omniverse/collections/omniverse_enterprise_25h1 |
| Omniverse Kit SDK Manual | https://docs.omniverse.nvidia.com/kit/docs/kit-manual/latest/index.html |
| Official Troubleshooting Guide | https://github.com/NVIDIA-Omniverse/kit-app-template/blob/main/readme-assets/additional-docs/usage_and_troubleshooting.md |
 
---
 
## 📄 License
 
This project is built on the NVIDIA Omniverse Kit App Template and is governed by:
 
- [NVIDIA Software License Agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/)
- [Product-Specific Terms for NVIDIA Omniverse](https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/)
See the [`LICENSE`](./LICENSE) and [`PRODUCT_TERMS_OMNIVERSE`](./PRODUCT_TERMS_OMNIVERSE) files in the root of this repository.
 
---
 
<p align="center">
  Built with NVIDIA Omniverse Kit SDK &nbsp;·&nbsp; Smart Factory Lab &nbsp;·&nbsp; 2026
</p>