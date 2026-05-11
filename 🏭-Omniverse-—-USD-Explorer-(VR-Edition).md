<html>
<body>
<hr>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-overview">Overview</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-why-explorer-instead-of-composer">Why Explorer Instead of Composer?</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-system-requirements">System Requirements</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-prerequisites">Prerequisites</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-installation">Installation</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-building-the-app">Building the App</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-launching-the-app">Launching the App</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-connecting-a-vr-headset-pico-via-steamvr">Connecting a VR Headset (Pico via SteamVR)</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-connecting-to-nucleus-server">Connecting to Nucleus Server</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-project-structure">Project Structure</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-configuration-reference">Configuration Reference</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-known-limitations">Known Limitations</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-additional-resources">Additional Resources</a></li>
</ul>
<hr>
<h2>🔍 Overview</h2>
<p><strong>Smart Factory Lab USD Explorer</strong> is a customised NVIDIA Omniverse application built on the <a href="https://github.com/NVIDIA-Omniverse/kit-app-template">Kit App Template</a>. It provides a <strong>protected, immersive viewing environment</strong> for OpenUSD-based factory digital twin scenes.</p>
<p>Key capabilities:</p>
<ul>
<li><strong>Read-only by design</strong> — visitors cannot move, delete, or modify scene objects, making it safe for guided VR walkthroughs and stakeholder presentations</li>
<li><strong>VR support via OpenXR</strong> — works with Pico headsets through SteamVR as the OpenXR runtime</li>
<li><strong>Nucleus integration</strong> — connects to an enterprise Nucleus server for live, shared scene access</li>
<li><strong>Collaboration tools</strong> — includes Markup, Waypoint, Measure, Section, and Screenshot tools for reviewing scenes without editing them</li>
</ul>
<hr>
<h2>🛡️ Why Explorer Instead of Composer?</h2>

Feature | USD Explorer (this app) | USD Composer
-- | -- | --
View & navigate scenes | ✅ | ✅
VR walkthrough | ✅ | ✅
Edit / move objects | ❌ Protected | ✅
Safe for presentations | ✅ Ideal | ⚠️ Risk of accidental edits
Markup, Measure, Waypoints | ✅ | Limited
Designed for large scenes | ✅ Primary purpose | Secondary


<hr>
<h2>📄 License</h2>
<p>This project is built on the NVIDIA Omniverse Kit App Template and is governed by:</p>
<ul>
<li><a href="https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/">NVIDIA Software License Agreement</a></li>
<li><a href="https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/">Product-Specific Terms for NVIDIA Omniverse</a></li>
</ul>
<p>See the <a href="https://claude.ai/chat/LICENSE"><code>LICENSE</code></a> and <a href="https://claude.ai/chat/PRODUCT_TERMS_OMNIVERSE"><code>PRODUCT_TERMS_OMNIVERSE</code></a> files in the root of this repository.</p>
<hr>
&lt;p align="center"&gt;
  Built with NVIDIA Omniverse Kit SDK &amp;nbsp;·&amp;nbsp; Smart Factory Lab &amp;nbsp;·&amp;nbsp; 2026
&lt;/p&gt;</body></html><!--EndFragment-->
</body>
</html># 🏭 Smart Factory Lab — USD Explorer (VR Edition)

> A **read-only, VR-enabled** digital twin viewer for Smart Factory environments, built on NVIDIA Omniverse Kit SDK. Designed for safe, immersive presentations where collaborators can explore 3D factory scenes in VR without accidentally modifying anything.

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-blue?logo=windows)
![Kit SDK](https://img.shields.io/badge/Omniverse%20Kit%20SDK-110%20(Feature%20Branch)-green?logo=nvidia)
![VR](https://img.shields.io/badge/VR-OpenXR%20%7C%20SteamVR-purple?logo=steam)
![License](https://img.shields.io/badge/License-NVIDIA%20Omniverse-lightgrey)

---

## 📋 Table of Contents

- [[Overview](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-overview)](#-overview)
- [[Why Explorer Instead of Composer?](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-why-explorer-instead-of-composer)](#-why-explorer-instead-of-composer)
- [[System Requirements](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-system-requirements)](#-system-requirements)
- [[Prerequisites](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-prerequisites)](#-prerequisites)
- [[Installation](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-installation)](#-installation)
- [[Building the App](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-building-the-app)](#-building-the-app)
- [[Launching the App](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-launching-the-app)](#-launching-the-app)
- [[Connecting a VR Headset (Pico via SteamVR)](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-connecting-a-vr-headset-pico-via-steamvr)](#-connecting-a-vr-headset-pico-via-steamvr)
- [[Connecting to Nucleus Server](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-connecting-to-nucleus-server)](#-connecting-to-nucleus-server)
- [[Project Structure](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-project-structure)](#-project-structure)
- [[Configuration Reference](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-configuration-reference)](#-configuration-reference)
- [[Troubleshooting](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-troubleshooting)](#-troubleshooting)
- [[Known Limitations](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-known-limitations)](#-known-limitations)
- [[Additional Resources](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-additional-resources)](#-additional-resources)

---

## 🔍 Overview

**Smart Factory Lab USD Explorer** is a customised NVIDIA Omniverse application built on the [[Kit App Template](https://github.com/NVIDIA-Omniverse/kit-app-template)](https://github.com/NVIDIA-Omniverse/kit-app-template). It provides a **protected, immersive viewing environment** for OpenUSD-based factory digital twin scenes.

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

1. **[[Git](https://git-scm.com/downloads)](https://git-scm.com/downloads)** — version control
2. **[[Git LFS](https://git-lfs.com/)](https://git-lfs.com/)** — for large file support (required by Kit SDK)

   ```powershell
   git lfs install
   ```

3. **NVIDIA GPU Driver 581.42+** — [[Download here](https://www.nvidia.com/Download/index.aspx)](https://www.nvidia.com/Download/index.aspx)  
   Choose **Game Ready** or **Studio** driver. Perform a **Clean Install**.

### For VR (Pico headset)

4. **[[SteamVR](https://store.steampowered.com/app/250820/SteamVR/)](https://store.steampowered.com/app/250820/SteamVR/)** — installed via Steam
5. **[[Pico Connect](https://www.picoxr.com/global/software/pico-link)](https://www.picoxr.com/global/software/pico-link)** — PC streaming client for Pico headsets
6. Set SteamVR as your system OpenXR runtime:
   - Open SteamVR → **Settings → OpenXR**
   - Click **"Set SteamVR as OpenXR Runtime"**

### Optional

- **[[VS Code](https://code.visualstudio.com/)](https://code.visualstudio.com/)** — recommended IDE for `.kit` file editing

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

> **Note:** On first run you will be asked to accept the [[NVIDIA Software License Agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/)](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/) and [[Product-Specific Terms for NVIDIA Omniverse](https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/)](https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/).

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
- **Feature Branch SDK** — this build is based on Kit 110 Feature Branch, which is regularly updated and best suited for testing and prototyping. For stable production deployments, use the [[Production Branch on NGC](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/omniverse/collections/omniverse_enterprise_25h1)](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/omniverse/collections/omniverse_enterprise_25h1).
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

- [[NVIDIA Software License Agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/)](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/)
- [[Product-Specific Terms for NVIDIA Omniverse](https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/)](https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/)

See the [`[LICENSE](https://claude.ai/chat/LICENSE)`](./LICENSE) and [`[PRODUCT_TERMS_OMNIVERSE](https://claude.ai/chat/PRODUCT_TERMS_OMNIVERSE)`](./PRODUCT_TERMS_OMNIVERSE) files in the root of this repository.

---

<p align="center">
  Built with NVIDIA Omniverse Kit SDK &nbsp;·&nbsp; Smart Factory Lab &nbsp;·&nbsp; 2026
</p><html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏭 Smart Factory Lab — USD Explorer (VR Edition)</h1>
<blockquote>
<p>A <strong>read-only, VR-enabled</strong> digital twin viewer for Smart Factory environments, built on NVIDIA Omniverse Kit SDK. Designed for safe, immersive presentations where collaborators can explore 3D factory scenes in VR without accidentally modifying anything.</p>
</blockquote>
<p><img src="https://img.shields.io/badge/Platform-Windows%2010%2F11-blue?logo=windows" alt="Platform">
<img src="https://img.shields.io/badge/Omniverse%20Kit%20SDK-110%20(Feature%20Branch)-green?logo=nvidia" alt="Kit SDK">
<img src="https://img.shields.io/badge/VR-OpenXR%20%7C%20SteamVR-purple?logo=steam" alt="VR">
<img src="https://img.shields.io/badge/License-NVIDIA%20Omniverse-lightgrey" alt="License"></p>
<hr>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-overview">Overview</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-why-explorer-instead-of-composer">Why Explorer Instead of Composer?</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-system-requirements">System Requirements</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-prerequisites">Prerequisites</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-installation">Installation</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-building-the-app">Building the App</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-launching-the-app">Launching the App</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-connecting-a-vr-headset-pico-via-steamvr">Connecting a VR Headset (Pico via SteamVR)</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-connecting-to-nucleus-server">Connecting to Nucleus Server</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-project-structure">Project Structure</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-configuration-reference">Configuration Reference</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-known-limitations">Known Limitations</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-additional-resources">Additional Resources</a></li>
</ul>
<hr>
<h2>🔍 Overview</h2>
<p><strong>Smart Factory Lab USD Explorer</strong> is a customised NVIDIA Omniverse application built on the <a href="https://github.com/NVIDIA-Omniverse/kit-app-template">Kit App Template</a>. It provides a <strong>protected, immersive viewing environment</strong> for OpenUSD-based factory digital twin scenes.</p>
<p>Key capabilities:</p>
<ul>
<li><strong>Read-only by design</strong> — visitors cannot move, delete, or modify scene objects, making it safe for guided VR walkthroughs and stakeholder presentations</li>
<li><strong>VR support via OpenXR</strong> — works with Pico headsets through SteamVR as the OpenXR runtime</li>
<li><strong>Nucleus integration</strong> — connects to an enterprise Nucleus server for live, shared scene access</li>
<li><strong>Collaboration tools</strong> — includes Markup, Waypoint, Measure, Section, and Screenshot tools for reviewing scenes without editing them</li>
</ul>
<hr>
<h2>🛡️ Why Explorer Instead of Composer?</h2>

Feature | USD Explorer (this app) | USD Composer
-- | -- | --
View & navigate scenes | ✅ | ✅
VR walkthrough | ✅ | ✅
Edit / move objects | ❌ Protected | ✅
Safe for presentations | ✅ Ideal | ⚠️ Risk of accidental edits
Markup, Measure, Waypoints | ✅ | Limited
Designed for large scenes | ✅ Primary purpose | Secondary


<hr>
<h2>📄 License</h2>
<p>This project is built on the NVIDIA Omniverse Kit App Template and is governed by:</p>
<ul>
<li><a href="https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/">NVIDIA Software License Agreement</a></li>
<li><a href="https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/">Product-Specific Terms for NVIDIA Omniverse</a></li>
</ul>
<p>See the <a href="https://claude.ai/chat/LICENSE"><code>LICENSE</code></a> and <a href="https://claude.ai/chat/PRODUCT_TERMS_OMNIVERSE"><code>PRODUCT_TERMS_OMNIVERSE</code></a> files in the root of this repository.</p>
<hr>
&lt;p align="center"&gt;
  Built with NVIDIA Omniverse Kit SDK &amp;nbsp;·&amp;nbsp; Smart Factory Lab &amp;nbsp;·&amp;nbsp; 2026
&lt;/p&gt;</body></html><!--EndFragment-->
</body>
</html># 🏭 Smart Factory Lab — USD Explorer (VR Edition)

> A **read-only, VR-enabled** digital twin viewer for Smart Factory environments, built on NVIDIA Omniverse Kit SDK. Designed for safe, immersive presentations where collaborators can explore 3D factory scenes in VR without accidentally modifying anything.

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-blue?logo=windows)
![Kit SDK](https://img.shields.io/badge/Omniverse%20Kit%20SDK-110%20(Feature%20Branch)-green?logo=nvidia)
![VR](https://img.shields.io/badge/VR-OpenXR%20%7C%20SteamVR-purple?logo=steam)
![License](https://img.shields.io/badge/License-NVIDIA%20Omniverse-lightgrey)

---

## 📋 Table of Contents

- [[Overview](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-overview)](#-overview)
- [[Why Explorer Instead of Composer?](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-why-explorer-instead-of-composer)](#-why-explorer-instead-of-composer)
- [[System Requirements](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-system-requirements)](#-system-requirements)
- [[Prerequisites](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-prerequisites)](#-prerequisites)
- [[Installation](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-installation)](#-installation)
- [[Building the App](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-building-the-app)](#-building-the-app)
- [[Launching the App](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-launching-the-app)](#-launching-the-app)
- [[Connecting a VR Headset (Pico via SteamVR)](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-connecting-a-vr-headset-pico-via-steamvr)](#-connecting-a-vr-headset-pico-via-steamvr)
- [[Connecting to Nucleus Server](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-connecting-to-nucleus-server)](#-connecting-to-nucleus-server)
- [[Project Structure](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-project-structure)](#-project-structure)
- [[Configuration Reference](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-configuration-reference)](#-configuration-reference)
- [[Troubleshooting](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-troubleshooting)](#-troubleshooting)
- [[Known Limitations](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-known-limitations)](#-known-limitations)
- [[Additional Resources](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#-additional-resources)](#-additional-resources)

---

## 🔍 Overview

**Smart Factory Lab USD Explorer** is a customised NVIDIA Omniverse application built on the [[Kit App Template](https://github.com/NVIDIA-Omniverse/kit-app-template)](https://github.com/NVIDIA-Omniverse/kit-app-template). It provides a **protected, immersive viewing environment** for OpenUSD-based factory digital twin scenes.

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

1. **[[Git](https://git-scm.com/downloads)](https://git-scm.com/downloads)** — version control
2. **[[Git LFS](https://git-lfs.com/)](https://git-lfs.com/)** — for large file support (required by Kit SDK)

   ```powershell
   git lfs install
   ```

3. **NVIDIA GPU Driver 581.42+** — [[Download here](https://www.nvidia.com/Download/index.aspx)](https://www.nvidia.com/Download/index.aspx)  
   Choose **Game Ready** or **Studio** driver. Perform a **Clean Install**.

### For VR (Pico headset)

4. **[[SteamVR](https://store.steampowered.com/app/250820/SteamVR/)](https://store.steampowered.com/app/250820/SteamVR/)** — installed via Steam
5. **[[Pico Connect](https://www.picoxr.com/global/software/pico-link)](https://www.picoxr.com/global/software/pico-link)** — PC streaming client for Pico headsets
6. Set SteamVR as your system OpenXR runtime:
   - Open SteamVR → **Settings → OpenXR**
   - Click **"Set SteamVR as OpenXR Runtime"**

### Optional

- **[[VS Code](https://code.visualstudio.com/)](https://code.visualstudio.com/)** — recommended IDE for `.kit` file editing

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

> **Note:** On first run you will be asked to accept the [[NVIDIA Software License Agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/)](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/) and [[Product-Specific Terms for NVIDIA Omniverse](https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/)](https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/).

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
- **Feature Branch SDK** — this build is based on Kit 110 Feature Branch, which is regularly updated and best suited for testing and prototyping. For stable production deployments, use the [[Production Branch on NGC](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/omniverse/collections/omniverse_enterprise_25h1)](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/omniverse/collections/omniverse_enterprise_25h1).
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

- [[NVIDIA Software License Agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/)](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/)
- [[Product-Specific Terms for NVIDIA Omniverse](https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/)](https://www.nvidia.com/en-us/agreements/enterprise-software/product-specific-terms-for-omniverse/)

See the [`[LICENSE](https://claude.ai/chat/LICENSE)`](./LICENSE) and [`[PRODUCT_TERMS_OMNIVERSE](https://claude.ai/chat/PRODUCT_TERMS_OMNIVERSE)`](./PRODUCT_TERMS_OMNIVERSE) files in the root of this repository.

---

<p align="center">
  Built with NVIDIA Omniverse Kit SDK &nbsp;·&nbsp; Smart Factory Lab &nbsp;·&nbsp; 2026
</p>