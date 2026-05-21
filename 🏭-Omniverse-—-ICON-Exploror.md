## 📂 File Directory Structure

Ensure all implementation launcher files are placed directly in the main applications folder:
`D:\kit-app-template\source\apps\`

Your directory should look like this:
```text
D:\kit-app-template\source\apps\
├── icons/
│   └── factory_logo.ico                <-- Your custom logo file
├── Nvidia-SFL_Launch_Composer.bat     <-- Raw execution script (Composer)
├── Smart_Launch_Explorer.bat          <-- Raw execution script (Explorer)
├── Smart_Factory_Composer.vbs          <-- Stealth initialization script (Composer)
└── Smart-Factory LAB_Explorer.vbs     <-- Stealth initialization script (Explorer)

```

---

## 📝 Configuration & Code

### Step 1: The Core Execution Scripts (`.bat`)

These files bypass the repository wrapper to communicate directly with the core Omniverse engine (`kit.exe`), explicitly pointing to the application components and local workspace extension folders.

* **File 1:** `D:\kit-app-template\source\apps\Nvidia-SFL_Launch_Composer.bat`
```batch
@echo off
cd /d "D:\kit-app-template"
".\_build\windows-x86_64\release\kit\kit.exe" ".\source\apps\smartfactorylab._usd_composer.kit" --ext-folder ".\source\extensions" --ext-folder ".\source\apps"

```


* **File 2:** `D:\kit-app-template\source\apps\Smart_Launch_Explorer.bat`
```batch
@echo off
cd /d "D:\kit-app-template"
".\_build\windows-x86_64\release\kit\kit.exe" ".\source\apps\smartfactorylab.usd_exp.kit" --ext-folder ".\source\extensions" --ext-folder ".\source\apps"

```



### Step 2: The Stealth Handlers (`.vbs`)

Windows Script Host files run silently. By passing the `, 0` parameter at the end of the runtime command line string, the black CMD window is forced to run completely invisible in the background.

* **File 1:** `D:\kit-app-template\source\apps\Smart_Factory_Composer.vbs`
```vbs
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run chr(34) & "D:\kit-app-template\source\apps\Nvidia-SFL_Launch_Composer.bat" & Chr(34), 0
Set WshShell = Nothing

```


* **File 2:** `D:\kit-app-template\source\apps\Smart-Factory LAB_Explorer.vbs`
```vbs
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run chr(34) & "D:\kit-app-template\source\apps\Smart_Launch_Explorer.bat" & Chr(34), 0
Set WshShell = Nothing

```



---

## 🎨 Professional Desktop Branding

Because Windows doesn't natively allow custom icons on system script files, we generate standard application shortcuts over the `.vbs` handlers.

### Deployment Process:

1. Navigate to `D:\kit-app-template\source\apps\`.
2. Right-click on **`Smart_Factory_Composer.vbs`** -> **Show more options** -> **Create shortcut**.
3. Drag the new shortcut file onto your Windows **Desktop** and rename it to `Smart Factory Lab Composer`.
4. Right-click the desktop shortcut and open its **Properties**.
5. Under the **Shortcut** tab, click **Change Icon...** -> **Browse** and select your custom image file: `D:\kit-app-template\source\apps\icons\factory_logo.ico`.
6. Hit **Apply** and **OK**.

*Repeat this process for **`Smart-Factory LAB_Explorer.vbs`** to generate the VR viewing desktop icon.*

---

## 📋 Internal Application Logo Modification

To ensure the custom corporate logo carries through into the engine itself (showing in the top-left corner of the workspace screen and pinning cleanly down onto the active Windows taskbar array), verify that the `.kit` configuration settings reflect the local app location.

Open your `.kit` application manifests and confirm the settings block:

```toml
[settings.app.window]
iconPath = "${app}/icons/factory_logo.ico"
title = "Smart Factory Lab USD Suite"
```