### Auf dem Windows-PC verwenden

YFRemote öffnet kein Terminalfenster. Nach dem Start läuft das Programm als
Tray-Symbol im Infobereich der Taskleiste. Falls das Symbol nicht sofort sichtbar
ist, auf den Pfeil für ausgeblendete Symbole klicken.

- Doppelklick auf das Tray-Symbol oder `YFRemote öffnen...`: YFRemote-Fenster öffnen
- Rechtsklick: Menü mit Version, Status, Adresse, PIN und weiteren Aktionen
- `Im Browser öffnen`: Bedienoberfläche auf diesem PC öffnen
- `Geräteadresse kopieren`: Adresse für Smartphone oder Tablet kopieren
- `Datei an Geräte senden...`: eine Datei an verbundene Geräte schicken
- `Gerät klingeln lassen`: ein verlegtes Handy klingeln lassen
- `QR-Code zum Verbinden...`: QR-Code mit Adresse (und optional PIN) zum
  Scannen mit dem Smartphone
- `Gekoppelte Geräte`: Geräte ansehen, ihre Rechte ändern oder sie entkoppeln
- `Einstellungen`: `HTTPS verwenden`, `Zertifikat installieren...` (nur mit HTTPS, siehe
  [Sicherheit](Sicherheit)), `Mit Windows starten` und `Alle Einstellungen...`
- `Beenden`: Server und Tray-Anwendung vollständig schließen

Das YFRemote-Fenster hat fünf Seiten:

| Seite            | Inhalt                                                                                  |
| ---------------- | --------------------------------------------------------------------------------------- |
| `Fernzugriff`    | andere Geräte mit YFRemote finden und ihren Bildschirm bedienen                          |
| `Dieser PC`      | Adresse, PIN, QR-Code und gekoppelte Geräte                                              |
| `Einstellungen`  | HTTPS, Autostart, Sperrbildschirm und UAC, Vollbild, Updates, Diagnoseordner             |
| `Meldungen`      | jede Benachrichtigung einzeln ein- und ausschalten                                       |
| `Erweiterungen`  | Treiber für Controller und zweiten Monitor, Programm für CPU- und GPU-Temperatur          |

Das Fenster lässt sich schließen, YFRemote läuft im Infobereich weiter.

Die lokale Oberfläche ist normalerweise unter folgender Adresse erreichbar:

```text
http://localhost:5050
```

YFRemote funktioniert nur, solange das Tray-Programm läuft.

### Mit Smartphone, Tablet oder anderem Computer verbinden

1. Sicherstellen, dass beide Geräte im selben WLAN beziehungsweise lokalen Netzwerk
   sind.
2. Auf dem Windows-PC mit der rechten Maustaste auf das YFRemote-Tray-Symbol klicken.
3. `Geräteadresse kopieren` auswählen (oder `QR-Code zum Verbinden...` und den
   Code direkt scannen — dann entfällt Schritt 4).
4. Die angezeigte Adresse auf dem anderen Gerät im Browser öffnen, zum Beispiel:

```text
http://192.168.1.25:5050
```

Auf einem anderen Gerät darf nicht `localhost` verwendet werden, weil sich
`localhost` dort auf das andere Gerät selbst bezieht.

5. Beim ersten Öffnen die PIN eingeben, die im Tray-Menü und auf der Seite
   `Dieser PC` steht. Danach bleibt das Gerät gekoppelt (siehe
   [Sicherheit](Sicherheit)); die genutzte PIN wird automatisch ersetzt.

Die Android-App findet PCs im selben Netzwerk selbst: in der App `Steuern` öffnen und
den PC unter `Im Netzwerk gefunden` antippen oder den QR-Code scannen.

Beim ersten Start kann Windows nach einer Firewall-Freigabe fragen. Für den Zugriff
aus dem Heimnetz muss YFRemote für **private Netzwerke** zugelassen werden.

### Bedienung

Die Oberfläche ist in Tabs aufgeteilt. Unter `Einstellungen` → `Tabs` lassen sie sich
ein- und ausblenden und sortieren. Folien, Controller, OBS, Zweiter Monitor und
Zeichentablett sind anfangs ausgeblendet.

- **Remote:** Navigationstasten, OK, Zurück, Vollbild, Browser-Tabs und eine
  Medienleiste mit Lautstärke. Über den Stift oben lassen sich Tasten verschieben, eigene
  Buttons anlegen und Makros aufnehmen. `Energie` enthält Ruhemodus, Neustart,
  Herunterfahren, Sperren, Bildschirm aus und einen Timer.
- **Touchpad:** Links-, Rechts- und Mittelklick, Ziehen (Tippen, dann erneut berühren
  und bewegen), Doppeltipp, Scrollen mit zwei Fingern; dazu ein Textfeld mit
  „Live“-Schalter und Diktat, Zwischenablage und Dateien.
- **Bildschirm:** den Bildschirm des PCs live sehen und bedienen, mit Ton, dem Handy als
  Mikrofon und Vollbild.
- **Tastatur:** Tasten und Tastenkürzel.
- **PC:** Auslastung und Temperaturen, Helligkeit, Anzeige- und Energiemodus, Mikrofon
  und offene Fenster.
- **Mixer:** Lautstärke pro App, Ein- und Ausgabegeräte, Voicemeeter.
- **Folien:** Präsentationen steuern, mit Laserpointer und Zielzeit.
- **Controller:** virtueller Xbox-Controller für Spiele, bis zu vier Spieler. Windows
  braucht dafür einmalig den Treiber ViGEmBus (Seite `Erweiterungen`).
- **OBS:** Stream, Aufnahme, Szenen, Quellen und Ton von OBS Studio.
- **Zweiter Monitor (Beta):** das Gerät erweitert den Windows-Bildschirm, mit 60 Hz im
  WLAN und bis zu 120 Hz über USB-Kabel.
- **Zeichentablett (Beta):** ein Tablet mit Stift wird zum Grafiktablett für Windows.

Das Mikrofon oben rechts nimmt Sprachbefehle an, zum Beispiel „Lauter“, „Sperren“ oder
„Öffne Spotify“. Im Browser braucht es dafür HTTPS, in der Android-App nicht.

Mausgeschwindigkeit, Aussehen, Sprache und Layout-Profile stehen in den Einstellungen.
Mit `Layouts mit diesem PC abgleichen` teilen sich mehrere Geräte dieselben Profile.

### Zusätzlich in der Android-App

- Widgets für Medien, Schnellaktionen, PC-Status und eigene Buttons sowie Schnellkacheln
- Handy-Benachrichtigungen am PC anzeigen und dort beantworten
- Zwischenablage im Hintergrund abgleichen
- Verbindung über USB-Kabel (USB-Debugging muss am Handy aktiviert sein)
- `Freigeben`: das Handy selbst von einem anderen Gerät fernsteuern lassen
- `Controller`: das Handy als Bluetooth-Gamepad, ohne App auf der Gegenseite

### Verschlüsselte Verbindung (optional)

HTTPS schaltet man im Tray-Menü unter `Einstellungen` mit `HTTPS verwenden` ein,
YFRemote startet dafür neu. Danach steht dort auch `Zertifikat installieren...`. Der QR-Code darin führt zu einem Zertifikat, das
einmalig auf dem Smartphone installiert wird (Anleitung für Android und
iOS direkt im Dialog) — danach läuft die Verbindung ohne Browser-Warnung
verschlüsselt. Ohne Zertifikat ist sie ebenfalls verschlüsselt, der Browser zeigt
dann aber eine Warnung. Nach dem Aktivieren von HTTPS muss jedes Gerät sich einmal neu
koppeln (siehe [Sicherheit](Sicherheit)).

### Auf dem iPhone/iPad zum Home-Bildschirm hinzufügen

Über Safaris Teilen-Menü „Zum Home-Bildschirm“ hinzugefügt, startet YFRemote
ohne Safaris Adress- und Tab-Leisten unter dem Namen „YFRemote“.

### Updates

YFRemote prüft kurz nach dem Start und danach alle sechs Stunden auf neue stabile
Versionen. Wenn ein Update verfügbar ist, steht im Tray-Menü beispielsweise:

```text
Neue Version v1.0.3 verfügbar - installieren
```

Nach einem Klick wird das Update heruntergeladen, YFRemote beendet, aktualisiert und
automatisch neu gestartet. Das funktioniert sowohl für EXE- als auch für
MSI-Installationen. Der gewählte Installationsordner bleibt erhalten.

---

Siehe auch: [Installation](Installation), [Fehlerbehebung](Fehlerbehebung).
