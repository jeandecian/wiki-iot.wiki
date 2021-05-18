## Upgrade

### Preparation

Put the wiki on read-only mode by uncommenting the following line in `LocalSettings.php`.
```php
$wgReadOnly = 'Maintenance is underway. Website is on read-only mode';
```
Comment back the line when the upgrade is finished.

### Backup

- Database
- `extensions/`
- `images/`
- `includes/skins/SkinTemplate.php`
- `resources/src/mediawiki.special.createaccount/signup.js`
- `skins/`
- `README.md`

### Download

[Download the latest release of MediaWiki](https://www.mediawiki.org/wiki/Download) as a tarball (tar.gz file).

Unpack the package and copy its content to the wiki. New files should overwrite existing files.
```bash
tar xvzf PATH_TO_TARBALL -C PATH_TO_WIKI --strip-components=1
```

### Restore

Since, some modified files has been overwritten, we need to restore them :
- `includes/skins/SkinTemplate.php`
- `resources/src/mediawiki.special.createaccount/signup.js`
- `README.md`

### Verification

- Check if the website is running fine
- Check the version in MediaWiki special page `Special:Version`