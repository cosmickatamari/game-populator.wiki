## Project Layout (folder structure)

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


Outside of `settings.json`, by design, only the template files are packaged with the releases. This is because they will auto generate whenever you run the application for the first time (or if the file is missing).