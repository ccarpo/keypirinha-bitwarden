# Keypirinha Plugin: bitwarden

This is bitwarden, a plugin for the
[Keypirinha](http://keypirinha.com) launcher.

When the Bitwarden CLI is set up and serves a local API you can use Keypirinha to find your credentials and copy username, password, one-time token (TOTP) to your clipboard, or open the URL belonging to a record.


## Prerequisites

* Bitwarden CLI installed — choose one:
  * Download: https://bitwarden.com/de-de/download/#downloads-command-line-interface
  * winget: `winget install Bitwarden.CLI`
  * chocolatey: `choco install bitwarden-cli`
* Log in once with `bw login` before using the plugin
* The plugin manages starting `bw serve` and unlocking the vault for you


## Download

The latest `.keypirinha-package` file can be downloaded at https://github.com/ccarpo/keypirinha-bitwarden/releases or be installed via ueffels PackageControl plugin (https://ue.spdns.de/packagecontrol/)


## Install manually

Once the `bitwarden.keypirinha-package` file is downloaded,
move it to the `InstalledPackage` folder located at:

* `Keypirinha\portable\Profile\InstalledPackages` in **Portable mode**
* **Or** `%APPDATA%\Keypirinha\InstalledPackages` in **Installed mode** (the
  final path would look like
  `C:\Users\%USERNAME%\AppData\Roaming\Keypirinha\InstalledPackages`)


## Usage

### Default Workflow

By default the plugin automatically starts the `bw serve` API server when Keypirinha loads and prompts you for your master password to unlock the vault. After that, just type in Keypirinha to search your credentials.

1. Keypirinha starts → `bw serve` launches automatically
2. The **"Unlock Bitwarden"** command appears in the catalog → search for it, select it (press Tab by default), type your master password, press Enter
3. Search in your bitwarden vault by typing at least 3 characters
4. Select a result and press Enter to copy the password, or use the actions menu (Tab) for username, TOTP, or URL


### Available Commands

| Command | Description |
|---------|-------------|
| **Bitwarden Status** | Shows current server and vault state in the description. Press Tab for a live refresh. |
| **Start Bitwarden Server** | Starts the `bw serve` API server (shown only when server is stopped) |
| **Stop Bitwarden Server** | Stops the `bw serve` API server (shown only when server is running) |
| **Unlock Bitwarden** | Tab into this item, type your master password and press Enter (shown only when vault is locked) |
| **Lock Bitwarden** | Locks the vault immediately |
| **Generate Password** | Press Tab to choose a preset, press Enter to generate and copy to clipboard |

### Search Results Actions

When a credential result is selected, press **Ctrl+Enter** to access additional actions:

| Action | Description |
|--------|-------------|
| Copy Password *(default)* | Copies the password to the clipboard |
| Copy Username | Copies the username to the clipboard |
| Copy TOTP | Copies the current one-time password to the clipboard |
| Open URL | Opens the first URL of the entry in the browser |


## Configuration

Open `bitwarden.ini` via **Keypirinha → Configure Package → bitwarden**.

### All Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `credential_retrival` | `dynamic` | `dynamic`: query API as you type (secure, recommended). `static`: load all items into catalog at start (fast but stores secrets in catalog). |
| `bitwarden_api` | `http://localhost:8087` | URL of the `bw serve` API. Change only if you use a custom port. |
| `bw_executable_path` | *(empty)* | Full path to `bw.exe`. Leave empty to use `bw` from PATH. |
| `auto_start_server` | `true` | Automatically start `bw serve` when Keypirinha loads. |
| `unlock_method` | `prompt` | How to unlock the vault after the server starts. See below. |
| `unlock_password_file` | *(empty)* | Path to a file containing the master password (only for `password_file` method). |
| `unlock_password_env` | `BW_MASTER_PASS` | Name of the environment variable containing the master password (only for `password_env` method). |

### Unlock Methods

- **`prompt`** *(default)*: No auto-unlock. The **"Unlock Bitwarden"** command appears in the catalog — select it, type your password, and press Enter. Most secure option.
- **`none`**: No auto-unlock and no prompt. Use the catalog command manually at any time.
- **`password_file`**: Read the master password from a file on disk at startup.
- **`password_env`**: Read the master password from an environment variable at startup.

### Generator Presets

Each `[generator.<name>]` section in `bitwarden.ini` defines one preset visible when you Tab into the **Generate Password** command. The suffix after the dot is the display label.

**Password preset:**
```ini
[generator.default]
type = password
length = 16
uppercase = true
lowercase = true
numbers = true
special = false
```

**Passphrase preset:**
```ini
[generator.passphrase]
type = passphrase
words = 3
separator = -
capitalize = false
include_number = false
```

Add as many `[generator.*]` sections as you like. Remove any you don't need.

### Alternative: Manual Server Start

If you prefer not to auto-start the server, set `auto_start_server=false`. The **"Start Bitwarden Server"** command will appear in the catalog whenever the server is not running.

### Security Note for `password_file`

Ensure the password file is readable only by your own user account:

```powershell
$password = "your-master-password"
$password | Out-File -FilePath "$env:USERPROFILE\.config\bitwarden\password.txt" -Encoding UTF8
icacls "$env:USERPROFILE\.config\bitwarden\password.txt" /inheritance:r /grant:r "%username%:R"
```


## Known Problems

### Bitwarden CLI `/generate` API — numbers always included

The `bw serve` `/generate` endpoint has a bug where `numbers=false` (or omitting `number`) is ignored, so **all generated passwords always include numbers**. This affects presets like `PIN` that are intended to be numbers-only. The Bitwarden CLI `bw generate` command works correctly; only the REST API is affected.

See: [bitwarden/clients#4387](https://github.com/bitwarden/clients/issues/4387)

## Change Log

### v2.0.0

* Automatic `bw serve` startup on plugin load (`auto_start_server`)
* Vault unlock via catalog command (type password directly in Keypirinha)
* Alternative unlock methods: password file and environment variable
* **Start / Stop Bitwarden Server** catalog commands
* **Lock Bitwarden** catalog command
* **Bitwarden Status** catalog item with live server and vault state
* Correct vault lock detection via `/status` API endpoint
* Catalog auto-refresh after lock, unlock, start, and stop actions
* **Generate Password** command with configurable named presets (`[generator.*]` INI sections)
* Support for password and passphrase generation via `/generate` API

### v0.5

* Initial release with `dynamic` and `static` credential retrieval options


## License

This package is distributed under the terms of the MIT license.


## Credits

Thanks to Bitwarden for this great password manager and to Keypirinha for that magnificent launcher.


## Contribute

1. Check for open issues or open a fresh issue to start a discussion around a
   feature idea or a bug.
2. Fork this repository on GitHub to start making your changes to the **dev**
   branch.
3. Send a pull request.
4. Add yourself to the *Contributors* section below (or create it if needed)!


