# LauncherImportKit

A SwiftUI Swift Package for importing Minecraft instances from third-party launchers. This package is used by [Swift Craft Launcher](https://github.com/suhang12332/Swift-Craft-Launcher).

## Features

- Parse instance metadata (game name, game version, mod loader) for a specified launcher type
- Validate instance folders before import
- Copy instance files with launcher-specific filtering
- SwiftUI import form with progress reporting
- Localized UI strings for 22 languages

## Supported Launchers

- MultiMC / Prism Launcher
- GDLauncher
- SJMCLauncher
- XMCL

## Entry Points

- `LauncherImport`: instance validation and mod loader helpers
- `LauncherImportService`: instance parsing and file copying
- `LauncherImportView`: SwiftUI import form
- `LauncherImportConfiguration`: host-app callbacks and bindings
- `ImportLauncherType`, `ImportModLoader`, `ImportInstanceInfo`: shared models

