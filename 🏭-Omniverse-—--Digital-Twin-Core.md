This repository contains the application definitions and specialized configurations for the Smart Factory Lab Digital Twin pipeline. Built on the modern **NVIDIA Omniverse Kit 110 SDK**, this workspace hosts a dual-application pipeline optimized for next-generation rendering hardware (such as the NVIDIA RTX 50-Series).

```
                            ┌───────────────────────────────────┐
                            │    Remote Nucleus Server Hub      │
                            │  (Shared Asset Database Storage)  │
                            └─────────────────┬─────────────────┘
                                              ▲
                       (Saves Live Data)      │      (Streams Live Visuals)
                                              ▼
                    ┌─────────────────────────┴─────────────────────────┐
                    │            Smart Factory Workspace                │
                    └───────────────┬───────────────────┬───────────────┘
                                    │                   │
                                    ▼                   ▼
    ┌───────────────────────────────────┐   ┌───────────────────────────────────┐
    │       USD Composer App            │   │        USD Explorer App           │
    │  • Full Authoring & CAD Editing   │   │  • Safe, Read-Only Reviewing     │
    │  • Layout Manipulation Enabled    │   │  • Immersive VR/OpenXR Walkthrough│
    └───────────────────────────────────┘   └───────────────────────────────────┘
```

---

## 📦 Component Matrix

| Application | Configuration Target | Access Layer | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Smart Factory Lab USD Composer** | `smartfactorylab._usd_composer` | **Read/Write** | Import CAD assets, modify factory layouts, configure physical traits, and build the environment. |
| **Smart Factory Lab USD Explorer** | `smartfactorylab.usd_exp` | **Read-Only** | Safe stakeholder design reviews, guided factory walkthroughs, and live immersive VR tracking via OpenXR. |

---

## 💻 System Configuration

* **Operating System:** Windows 10/11 (64-bit)
* **Hardware Architecture:** Optimized for NVIDIA RTX Ada Lovelace / Blackwell (RTX 5080 Laptop GPU or higher)
* **NVIDIA Graphics Driver Requirement:** Version `581.42` or newer (Studio Driver highly recommended)
* **XR Runtime Setup:** SteamVR configured as the active system OpenXR Runtime *(for Explorer VR usage)*

---

## 🚀 Installation & Build Pipelines

Ensure that you have [Git LFS](https://git-lfs.github.com/) active on your computer environment before processing builds.

### 1. Build the Applications
Run the automation environment engine script to download internal developer extensions and map localized asset registries:
```powershell
.\repo.bat build
```

### 2. Launching USD Composer (Authoring Interface)
To open the environment layout creator application suite:
```powershell
.\repo.bat launch
```
*When prompted, select `smartfactorylab._usd_composer` from the application runtime list.*

### 3. Launching USD Explorer (Safe VR Interface)
To run the protected structural viewing tool:
```powershell
.\repo.bat launch
```
*When prompted, select `smartfactorylab.usd_exp` from the application runtime list.*

> ⚠️ **Note on Performance:** The initial execution sequence handles driver-level shader compilation for your local GPU. Expect an initialization delay of up to 3 minutes on the first boot. Subsequent execution procedures will skip this step and start instantly.

---

## 🌐 Enterprise Data Routing (Nucleus Setup)

Both applications run asynchronously using data hosted on your external collaborative server network.

1. Launch your application workspace (`Composer` or `Explorer`).
2. Go to the lower panel assembly and navigate to the **Content Browser**.
3. Right-click the server connection context menu column and click **Add New Connection**.
4. Enter your localized domain or IP layout path:
   ```text
   omniverse://<YOUR-REMOTE-SERVER-IP-OR-NAME>
   ```
5. Authenticate using your structural developer profiles. A **green connection node** will verify the data stream status.

---

## ⚙️ Performance Optimization & Tweaks

If you deal with heavy enterprise-grade manufacturing models exceeding 1GB in size, adjust the following settings inside your application `.kit` text files located under `source/apps/` to scale graphics execution:

```toml
[settings]
# Enhance allocation space for heavy graphics data streams
rtx.texturestreaming.streamingBudgetMB = 8192

# Suppress geometry transform translation overhead during simulation loops
rtx.hydra.readTransformsFromFabricInRenderDelegate = false

# Ensure temporary localized memory stores stay clean between sessions
app.settings.persistent = false
```

---

## 🔧 Troubleshooting Diagnostics

### Viewport is frozen or stuck at 0.00%
* **Cause:** Your local system graphics driver falls into the historical compatibility alert window range (`570.00` to `573.39`).
* **Solution:** Clean install the latest enterprise-stable NVIDIA Studio Driver version `581.42` or later.

### "Skipping unsupported non-NVIDIA GPU" Warning
* **Status:** Informational. The Kit SDK intentionally bypasses processing routines on the structural internal Intel graphic processors to force graphics execution exclusively on the dedicated high-performance RTX card.