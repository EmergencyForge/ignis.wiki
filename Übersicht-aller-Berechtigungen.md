### Administration
| Berechtigung | Beschreibung |
| :--: | :-- |
| `admin` | Gewährt Zugriff und Bearbeitungsrechte für alle Funktionen **(überschreibt andere Berechtigungen)** |
### Antragsverwaltung
| Berechtigung | Beschreibung |
| :--: | :-- |
| `antraege_view` | Benutzer kann Beförderungsanträge einsehen |
| `antraege_edit` | Benutzer kann Beförderungsanträge bearbeiten |
### Protokollverwaltung (eDIVI)
| Berechtigung | Beschreibung |
| :--: | :-- |
| `edivi_view` | Benutzer kann Übersicht der eDIVI Protokolle einsehen |
| `edivi_edit` | Benutzer kann eDIVI Protokolle bearbeiten (Zugriff auf QM-Aktionen & Kommentare) |
### Benutzerverwaltung (für Intranet-Benutzer)
| Berechtigung | Beschreibung |
| :--: | :-- |
| `users_view` | Benutzer kann Übersicht der Benutzer einsehen |
| `users_edit` | Benutzer kann andere Benutzer mit niedrigeren Berechtigungen bearbeiten |
| `users_create` | Benutzer kann neue Benutzer erstellen |
| `users_delete` | Benutzer kann bestehende Benutzer löschen |
| `audit_log` | Benutzer kann globalen (Audit-) und Benutzer-Log einsehen (ab v0.3.5) |
### Mitarbeiterverwaltung (für Mitarbeiter-Akten)
| Berechtigung | Beschreibung |
| :--: | :-- |
| `personal_view` | Benutzer kann Übersicht der Mitarbeiter und Mitarbeiterprofile einsehen |
| `personal_edit` | Benutzer kann Mitarbeiterprofile und Profildaten bearbeiten |
| `personal_delete` | Benutzer kann Mitarbeiterprofile löschen |
| `personal_kommentar_delete` | Benutzer kann Kommentare in Mitarbeiterprofilen löschen |
| `intra_mitarbeiter_dokumente` | Benutzer kann Dokumente für Mitarbeiter erstellen und löschen |
### Datei-Upload
| Berechtigung | Beschreibung |
| :--: | :-- |
| `files_upload` | Benutzer kann Dateien hochladen |
| `files_log` | Benutzer kann Übersicht der hochgeladenen Dateien einsehen |