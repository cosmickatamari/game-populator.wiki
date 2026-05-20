## Quick Start
1. Open PowerShell 7 and navigate to the extracted folder.
2. Run: `.\game-populator.ps1`
3. On first run: 
   - The script checks and bootstraps required config under `libraries\`.
   - The width of the Powershell window will expand to allow the end summary chart to appear correctly.
4. Additionally, the destination location will be checked for `games\` folder which will be created if not found.
5. Use the interactive menu to configure sources/settings, validate connectivity, and run copy workflows.


### Optional startup flags
- `-Help`: show built-in help and menu usage
- `-Diag`: print startup diagnostics (useful when troubleshooting hangs or slow startup), only useful if creating a GitHub issue.