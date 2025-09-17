### **Where's the Config File?**

LeagueWizard looks for a `config.toml` file in a few places, in this order:

1. `%LOCALAPPDATA%/LeagueWizard/config.toml`
(This works whether you installed from PyPI or a GitHub release)
2. In the same folder as `leaguewizard.exe` (For standalone releases)
3. `src/config/config.toml` (If you're running directly from the source code)

Need a fresh copy? You can grab the default config file from our [GitHub repo](https://github.com/amburgao/leaguewizard/blob/main/src/leaguewizard/config/config.toml).

### **Using Environment Variables**

If you prefer, you can also tweak settings with environment variables
(handy for `.env` files when running from source).

- `FLASH_POS`: Set your flash position. Options are `"on_right"` or `"on_left"`.

##

**Navigation**

- [Home](https://github.com/amburgao/leaguewizard/wiki)
- [Getting Started](<https://github.com/amburgao/leaguewizard/wiki/Getting Started>)
- [Configuration](https://github.com/amburgao/leaguewizard/wiki/Configuration)
- [Development](https://github.com/amburgao/leaguewizard/wiki/Development)
- [API Reference](<https://github.com/amburgao/leaguewizard/wiki/API Reference>)
