# Prism Desk

Prism Desk adds a translucent dock, a compact menu bar and a 3D window switcher to Windows 11. It runs alongside Explorer. You can use it with your current wallpaper and quit it from Control Center.

**Try it first.** Build the app below, then run `PrismDesk.exe /preview`. You can try the dock and shortcuts without hiding the Windows taskbar or moving maximized windows.

## Everyday controls

| Action | How to use it |
| --- | --- |
| Find an app | Press **Ctrl + Alt + F**, type a name and press **Enter**. |
| Switch windows | Press **Ctrl + Alt + W**, scroll or use the arrow keys, then press **Enter**. |
| Open Control Center | Press **Ctrl + Alt + P** to adjust motion, title buttons or startup. |
| Use the dock | Hover to enlarge an icon. Click to open or focus an app. Right-click to list its windows. Shift-click to request another instance. |
| Reveal the Windows taskbar | Move the pointer to the bottom edge of the screen. |
| Show the original window buttons | Hold **Alt**. For a lasting change, choose **Use standard title buttons** in Control Center. |
| Dismiss a panel | Press **Esc**. |

A dot below a dock icon means the app has an open window. **Finder** opens Windows File Explorer.

The colored window buttons are overlays. Red closes the window, yellow minimizes it and green maximizes or restores it. Recognized ChatGPT and Discord layouts get left-side controls. In ChatGPT, the sidebar and history buttons move to the right. Other supported windows keep the controls on the right. The layout targets the primary display, and custom title bars, display scaling or app updates can affect alignment.

## Build from source

Use **64-bit Windows 11** and **PowerShell 7**. The build uses the .NET Framework C# compiler, WPF assemblies and Windows metadata on the PC. The source archive includes the app icon. The two wallpaper images are optional and supplied separately.

1. Extract the source ZIP to a writable folder. Open PowerShell 7 in the folder containing `Prism.cs`.
2. Quit any running copy of Prism Desk before rebuilding. Run this block to compile both programs and create a local app index.

```powershell
$ErrorActionPreference = 'Stop'
$fx = Join-Path $env:WINDIR 'Microsoft.NET\Framework64\v4.0.30319'
$md = Join-Path $env:WINDIR 'System32\WinMetadata'
$csc = Join-Path $fx 'csc.exe'
$out = New-Item -ItemType Directory -Path .\build -Force

$wpf = 'WindowsBase', 'PresentationCore', 'PresentationFramework',
       'UIAutomationTypes', 'UIAutomationClient'
$refs = $wpf | ForEach-Object { "/r:$fx\WPF\$_.dll" }
& $csc /nologo /target:winexe /platform:x64 /optimize+ /win32icon:Prism.ico `
    /out:build\PrismDesk.exe @refs "/r:$fx\System.Xaml.dll" `
    /r:System.Windows.Forms.dll /r:System.Drawing.dll .\Prism.cs
if ($LASTEXITCODE) { throw 'Prism Desk compilation failed' }

& $csc /nologo /out:build\Look.exe "/r:$fx\System.Runtime.WindowsRuntime.dll" `
    "/r:$fx\System.Runtime.dll" "/r:$fx\System.Runtime.InteropServices.WindowsRuntime.dll" `
    "/r:$md\Windows.Storage.winmd" "/r:$md\Windows.Foundation.winmd" `
    "/r:$md\Windows.System.winmd" .\Look.cs
if ($LASTEXITCODE) { throw 'Wallpaper helper compilation failed' }

Copy-Item .\Index.ps1, .\Prism.ico -Destination $out.FullName
& .\build\Index.ps1 | Out-Null
if (!(Test-Path .\build\apps.txt)) { throw 'Missing local app index' }

$shell = New-Object -ComObject WScript.Shell
$link = $shell.CreateShortcut((Join-Path $out.FullName 'Prism Desk.lnk'))
$link.TargetPath = Join-Path $out.FullName 'PrismDesk.exe'
$link.WorkingDirectory = $out.FullName
$link.Save()
```

3. Start a preview from the same PowerShell window.

```powershell
.\build\PrismDesk.exe /preview
```

4. To use the full layout, choose **Quit Prism Desk** in Control Center, then run `.\build\PrismDesk.exe` without arguments. Only one copy runs at a time. Normal mode reserves space for both bars and turns on Windows taskbar auto-hide. You can enable **Launch at sign-in** in Control Center.

## Optional desktop and lock screen

Put a desktop image named `Current.png` and a lock screen image named `Halo.png` in `build\`. You can use your own pictures. Run the following commands from the source folder.

```powershell
.\build\Look.exe save
if ($LASTEXITCODE -eq 0) { .\build\Look.exe apply }
```

The first save records your personalization settings and copies the current desktop image when available. It records the original lock screen file path when possible. Keep that file and the backup folder. Applying the pictures also turns off Windows Spotlight and lock screen widgets.

## Quit or restore

- **Just remove the bars** by choosing **Quit Prism Desk**. This restores the saved taskbar setting and leaves the pictures alone. Disable **Launch at sign-in** first if you want Prism Desk to stay off.
- **Undo the optional pictures** with `.\build\Look.exe restore` after a successful save. To restore the pictures, stop the app and remove its startup shortcut together, choose **Restore previous desktop** in Control Center and confirm.
- **If the taskbar stays hidden after a crash**, open Windows Settings → Personalization → Taskbar → Taskbar behaviors and adjust automatic hiding.

## Where to start in the code

| File | What it does |
| --- | --- |
| [Prism.cs](Prism.cs) | Starts the WPF app in `Main`. `MakeDock` creates the icons, `Frame` animates them, `Apps` builds the launcher, `Windows` renders the 3D switcher and `Track` positions the title controls. |
| [Index.ps1](Index.ps1) | Reads Windows apps and pinned shortcuts into `apps.txt`. Run the copy in `build\` again after changing pins, then restart Prism Desk. |
| [Look.cs](Look.cs) | Builds the separate wallpaper helper with `save`, `apply`, `status` and `restore` commands. |
| [Icon.cs](Icon.cs) and [Prism.ico](Prism.ico) | The icon generator and its finished icon. The build uses the included icon directly. |

To add a dock app, match its Windows display name to its process name in `$targets` in `Index.ps1`. Add the same process name to the `info` dictionary in `ReadApps` in `Prism.cs`, then rebuild. For example, Google Chrome uses the process name `chrome`.

**Keep the build folder private.** It can contain local application paths, shortcuts, logs, personalization settings and your previous wallpaper. Share the source files and README only.

