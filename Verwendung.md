### Auf dem Windows-PC verwenden

YFRemote öffnet kein Terminalfenster. Nach dem Start läuft das Programm als
Tray-Symbol im Infobereich der Taskleiste. Falls das Symbol nicht sofort sichtbar
ist, auf den Pfeil für ausgeblendete Symbole klicken.

- Doppelklick auf das Tray-Symbol: Bedienoberfläche im Browser öffnen
- Rechtsklick: Status, Version, Geräteadresse, PIN und weitere Aktionen anzeigen
- `Im Browser öffnen`: Oberfläche auf dem Windows-PC öffnen
- `Geräteadresse kopieren`: Adresse für Smartphone oder Tablet kopieren
- `Verbindungs-QR-Code anzeigen`: QR-Code mit Adresse (und optional PIN) zum
  Scannen mit dem Smartphone
- `Zertifikat installieren...`: nur sichtbar, wenn HTTPS aktiviert ist (siehe
  [Sicherheit](Sicherheit)) — QR-Code samt Anleitung, um dem Gerät das
  selbst ausgestellte Zertifikat vertrauen zu lassen
- `Mit Windows starten`: automatischen Start für den aktuellen Windows-Benutzer
  ein- oder ausschalten
- `Beenden`: Server und Tray-Anwendung vollständig schließen

Die lokale Oberfläche ist normalerweise unter folgender Adresse erreichbar:

```text
http://localhost:5050
```

YFRemote funktioniert nur, solange das Tray-Programm läuft.

### Mit Smartphone, Tablet oder anderem Computer verbinden

1. Sicherstellen, dass beide Geräte im selben WLAN beziehungsweise lokalen Netzwerk
   sind.
2. Auf dem Windows-PC mit der rechten Maustaste auf das YFRemote-Tray-Symbol klicken.
3. `Geräteadresse kopieren` auswählen (oder `Verbindungs-QR-Code anzeigen` und den
   Code direkt scannen — dann entfällt Schritt 4).
4. Die angezeigte Adresse auf dem anderen Gerät im Browser öffnen, zum Beispiel:

```text
http://192.168.1.25:5050
```

Auf einem anderen Gerät darf nicht `localhost` verwendet werden, weil sich
`localhost` dort auf das andere Gerät selbst bezieht.

5. Beim ersten Öffnen nach der im Tray-Menü angezeigten PIN fragen. Nach
   einmaliger Eingabe bleibt das Gerät dauerhaft gekoppelt (siehe
   [Sicherheit](Sicherheit)); die genutzte PIN wird danach automatisch
   ersetzt.

Beim ersten Start kann Windows nach einer Firewall-Freigabe fragen. Für den Zugriff
aus dem Heimnetz muss YFRemote für **private Netzwerke** zugelassen werden.

### Bedienung

Die Browseroberfläche bietet unter anderem:

- Navigationstasten und OK/Enter, Zurück und Vollbild
- vorherigen, nächsten, geschlossenen oder wiederhergestellten Browser-Tab
- Medientasten: Titel zurück/vor, Stopp, Lautstärke
- drei Energie-Aktionen (Ruhemodus, Neustart, Herunterfahren) — jede fragt vor
  dem Senden extra nach, weil sie sich vom Handy aus nicht zurücknehmen lässt
- ein Touchpad mit Links-, Rechts- und Mittelklick, Ziehen (Tippen, dann
  erneut berühren und bewegen), Doppeltipp für Doppelklick sowie Zwei- und
  Drei-Finger-Gesten für Scrollen, Rechts- und Mittelklick
- einstellbare Mausgeschwindigkeit inklusive optionaler Beschleunigung
- ein Texteingabefeld mit „Live“-Schalter, das jeden Tastendruck sofort statt
  erst nach „Senden“ überträgt
- eigene Stile sowie Hell-/Dunkel-Modus unter Einstellungen

### Verschlüsselte Verbindung (optional)

Ist auf dem Server HTTPS aktiviert, zeigt das Tray-Menü zusätzlich
`Zertifikat installieren...`. Der QR-Code darin führt zu einem Zertifikat, das
einmalig auf dem Smartphone installiert werden muss (Anleitung für Android und
iOS direkt im Dialog) — danach läuft die Verbindung ohne Browser-Warnung
verschlüsselt. Nach dem Aktivieren von HTTPS muss jedes Gerät sich einmal neu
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
