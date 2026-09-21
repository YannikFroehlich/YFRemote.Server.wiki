Diese Seite beschreibt die Windows-Installation; für Linux siehe den Abschnitt
[Linux (Beta)](#linux-beta) unten.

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

### Linux (Beta)

Für Linux gibt es ebenfalls einen Server, aktuell im Beta-Kanal für `x86_64`
und `arm64`. Im [aktuellen GitHub Release](https://github.com/YannikFroehlich/YFRemote.Server/releases/latest)
liegt er als `YFRemote-linux-x64-beta.AppImage` beziehungsweise
`YFRemote-linux-arm64-beta.AppImage`:

```bash
chmod +x YFRemote-linux-x64-beta.AppImage
./YFRemote-linux-x64-beta.AppImage
```

Es gibt kein Tray-Symbol; die Kopplungs-PIN erscheint stattdessen beim Start
auf der Konsole (oder unter `journalctl --user -u yfremote`, sofern als
systemd-Dienst eingerichtet — Vorlage dafür: `packaging/linux/yfremote.service`
im Repository). Das Kernelmodul `uinput` muss geladen sein
(`sudo modprobe uinput`), und der ausführende Benutzer braucht Zugriff auf
`/dev/uinput` über eine udev-Regel (Vorlage:
`packaging/linux/99-yfremote-uinput.rules`).

Der `arm64`-Build ist bislang nicht auf echter Hardware verifiziert; Probleme
bitte als [Issue](https://github.com/YannikFroehlich/YFRemote.Server/issues)
melden.

---

Weiter mit [Verwendung](Verwendung).
