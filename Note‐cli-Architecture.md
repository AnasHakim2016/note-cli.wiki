Das Projekt ist ein kleines Kommandozeilentool, mit dem man Notizen speichern, auflisten und löschen kann. Jede Notiz wird als einfache Textdatei unter .notes/db/ gespeichert, wobei der Dateiname der SHA-Hash des Inhalts ist – ohne Titel, ohne Endung. Eine Notiz ist schlicht ihr Inhalt. Den Code dafür bekommst du bereitgestellt. Du musst ihn nicht selbst schreiben und wirst auch nicht darüber befragt.

Die drei Commands:

note add <text> – Speichert die Notiz unter .notes/db/<hash>
note list – Listet alle gespeicherten Notizen mit ihrem Hash auf
note delete <hash> – Löscht die Notiz mit dem entsprechenden Hash
Repository-Struktur

Der main-Branch enthält die Basis des Projekts und soll folgende Commits in dieser Reihenfolge aufweisen:

„Initial commit" – README, Lizenz, .gitignore
„Add project structure" – grundlegende Ordnerstruktur
„Implement note add" – Notiz hinzufügen, gespeichert unter .notes/db/<hash>
„Implement note list" – alle gespeicherten Notizen auflisten
Zusätzlich gibt es zwei weitere Branches:

feature/delete – baut auf dem dritten Commit von main auf und implementiert note delete <hash>. Dieser Branch ist damit bewusst einen Commit hinter main.

gh-pages – enthält eine einfache statische Landingpage für note-cli, die über GitHub Pages erreichbar ist.