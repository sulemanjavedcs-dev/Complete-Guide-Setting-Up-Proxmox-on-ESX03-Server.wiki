<html>
<body>
<blockquote>
<p>A step-by-step guide to deploying a <strong>read-only</strong> USD Explorer instance with Pico VR support via SteamVR + OpenXR. Ideal for presenting factory/scene walkthroughs in VR without allowing collaborators to accidentally edit anything.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#why-usd-explorer-instead-of-usd-composer">Why USD Explorer Instead of USD Composer</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#system-requirements">System Requirements</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#prerequisites">Prerequisites</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-1--clone-the-kit-app-template">Step 1 — Clone the Kit App Template</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-2--create-the-usd-explorer-app">Step 2 — Create the USD Explorer App</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-3--add-xr-support">Step 3 — Add XR Support</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-4--build">Step 4 — Build</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-5--connect-pico-vr-via-steamvr">Step 5 — Connect Pico VR via SteamVR</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-6--launch-and-start-xr">Step 6 — Launch and Start XR</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#known-limitations">Known Limitations</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p>This guide documents deploying <strong>NVIDIA Omniverse USD Explorer</strong> built from the <a href="https://github.com/NVIDIA-Omniverse/kit-app-template">kit-app-template</a> on Windows 11, with Pico VR headset support through SteamVR and OpenXR.</p>
<blockquote>
<p>⚠️ <strong>Note:</strong> The Omniverse Launcher was deprecated on <strong>October 1, 2025</strong>. USD Explorer must now be built from source using the Kit App Template.</p>
</blockquote>
<hr>
<h2>Why USD Explorer Instead of USD Composer</h2>

Feature | USD Explorer | USD Composer
-- | -- | --
Navigate scene in VR | ✅ | ✅
Edit / move objects | ❌ (read-only) | ✅
Measure, markup, waypoints | ✅ | Limited
Safe for VR presentations | ✅ Ideal | ⚠️ Risky
Multi-user collaboration | ✅ | Limited


<p>Click <strong>"Start XR"</strong> — put on your Pico headset and you're in.</p>
<hr>
<h2>Troubleshooting</h2>
<h3>RTX viewport stuck at 0.00%</h3>
<p><strong>Cause:</strong> GPU driver in the unsupported range (570.00–573.39).
<strong>Fix:</strong> Update to driver <strong>581.42</strong> using Clean Install.</p>
<h3><code>XR_ERROR_API_VERSION_UNSUPPORTED</code></h3>
<p><strong>Cause:</strong> SteamVR is outdated and doesn't support OpenXR 1.1.53.
<strong>Fix:</strong> Update SteamVR via Steam.</p>
<h3>SteamVR not showing in Explorer XR dropdown</h3>
<p><strong>Cause:</strong> SteamVR is not set as the system OpenXR runtime, or SteamVR is not running.
<strong>Fix:</strong> Set SteamVR as OpenXR runtime (Step 5a), then start SteamVR before launching Explorer.</p>
<h3>Build fails: <code>No versions of omni.kit.xr.profile.vr</code></h3>
<p><strong>Cause:</strong> Wrong extension name added to <code>.kit</code> file.
<strong>Fix:</strong> Remove <code>omni.kit.xr.profile.vr</code> — use only <code>omni.kit.xr.bundle.generic</code>.</p>
<h3>Build fails: <code>No versions of omni.kit.xr.plugin.steamvr</code></h3>
<p><strong>Cause:</strong> This extension does not exist in the Kit 110 registry.
<strong>Fix:</strong> Remove it. Use OpenXR via <code>omni.kit.xr.bundle.generic</code> instead.</p>
<h3>App slow on first few launches</h3>
<p><strong>Cause:</strong> Extensions are still being downloaded and cached; shaders are compiling.
<strong>Fix:</strong> Normal behavior — wait for 2–3 full launch cycles. Performance improves significantly after the cache is warm.</p>
<h3>Community registry unreachable during build</h3>
<p><strong>Cause:</strong> <code>dw290v42wisod.cloudfront.net</code> occasionally times out.
<strong>Fix:</strong> Re-run <code>.\repo.bat build</code> — the build retries automatically. Internet connection required.</p>
<hr>
<h2>Known Limitations</h2>
<ul>
<li><strong>USD Explorer is read-only.</strong> Users in VR cannot move, edit, or delete objects. This is intentional and the main reason to use Explorer over Composer for presentations.</li>
<li><strong>No SteamVR native plugin</strong> is available for Kit SDK 110 (Feature Branch). OpenXR via SteamVR runtime is the supported path.</li>
<li><strong>First launch is slow</strong> (~5–8 min) due to shader compilation. This is a one-time cost per machine.</li>
<li><strong>Nucleus connection</strong> (<code>omniverse://</code>) will show <code>INVALID_HOST</code> unless you have an Enterprise Nucleus Server. This does not affect local file loading.</li>
</ul>
<hr>
<h2>Additional Resources</h2>
<ul>
<li><a href="https://github.com/NVIDIA-Omniverse/kit-app-template">Kit App Template GitHub</a></li>
<li><a href="https://docs.omniverse.nvidia.com/kit/docs/kit-app-template/latest/docs/intro.html">Kit SDK Companion Tutorial</a></li>
<li><a href="https://docs.omniverse.nvidia.com/dev-overview/latest/omniverse-releases.html">Omniverse Release Notes</a></li>
<li><a href="https://www.nvidia.com/Download/index.aspx">NVIDIA Driver Downloads</a></li>
<li><a href="https://store.steampowered.com/app/250820/SteamVR/">SteamVR on Steam</a></li>
<li><a href="https://www.picoxr.com/global/software/pico-link">Pico Connect Download</a></li>
</ul>
<hr>
<p><em>Documented based on deployment experience on Windows 11, Kit SDK 110 (Feature Branch), Pico VR + SteamVR + OpenXR.</em></p></body></html><!--EndFragment-->
</body>
</html># NVIDIA Omniverse USD Explorer — Windows 11 + Pico VR Setup Guide

> A step-by-step guide to deploying a **read-only** USD Explorer instance with Pico VR support via SteamVR + OpenXR. Ideal for presenting factory/scene walkthroughs in VR without allowing collaborators to accidentally edit anything.

---

## Table of Contents

- [[Overview](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#overview)](#overview)
- [[Why USD Explorer Instead of USD Composer](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#why-usd-explorer-instead-of-usd-composer)](#why-usd-explorer-instead-of-usd-composer)
- [[System Requirements](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#system-requirements)](#system-requirements)
- [[Prerequisites](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#prerequisites)](#prerequisites)
- [[Step 1 — Clone the Kit App Template](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-1--clone-the-kit-app-template)](#step-1--clone-the-kit-app-template)
- [[Step 2 — Create the USD Explorer App](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-2--create-the-usd-explorer-app)](#step-2--create-the-usd-explorer-app)
- [[Step 3 — Add XR Support](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-3--add-xr-support)](#step-3--add-xr-support)
- [[Step 4 — Build](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-4--build)](#step-4--build)
- [[Step 5 — Connect Pico VR via SteamVR](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-5--connect-pico-vr-via-steamvr)](#step-5--connect-pico-vr-via-steamvr)
- [[Step 6 — Launch and Start XR](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#step-6--launch-and-start-xr)](#step-6--launch-and-start-xr)
- [[Troubleshooting](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#troubleshooting)](#troubleshooting)
- [[Known Limitations](https://claude.ai/chat/ccafc27f-f4df-40fa-91d5-1fd12140f2a2#known-limitations)](#known-limitations)

---

## Overview

This guide documents deploying **NVIDIA Omniverse USD Explorer** built from the [[kit-app-template](https://github.com/NVIDIA-Omniverse/kit-app-template)](https://github.com/NVIDIA-Omniverse/kit-app-template) on Windows 11, with Pico VR headset support through SteamVR and OpenXR.

> ⚠️ **Note:** The Omniverse Launcher was deprecated on **October 1, 2025**. USD Explorer must now be built from source using the Kit App Template.

---

## Why USD Explorer Instead of USD Composer

| Feature | USD Explorer | USD Composer |
|---|---|---|
| Navigate scene in VR | ✅ | ✅ |
| Edit / move objects | ❌ (read-only) | ✅ |
| Measure, markup, waypoints | ✅ | Limited |
| Safe for VR presentations | ✅ **Ideal** | ⚠️ Risky |
| Multi-user collaboration | ✅ | Limited |

**Use Explorer when showing scenes to others in VR meetings** — nobody can accidentally move or delete anything.

---

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10/11 64-bit | Windows 11 |
| GPU | NVIDIA RTX (8GB VRAM) | RTX 3070 or better, 12GB+ VRAM |
| GPU Driver | ≥ 551.78 | **581.42** (avoid range 570.00–573.39) |
| RAM | 16 GB | 32 GB |
| Storage | 20 GB free | 50 GB free (for SDK + extensions cache) |
| VR Headset | Pico (any) | Pico 4 / Pico 4 Ultra |

> ⚠️ **Driver Warning:** Driver versions **570.00–573.39** are known-broken for Omniverse RTX rendering. The RTX viewport will be stuck at `0.00%` loading. Install driver **581.42** or newer.

---

## Prerequisites

Install the following before starting:

1. **[[Git for Windows](https://git-scm.com/downloads)](https://git-scm.com/downloads)**
2. **[[Git LFS](https://git-lfs.com/)](https://git-lfs.com/)** — required for large file handling
   ```powershell
   git lfs install
   ```
3. **[[NVIDIA GPU Driver 581.42+](https://www.nvidia.com/Download/index.aspx)](https://www.nvidia.com/Download/index.aspx)** — use Clean Install option
4. **[[SteamVR](https://store.steampowered.com/app/250820/SteamVR/)](https://store.steampowered.com/app/250820/SteamVR/)** — via Steam
5. **[[Pico Connect](https://www.picoxr.com/global/software/pico-link)](https://www.picoxr.com/global/software/pico-link)** — for PC streaming to Pico headset

> **PowerShell Execution Policy** — if you get script errors, run this once:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

---

## Step 1 — Clone the Kit App Template

```powershell
git clone https://github.com/NVIDIA-Omniverse/kit-app-template.git
cd kit-app-template
```

---

## Step 2 — Create the USD Explorer App

Run the interactive wizard:

```powershell
.\repo.bat template new
```

Follow the prompts:

| Prompt | Value |
|---|---|
| Select what you want to create | `Application` |
| Select desired template | `USD Explorer` |
| Enter name of .kit file | e.g. `myorg.usd_explorer` |
| Enter application_display_name | e.g. `My USD Explorer` |
| Enter version | `0.1.0` |
| Do you want to add application layers? | `No` |

> On first run you will be asked to accept NVIDIA's Omniverse licensing terms.

A successful run creates:
```
source/apps/myorg.usd_explorer.kit
source/extensions/myorg.usd_explorer_setup_extension/
```

---

## Step 3 — Add XR Support

Open `source/apps/myorg.usd_explorer.kit` in any text editor and add the following under `[dependencies]`:

```toml
[dependencies]
"omni.kit.xr.bundle.generic" = {}
```

> ⚠️ **Do NOT add** `omni.kit.xr.plugin.steamvr` or `omni.kit.xr.profile.vr` — these packages do not exist in the Kit 110 registry and will break the build.

**Why OpenXR instead of SteamVR plugin?**
SteamVR supports OpenXR natively. By setting SteamVR as the system OpenXR runtime (see Step 5), Explorer connects to your Pico headset through the standard `omni.kit.xr.bundle.generic` extension — no proprietary SteamVR plugin needed.

---

## Step 4 — Build

```powershell
.\repo.bat build
```

**What to expect:**
- First run downloads the Omniverse Kit SDK (~several GB) — allow 10–30 minutes
- Subsequent builds are much faster
- Success message: `BUILD (RELEASE) SUCCEEDED`

---

## Step 5 — Connect Pico VR via SteamVR

Before launching Explorer, set up VR in this order:

**5a. Set SteamVR as the OpenXR Runtime**

Open SteamVR → **Settings** → **OpenXR** → click **"Set SteamVR as OpenXR Runtime"**

> This is required so Explorer's "System OpenXR" option routes to SteamVR.

**5b. Update SteamVR**

Make sure SteamVR is up to date. The Kit SDK requests OpenXR API version **1.1.53** — older SteamVR versions return `XR_ERROR_API_VERSION_UNSUPPORTED` and XR will fail to start.

In Steam: right-click **SteamVR** → **Properties** → **Updates** → ensure auto-update is on, or manually check for updates.

**5c. Connect Your Pico Headset**

1. Open **Pico Connect** on your PC
2. Connect Pico via USB cable or Wi-Fi streaming
3. Open **SteamVR** — confirm the Pico headset appears as connected (green icon)

---

## Step 6 — Launch and Start XR

**Launch Explorer:**
```powershell
.\repo.bat launch
```

Select your app from the list (e.g. `myorg.usd_explorer`).

> **First launch note:** Initial startup takes 5–8 minutes for shader compilation. Subsequent launches are much faster.

**Start VR from the XR Panel:**

Once the scene loads, find the **XR** tab in the Properties panel (right side) and configure:

| Setting | Value |
|---|---|
| Select Experience Type | `Virtual Reality Experience` |
| Selected Output Plugin | `OpenXR` |
| OpenXR Runtime | `System OpenXR` |
| Quality Preset | `Balanced` |
| Dominant Hand | `Right` (or your preference) |

Click **"Start XR"** — put on your Pico headset and you're in.

---

## Troubleshooting

### RTX viewport stuck at 0.00%
**Cause:** GPU driver in the unsupported range (570.00–573.39).
**Fix:** Update to driver **581.42** using Clean Install.

### `XR_ERROR_API_VERSION_UNSUPPORTED`
**Cause:** SteamVR is outdated and doesn't support OpenXR 1.1.53.
**Fix:** Update SteamVR via Steam.

### SteamVR not showing in Explorer XR dropdown
**Cause:** SteamVR is not set as the system OpenXR runtime, or SteamVR is not running.
**Fix:** Set SteamVR as OpenXR runtime (Step 5a), then start SteamVR before launching Explorer.

### Build fails: `No versions of omni.kit.xr.profile.vr`
**Cause:** Wrong extension name added to `.kit` file.
**Fix:** Remove `omni.kit.xr.profile.vr` — use only `omni.kit.xr.bundle.generic`.

### Build fails: `No versions of omni.kit.xr.plugin.steamvr`
**Cause:** This extension does not exist in the Kit 110 registry.
**Fix:** Remove it. Use OpenXR via `omni.kit.xr.bundle.generic` instead.

### App slow on first few launches
**Cause:** Extensions are still being downloaded and cached; shaders are compiling.
**Fix:** Normal behavior — wait for 2–3 full launch cycles. Performance improves significantly after the cache is warm.

### Community registry unreachable during build
**Cause:** `dw290v42wisod.cloudfront.net` occasionally times out.
**Fix:** Re-run `.\repo.bat build` — the build retries automatically. Internet connection required.

---

## Known Limitations

- **USD Explorer is read-only.** Users in VR cannot move, edit, or delete objects. This is intentional and the main reason to use Explorer over Composer for presentations.
- **No SteamVR native plugin** is available for Kit SDK 110 (Feature Branch). OpenXR via SteamVR runtime is the supported path.
- **First launch is slow** (~5–8 min) due to shader compilation. This is a one-time cost per machine.
- **Nucleus connection** (`omniverse://`) will show `INVALID_HOST` unless you have an Enterprise Nucleus Server. This does not affect local file loading.

---

## Additional Resources

- [[Kit App Template GitHub](https://github.com/NVIDIA-Omniverse/kit-app-template)](https://github.com/NVIDIA-Omniverse/kit-app-template)
- [[Kit SDK Companion Tutorial](https://docs.omniverse.nvidia.com/kit/docs/kit-app-template/latest/docs/intro.html)](https://docs.omniverse.nvidia.com/kit/docs/kit-app-template/latest/docs/intro.html)
- [[Omniverse Release Notes](https://docs.omniverse.nvidia.com/dev-overview/latest/omniverse-releases.html)](https://docs.omniverse.nvidia.com/dev-overview/latest/omniverse-releases.html)
- [[NVIDIA Driver Downloads](https://www.nvidia.com/Download/index.aspx)](https://www.nvidia.com/Download/index.aspx)
- [[SteamVR on Steam](https://store.steampowered.com/app/250820/SteamVR/)](https://store.steampowered.com/app/250820/SteamVR/)
- [[Pico Connect Download](https://www.picoxr.com/global/software/pico-link)](https://www.picoxr.com/global/software/pico-link)

---

*Documented based on deployment experience on Windows 11, Kit SDK 110 (Feature Branch), Pico VR + SteamVR + OpenXR.*