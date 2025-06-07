Du willst **intraRP** auch für dein Projekt verwenden? Mit dieser Anleitung findest du heraus, welche Schritte dich zu einer anwendbaren Version von **intraRP** bringen.

### Was wird benötigt?
- **Einen Webserver** mit Möglichkeit zur Verwendung von "Composer" - Anbieter hierfür lassen sich einfach per Google-Suche finden.
- **Eine Datenbank** - Wie diese erstellt werden kann, musst du individuell bei deinem Hoster herausfinden.
- **Eine Discord-Applikation** - Eine Erklärung, wie du diese erstellst und konfigurieren musst, findest du [hier](https://github.com/intraRP/intraRP/wiki/Setup-%E2%80%90-Discord%E2%80%90Applikation-erstellen).

### intraRP aufsetzen
1. Lade dir die neueste Version von intraRP herunter.
2. Lade die heruntergeladenen Dateien (außer .sql-Dateien in dein Website-Verzeichnis) auf deinen Webserver hoch.
3. Bearbeite den Namen der Datei `.env.example` zu `.env` und hinterlege die Daten deiner Datenbank & deiner Discord-Applikation.
3. **Achtung! Dieser Schritt kann ab Version 0.4.1.6 ignoriert und übersprungen werden!** Importiere die leere Datenbank-Struktur aus der Datei `datenbank.sql` in deine Datenbank. Greife hierfür auf deine Datenbank zu, wähle "importieren" aus und wähle die heruntergeladene SQL-Datei an.
4. Führe Composer auf deinem Webspace aus (in Plesk besteht dafür etwa eine eigene Funktion).
4. Öffne die Konfigurierungsdatei unter `/assets/config/config.php` und passe diese gemäß deinen Wünschen an. `SYSTEM_COLOR` muss als [HEX-Code](https://kulturbanause.de/faq/hexadezimal-code/) angegeben werden.
5. In der Tabelle `intra_users_roles` müssen die Ränge (oder "Rollen") für das Intranet festgelegt werden.
   - Das Feld `color` sollte hierbei die [Bezeichnung der Hintergrund-Farbe aus Bootstrap](https://getbootstrap.com/docs/5.3/components/badge/#background-colors) verwenden.
   - Unter `permissions` sollten die jeweiligen Berechtigungen eingetragen werden. Dies muss als string angegeben sein (z.B. `["admin", "antraege.view"]`. Eine Übersicht über alle Berechtigungen findest du **[hier](https://github.com/itshypax/intraRP/wiki/%C3%9Cbersicht-aller-Berechtigungen)**.
6. Für die Verwendung des eDIVI Protokolls müssen im Intranet noch Fahrzeuge und Transportziele hinterlegt werden. 
#### Nun kannst du intraRP in seinem vollen Funktionsumfang verwenden! 

### Weitere Anpassung
- Unter `/assets/favicon` können die Dateien zur Bearbeitung des Favicon (Icon, welches im Browser neben dem Seitentitel angezeigt wird) eingesehen und geändert werden. Zum Generieren der entsprechenden Dateien empfehle ich den [RealFaviconGenerator](https://realfavicongenerator.net/).
- Grundsätzlich können alle Dateien an dem System frei und nach eigenen Wünschen angepasst und bearbeitet werden. Für Ergänzungen zum System (bspw. über eigene Erweiterungen) freue ich mich immer und gerne erweitere ich das System künftig weiter.
- Benutzt du intraRP für ein FiveM-Projekt? Dann empfehlen wir dir unser eigenes [intraTab](https://github.com/intraRP/intraTab) - eine direkte Ingame-Anbindung an das Notfallprotokoll von intraRP. 

### Weitere Fragen?
Immer noch Fragen? Kontaktiere mich gerne über Discord **@hypax** oder erstelle ein [Issue](https://github.com/intraRP/intraRP/issues). 