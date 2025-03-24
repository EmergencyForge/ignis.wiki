Du willst **intraRP** auch für dein Projekt verwenden? Mit dieser Anleitung findest du heraus, welche Schritte dich zu einer anwendbaren Version von **intraRP** bringen.

### Was wird benötigt?
- **Einen Webserver** - Anbieter hierfür lassen sich einfach per Google-Suche finden.
- **Eine Datenbank** - Wie diese erstellt werden kann, musst du individuell bei deinem Hoster herausfinden.
- **[FontAwesome](https://fontawesome.com/)** - Während der Entwicklung wurden teilweise eventuell Pro-Icons verwendet. Gegebenenfalls müssen diese getauscht werden. Ebenso muss die kostenlose Version ggf. eigenständig implementiert werden.

### intraRP aufsetzen
1. Lade dir die [neueste Version](https://github.com/itshypax/intraRP/archive/refs/heads/main.zip) von intraRP herunter.
2. Ziehe die heruntergeladenen Dateien (außer .sql-Dateien und die `phpinfo.php` in dein Website-Verzeichnis).
3. Importiere die leere Datenbank-Struktur aus der Datei `datenbank.sql` in deine Datenbank. Greife hierfür auf deine Datenbank zu, wähle "importieren" aus und wähle die heruntergeladene SQL-Datei an.
   - Wenn gewünscht, können ein paar grundlegende Daten direkt mit der Datei `beispieldaten.sql` importiert werden. Dies ist erst <u>nach</u> dem Importieren der `datenbank.sql` fehlerfrei möglich. In dieser Datei ist z.B. ein Testbenutzer, einige grundlegende Ränge und Qualifikationen bereits vorhanden.
4. Öffne die Konfigurierungsdatei unter `/assets/config/config.php` und passe diese gemäß deinen Wünschen an. `SYSTEM_COLOR` muss als [HEX-Code](https://kulturbanause.de/faq/hexadezimal-code/) angegeben werden.
```php
// BASIS DATEN
define('SYSTEM_NAME', 'intraRP'); // Eigenname des Intranets
define('SYSTEM_VERSION', '0.3 WIP'); // Versionsnummer
define('SYSTEM_COLOR', '#85170c'); // Hauptfarbe des Systems
define('SYSTEM_URL', 'CHANGE_ME'); // Domain des Systems
define('SYSTEM_LOGO', '/assets/img/defaultLogo.webp'); // Ort des Logos (entweder als relativer Pfad oder Link)
define('META_IMAGE_URL', ''); // Ort des Bildes, welches in der Link-Vorschau angezeigt werden soll (immer als Link angeben!)
// SERVER DATEN
define('SERVER_NAME', 'CHANGE_ME'); // Name des Servers
define('SERVER_CITY', 'Musterstadt'); // Name der Stadt in welcher der Server spielt
// RP DATEN
define('RP_ORGTYPE', 'Berufsfeuerwehr'); // Art/Name der Organisation
define('RP_STREET', 'Musterweg 0815'); // Straße der Organisation
define('RP_ZIP', '1337'); // PLZ der Organisation
// DATENBANK ZUGRIFF
define('DB_HOST', 'localhost'); // Host der Datenbank (kann auch localhost sein)
define('DB_USER', 'CHANGE_ME'); // Benutzername der Datenbank
define('DB_PASS', 'CHANGE_ME'); // Passwort der Datenbank
define('DB_NAME', 'CHANGE_ME'); // Name der Datenbank
```
5. Solltest du die Beispieldaten importiert haben, kannst du dich nun unter dem Link deiner Website unter dem Verzeichnis `/admin/login.php` mit dem Benutzernamen `admin` und Passwort `admin123!` einloggen.
   - **Alternativ musst du in der Datenbank einen neuen Benutzer erstellen:**
   - Öffne hierfür die Tabelle `intra_users` in der Datenbank. `username` ist dabei der Benutzername, `fullname` soll der Vor- und Zuname des RP-Charakters der Person sein (dieser wird später in Dokumenten und weiterem verwendet).
   - Das Passwort muss als verschlüsselt angegeben werden (das ist z.B. mit dem Tool von [Bcrypt](https://bcrypt.online/) möglich).
   - `aktenid` und `role` können auf `0` festgelegt werden und `full_admin` sollte auf `1` gesetzt werden.
6. In der Tabelle `intra_users_roles` müssen die Ränge (oder "Rollen") für das Intranet festgelegt werden.
   - Das Feld `color` sollte hierbei die [Bezeichnung der Hintergrund-Farbe aus Bootstrap](https://getbootstrap.com/docs/5.3/components/badge/#background-colors) verwenden.
   - Unter `permissions` sollten die jeweiligen Berechtigungen eingetragen werden. Dies muss als string angegeben sein (z.B. `["admin", "antraege_view"]`. Eine Übersicht über alle Berechtigungen findest du **[hier](https://github.com/itshypax/intraRP/wiki/%C3%9Cbersicht-aller-Berechtigungen)**.
7. Unter den Tabellen `intra_mitarbeiter_dienstgrade`, `intra_mitarbeiter_fwquali`, `intra_mitarbeiter_rdquali` können in der Datenbank weitere Anpassungen für die verwendeten Dienstgrade und Qualifikationen vorgenommen werden. Wichtig hierbei ist, dass je niedriger die festgelegte Zahl im Feld `priority` ist, desto höher wird der Rang oder die Qualifikation sortiert.
8. Für die Verwendung des eDIVI Protokolls müssen in den Tabellen `intra_edivi_fahrzeuge` und `intra_edivi_ziele` noch Fahrzeuge und Zielorte festgelegt werden. 
9. Nun kannst du intraRP in seinem vollen Funktionsumfang verwenden! 

### Weitere Anpassung
- Unter `/assets/favicon` können die Dateien zur Bearbeitung des Favicon (Icon, welches im Browser neben dem Seitentitel angezeigt wird) eingesehen und geändert werden. Zum Generieren der entsprechenden Dateien empfehle ich den [RealFaviconGenerator](https://realfavicongenerator.net/).
- Grundsätzlich können alle Dateien an dem System frei und nach eigenen Wünschen angepasst und bearbeitet werden. Für Ergänzungen zum System (bspw. über eigene Erweiterungen) freue ich mich immer und gerne erweitere ich das System künftig weiter.

### Weitere Fragen?
Immer noch Fragen? Kontaktiere mich gerne über Discord **@hypax** oder erstelle ein [Issue](https://github.com/itshypax/intraRP/issues). 