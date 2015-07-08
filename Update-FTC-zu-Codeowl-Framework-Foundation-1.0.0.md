# Update FTC zu Codeowl Framework Foundation 1.0.0

## Was tun bei dieser Fehlermeldung?

Wenn bei der Installation oder beim Update folgende Fehlermeldung kommt, erstelle eine Datei namens .skip und lege sie in das Verzeichnis system/modules/codeowl_fw_foundation/ ODER deaktiviere die Erweiterung codeowl_fw_foundation über die System -> Einstellungen.

> Fatal error: Uncaught exception Exception with message Query error: Table 'your_databasename.tl_co_foundation_settings' doesn't exist (SELECT * FROM tl_co_foundation_settings) thrown in system/modules/core/library/Contao/Database/Statement.php on line 293

### 1. bei eine Neuinstallation

Aktualisiere die Datenbank über das Contao Backend.

### 2. bei einem Update


Lösche den Ordner "foundation" in "files/themes", damit die SCSS-Dateien auf die Version 5.2.2 upgedated werden.
Es haben sich einige Tabellen-Namen in der MySQL-Datenbank geändert
Benne diese Tabellen um:

* "tl_ftc_presets" in "tl_co_presets"
* "tl_ftc_settings" in "tl_co_foundation_settings"

Lösche die .skip Datei wieder.
Wenn du jetzt im Contao Backend eine Datenbankaktualisierung durchführst, sollten keine Änderungen angezeigt werden, außer diese hier:
	
`ALTER TABLE `tl_co_presets` ADD `offset` char(8) NOT NULL default '-';`
`ALTER TABLE `tl_co_presets` CHANGE `preview` `preview` binary(16) NULL;`
`ALTER TABLE `tl_co_presets` CHANGE `pull` `pull` char(8) NOT NULL default '-';	`
`ALTER TABLE `tl_co_presets` CHANGE `push` `push` char(8) NOT NULL default '-';`
`ALTER TABLE `tl_article` DROP `add_ftc_settings`;`

(add_ftc_settings kann gelöscht werden)
Siehe auch Screenshot:

![Update Database](https://github.com/designs2/codeowl_fw_foundation/wiki/update-database-fw-foundation-1.0.0.png)

Damit bleiben dir alle wichtigen Datensätze und Einstellungen erhalten.