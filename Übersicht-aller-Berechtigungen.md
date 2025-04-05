### Administration
| Berechtigung (alt) | Berechtigung (ab v0.3.5.1) | Beschreibung |
| :--: | :--: | :-- |
| `admin` | `admin` | Gewährt Zugriff und Bearbeitungsrechte für alle Funktionen **(überschreibt andere Berechtigungen)** |
### Antragsverwaltung
| Berechtigung (alt) | Berechtigung (ab v0.3.5.1) | Beschreibung |
| :--: | :--: | :-- |
| `antraege_view` | `application.view` | Benutzer kann Beförderungsanträge einsehen |
| `antraege_edit` | `application.edit` | Benutzer kann Beförderungsanträge bearbeiten |
### Protokollverwaltung (eDIVI)
| Berechtigung (alt) | Berechtigung (ab v0.3.5.1) | Beschreibung |
| :--: | :--: | :-- |
| `edivi_view` | `edivi.view` | Benutzer kann Übersicht der eDIVI Protokolle einsehen |
| `edivi_edit` | `edivi.edit` | Benutzer kann eDIVI Protokolle bearbeiten (Zugriff auf QM-Aktionen & Kommentare) |
### Benutzerverwaltung (für Intranet-Benutzer)
| Berechtigung (alt) | Berechtigung (ab v0.3.5.1) | Beschreibung |
| :--: | :--: | :-- |
| `users_view` | `users.view` | Benutzer kann Übersicht der Benutzer einsehen |
| `users_edit` | `users.edit` | Benutzer kann andere Benutzer mit niedrigeren Berechtigungen bearbeiten |
| `users_create` | `users.create` | Benutzer kann neue Benutzer erstellen |
| `users_delete` | `users.delete` | Benutzer kann bestehende Benutzer löschen |
| `N/V` | `audit.view`| Benutzer kann globalen (Audit-) und Benutzer-Log einsehen (ab v0.3.5) |
### Mitarbeiterverwaltung (für Mitarbeiter-Akten)
| Berechtigung (alt) | Berechtigung (ab v0.3.5.1) | Beschreibung |
| :--: | :--: | :-- |
| `personal_view` | `personnel.view` | Benutzer kann Übersicht der Mitarbeiter und Mitarbeiterprofile einsehen |
| `personal_edit` | `personnel.edit` | Benutzer kann Mitarbeiterprofile und Profildaten bearbeiten |
| `personal_delete` | `personnel.delete` | Benutzer kann Mitarbeiterprofile löschen |
| `personal_kommentar_delete` | `personnel.comment.delete` | Benutzer kann Kommentare in Mitarbeiterprofilen löschen |
| `intra_mitarbeiter_dokumente` | `personnel.documents.manage` | Benutzer kann Dokumente für Mitarbeiter erstellen und löschen |
### Datei-Upload
| Berechtigung (alt) | Berechtigung (ab v0.3.5.1) | Beschreibung |
| :--: | :--: | :-- |
| `files_upload` | `files.upload` | Benutzer kann Dateien hochladen |
| `files_log` | `files.log.view` | Benutzer kann Übersicht der hochgeladenen Dateien einsehen |