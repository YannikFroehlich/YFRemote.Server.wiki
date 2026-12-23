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

Für Windows gibt es zwei Installer (`X.Y.Z` steht für die Version):

| Datei                            | Verwendung                                                                         |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| `YFRemote-win-Setup-X.Y.Z.exe`   | Schnelle Installation für den aktuellen Benutzer ohne Einrichtungsassistenten      |
| `YFRemote-win-X.Y.Z.msi`         | Windows-Installationsassistent mit Auswahl von Installationsbereich und Zielordner |

Für eine normale Installation reicht die Setup-Datei. Wer den Installationsort
auswählen oder YFRemote systemweit installieren möchte, verwendet die MSI-Datei. Nur
mit der systemweiten Installation unter `C:\Program Files` lassen sich auch
Sperrbildschirm und UAC-Abfragen vom Handy bedienen.

Den Installer und die Android-App gibt es auch im
[YFAppstore](https://apps.yfserver.de).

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

### Android-App

Die App ist freiwillig, der Browser reicht zum Steuern. Sie findet Geräte im Netzwerk
selbst, weckt PCs per Wake-on-LAN, bringt Widgets mit und lässt das Handy auch selbst
fernsteuern. Sie braucht Android 8 oder neuer.

- über den [YFAppstore](https://apps.yfserver.de), dann kommen Updates automatisch, oder
- als `YFRemote-Android-vX.Y.Z.apk` aus dem
  [aktuellen GitHub Release](https://github.com/YannikFroehlich/YFRemote.Server/releases/latest)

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
