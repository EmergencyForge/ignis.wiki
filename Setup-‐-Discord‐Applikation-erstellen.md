Für die neuesten Versionen wird Discord als Methode zur Benutzer-Authentifizierung verwendet. Hierfür wird eine Applikation mit einer bestimmten Konfiguration benötigt.

## Discord-Applikation erstellen & konfigurieren
1. Öffne das [Discord Developers Portal](https://discord.com/developers/applications), klicke auf "New Applciation" und gib den gewünschten Namen deiner Applikation ein.
2. Klicke links in der Auswahl auf den Tab "OAuth2", kopiere die Client-ID und lasse dir einen neuen Client Secret (über die Funktion "Reset Secret") generieren. Füge diese entsprechend in deine `.env` Datei an der entsprechenden Stelle ein.
3. Auf der selben Seite unter "Redirects" musst die du Callback-URL deiner Seite hinterlegen. Gib hierfür die URL deiner Seite mit `http://` bzw. `https://` und dem Pfad `/auth/callback.php` an. **Beispiel:** `https://intrarp.de/auth/callback.php`

#### Jetzt kannst du mit dem [weiteren Setup](https://github.com/itshypax/intraRP/wiki/Setup-%E2%80%90-intraRP-aufsetzen-&-einrichten) von intraRP fortfahren.