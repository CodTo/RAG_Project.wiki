# Checkliste für den Arbeitsstart
1. Visual Studio Code öffnen

1. Starte VS Code und öffne dein Projektverzeichnis.
1. Virtuelle Umgebung aktivieren

1. Öffne das Terminal in VS Code und aktiviere die virtuelle Umgebung:
1. Windows: venv\Scripts\activate
1. Mac/Linux: source venv/bin/activate
1. Achte darauf, dass (venv) im Terminal angezeigt wird, um sicherzugehen, dass die Umgebung aktiv ist.
1. Git-Status prüfen

1. Überprüfe, ob das Repository aktuell ist:
1. bash
1. Code kopieren
1. git status
1. Falls Änderungen oder neue Commits im Remote-Repository sind, führe git pull origin master aus, um die neuesten Updates zu holen.
1. Zuletzt geänderte Dateien durchsehen

Öffne die zuletzt bearbeiteten Dateien und überprüfe den Stand, damit du dich schnell orientieren kannst.
Arbeitsziel festlegen

Definiere das Ziel für die aktuelle Sitzung, um strukturiert an den nächsten Schritten zu arbeiten.

# Checkliste für das Arbeitsende
1. Speichere alle Änderungen

1. Speichere alle Dateien in Visual Studio Code:
1. Windows: Strg + S für einzelne Dateien oder Alle speichern im Menü.
1. Änderungen committen

1. Stelle sicher, dass alle Änderungen zur Staging-Area hinzugefügt und committet werden:
1. bash
1. Code kopieren
1. git add .
1. git commit -m "Kurze Beschreibung der Änderungen"
1. Änderungen auf GitHub pushen

1. Lade alle Commits auf den "master"-Branch im Remote-Repository hoch:
1. bash
1. Code kopieren
1. git push origin master
1. Virtuelle Umgebung deaktivieren

1. Deaktiviere die virtuelle Umgebung, um den Arbeitsbereich aufzuräumen:
1. bash
1. Code kopieren
1. deactivate
1. Letzten Stand dokumentieren (optional)

1. Notiere dir kurz den Stand oder den nächsten Schritt im Projekt, um beim nächsten Start leichter anzuknüpfen.
1. VS Code schließen

1. Schließe alle geöffneten Terminals und Visual Studio Code.