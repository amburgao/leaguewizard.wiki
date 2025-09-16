## Config file

The app can load configs from a config.toml, the directories it accepts are:

- %LOCALAPPDATA%/LeagueWizard/config.toml (for both pypi package and github release)
- placed on same dir as leaguewizard.exe (for release)
- placed on src/config/config.toml (for source)

Default config.toml can be found on [repo](https://github.com/amburgao/leaguewizard/blob/main/src/leaguewizard/config/config.toml)

## Environment variables

It can also load vars from $env and .env (source), available variables are:

- $env:FLASH_POS ["on_right"|"on_left"]
