### Voraussetzungen

- Windows 10 oder Windows 11 (64 Bit)
- ein aktueller Webbrowser
- für die Fernsteuerung von einem anderen Gerät: beide Geräte im selben lokalen
  Netzwerk beziehungsweise WLAN

Node.js, Angular und das .NET SDK werden **nicht** benötigt. Der Angular-Client ist
bereits fertig gebaut und im Installer enthalten. Auch die benötigte .NET-Laufzeit
wird mitgeliefert.

### Herunterladen

Alle fertigen Downloads befinden sich im
[aktuellen GitHub Release](https://github.com/YannikFroehlich/YFRemote.Server/releases/latest).

Es gibt zwei Installer:

| Datei                                                                                                                          | Verwendung                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| [`YFRemote-win-Setup.exe`](https://github.com/YannikFroehlich/YFRemote.Server/releases/latest/download/YFRemote-win-Setup.exe) | Schnelle Installation für den aktuellen Benutzer ohne Einrichtungsassistenten      |
| [`YFRemote-win.msi`](https://github.com/YannikFroehlich/YFRemote.Server/releases/latest/download/YFRemote-win.msi)             | Windows-Installationsassistent mit Auswahl von Installationsbereich und Zielordner |

Für eine normale Installation reicht `YFRemote-win-Setup.exe`. Wer den
Installationsort auswählen oder YFRemote systemweit installieren möchte, verwendet
`YFRemote-win.msi`.

### Installieren

1. Den gewünschten Installer aus dem aktuellen Release herunterladen.
2. Die heruntergeladene Datei öffnen.
3. Beim MSI bei Bedarf Installationsart und Zielordner auswählen.
4. Die Installation abschließen. YFRemote startet anschließend und erscheint unten
   rechts im Infobereich der Windows-Taskleiste.

Die Builds sind derzeit nicht mit einem kostenpflichtigen Code-Signing-Zertifikat
signiert. Windows kann deshalb `Unbekannter Herausgeber` oder eine
Microsoft-Defender-SmartScreen-Warnung anzeigen. Fahre nur fort, wenn die Datei aus
dem oben verlinkten offiziellen GitHub-Release stammt.

Standardpfade:

- One-Click-Setup: `%LOCALAPPDATA%\YFRemote`
- systemweite MSI-Installation: `C:\Program Files\YFRemote`
- tatsächliche Programmdatei: `<Installationsordner>\current\YFRemote.Server.exe`

Der Ordner `current` wird bei Updates automatisch ausgetauscht und sollte nicht
manuell verändert werden.

### Deinstallieren

YFRemote kann über Windows deinstalliert werden:

```text
Einstellungen > Apps > Installierte Apps > YFRemote > Deinstallieren
```

---

Weiter mit [Verwendung](Verwendung).
