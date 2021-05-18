### Download

Download the extension and place it in the `extensions` folder

### Configuration

In the `LocalSettings.php` and `LocalSettings.php.example`: 
- extensions are loaded with `wfLoadExtension( EXTENSION )`
- extensions are ordered alphabetically
- if it needs special configuration, they are put under `wfLoadExtension( EXTENSION )`

If the configuration needs special keys to work, there are to be put in `SettingsVariables.php` and `SettingsVariables.php.example`

### Acknowledgement

Since we are using extensions written by others (not native to MediaWiki), we add an acknowledgement to the creators.

In the `Acknowledgement` section of `extensions/README.md`:
- add a link to the Extension page in MediaWiki or to the GitHub Repository
- order the list alphabetically

