## Quick Start
1. Open PowerShell 7 and navigate to the extracted folder.
2. Run: `.\game-populator.ps1`
3. On first run: 
   - The script checks and bootstraps required config under `libraries\`.
   - The width of the Powershell window will expand to allow the end summary chart to appear correctly.
4. Additionally, the destination location will be checked for `games\` folder which will be created if not found.
5. Use the interactive menu to configure sources/settings, validate connectivity, and run copy workflows.


## Optional startup flags
- `-Help`: show built-in help and menu usage
- `-Diag`: print startup diagnostics (useful when troubleshooting hangs or slow startup), only useful if creating a GitHub issue.


## Interactive Menu Overview

Maintenance:
- `1` Toggle and edit source paths
- `2` Edit settings
- `3` Validate config files
- `4` Validate active source locations/connectivity
- `5` Cleanup destination files/folders
- `6` Reset SMB connections
- `7` Recreate config files from templates
- `8` Self-update from GitHub

Actions:
- `9` Extract/copy with region organization
- `10` Extract/copy without region organization
- `11` Zip on destination with region organization (non-optical cores)
- `12` Zip on destination without region organization (non-optical cores)
- `13` Guided single system copy
- `14` Custom run wizard (source/destination/temp and options)

## Runtime Notes

- The script keeps config under `libraries\` and can auto-recover missing templates from GitHub.
- The script can perform source/destination reachability checks, including SMB preflight validation.
- The script will skip repeated verification when source/settings fingerprints are unchanged (cache-based).
- Optional checkpointing supports interrupted run recovery.
- Structured logs/cache/checkpoints are written to runtime log/cache files.


## Recommended Workflow

1. Run menu `2` to confirm/change settings (ie. `DestinationRoot`, `TempRoot`).
2. Run menu `1` to enable/edit source paths and turn on/off console systems.
3. Run menu `4` to verify active source connectivity.
4. Perform game populator:
   - Run menu `9` or `10` for a full extract/copy pass.
   - Run menu `11` or `12` for a full archive copy pass (non-optical systems are only compressed).
   - Run menu `13` for a single system to be populated.


## Troubleshooting

- Verify PowerShell 7 (`pwsh`) is used.
- Use menu `5` cleanup and `6` SMB reset as needed between runs.
- Use menu `3` to verify configuration files are valid.
- Use menu `7` to rebuild missing config/template files (or restart and allow auto-recreate/download).
- Archive failures: verify `SevenZipExe` and archive extensions in `settings.json`.
- Network share issues: validate credentials (`ShareUser`/`SharePassword`) and run menu `6`.
- Slow/unclear startup: launch with `-Diag`.