# YFRemote Wiki

YFRemote verwandelt ein Smartphone, Tablet oder einen zweiten Computer in eine
Fernbedienung für einen Windows-PC. Die Anwendung läuft unauffällig im Infobereich
der Taskleiste und stellt die Bedienoberfläche im lokalen Netzwerk über den Browser
bereit. Dazu gibt es eine Android-App, die Geräte im Netzwerk selbst findet, und
einen Linux-Server im Beta-Kanal (siehe [Installation](Installation)).

## Seiten

- [Installation](Installation) — Voraussetzungen, Download, Installationsschritte
- [Verwendung](Verwendung) — Bedienung, Verbindung herstellen, Updates, Deinstallieren
- [Fehlerbehebung](Fehlerbehebung) — Lösungen für häufige Probleme
- [Sicherheit](Sicherheit) — bekannte Einschränkungen und Empfehlungen
- [Entwicklung](Entwicklung) — Entwicklungsumgebung, Architektur, Endpunkte
- [Release-Prozess](Release-Prozess) — wie neue Versionen veröffentlicht werden

## Repository

Der gesamte Quellcode liegt in
[`YFRemote.Server`](https://github.com/YannikFroehlich/YFRemote.Server):

- `client/` — Angular-Oberfläche
- `android/` — Android-App (Kotlin)
- Repository-Wurzel — .NET-Server, Tray-App, Installer und Updates
