## Folder structure

- `game-populator.ps1`: main project script, config checks, and top level runtime flow.
- `libraries/helpers.ps1`: shared utility layer. Logic for:
	- logging
	- detailed help
	- system population analysis
	- SMB/session helpers
	- 7-Zip wrappers
	- copy/cleanup logic
	- region organization.
- `libraries/game-populator-functions.ps1`: shared higher level app logic. Logic for:
	- config/source merging
	- interactive menus
	- validation reports
	- guided/custom run workflows
	- checkpoint/cache operations
- `libraries/*.template.*`: default templates used to regenerate missing or invalid config files.
- `libraries/*.psd1` / `libraries/*.json`: active sources and system metadata used at runtime.


_**Note:**_ Outside of `settings.json`, by design, only the template files are packaged with the releases. This is because they will auto generate whenever you run the application for the first time (or if the file is missing).


## Configuration Files (`libraries\`)

`settings.json` fields
Defaults come from `libraries/settings.template.json`:


| Parameter | Description | Default Value
| -- | -- | -- |
| DestinationRoot | target root for copied/extracted content | (none) |
| TempRoot | working temp directory used during processing | (none) |
| SevenZipExe | full path to `7z.exe` | `C:\Program Files\7-Zip\7z.exe` |
| ArchiveExtensions | which archive types to process | `.zip`, `.7z`, `.rar` |
| MaxFilesPerFolder | folder chunking threshold (e.g., EverDrive-style splitting) | 256 |
| MaxConcurrentFileCopies | copy concurrency cap | 4 |
| StructuredRunLog | enable NDJSON run logs | true |
| UseRunCheckpoint | enable resumable checkpoints | true |
| ShareUser / SharePassword | SMB credentials | mister / dontplay


## Source and Name Mapping Model

The script merges multiple source lists and name-definition lists:

- Sources (`*.psd1`) define `Name` + `SourcePath` and optional enable state by comment/uncomment blocks.
- Names (`*.json`) define system metadata by `Name` (matching source entries), including `ShortName`, optional `SubDir`, extensions, and flags such as optical/music behavior.
- The `Name` field uses the default directory the appropriate console core references when loading a file.
- Because the app merges by name, source entries should always match a valid name entry in the corresponding names JSON files.


## Script Responsibilities (PS1 Files)

### `game-populator.ps1`
- Enforces PowerShell 7 requirement
- Moves legacy config into `libraries\` when needed
- Dot (.) sources helper/function libraries
- Bootstraps missing config from templates
- Loads settings and launches interactive runtime/menu paths

### `libraries/helpers.ps1`
- Console output and user prompt helpers
- Help screen
- 7-Zip discovery and execution wrappers
- Copy, extract, merge, cleanup utilities
- Region detection & organization helpers
- SMB credential & session tracking and mapping helpers
- File size and file count measurement and structured logging utilities

### `libraries/game-populator-functions.ps1`
- Imports and merges source & name config arrays
- Manages source block enabling/disabling in .PSD1 files
- Produces config and active source validation reports
- Handles guided single-system and custom run interaction
- Maintains run checkpoint and source verification cache logic
- Prints the main menu and action routing support functions