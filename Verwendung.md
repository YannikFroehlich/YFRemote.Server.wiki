### Auf dem Windows-PC verwenden

YFRemote öffnet kein Terminalfenster. Nach dem Start läuft das Programm als
Tray-Symbol im Infobereich der Taskleiste. Falls das Symbol nicht sofort sichtbar
ist, auf den Pfeil für ausgeblendete Symbole klicken.

- Doppelklick auf das Tray-Symbol: Bedienoberfläche im Browser öffnen
- Rechtsklick: Status, Version, Geräteadresse und weitere Aktionen anzeigen
- `Im Browser öffnen`: Oberfläche auf dem Windows-PC öffnen
- `Geräteadresse kopieren`: Adresse für Smartphone oder Tablet kopieren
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
3. `Geräteadresse kopieren` auswählen.
4. Die angezeigte Adresse auf dem anderen Gerät im Browser öffnen, zum Beispiel:

```text
http://192.168.1.25:5050
```

Auf einem anderen Gerät darf nicht `localhost` verwendet werden, weil sich
`localhost` dort auf das andere Gerät selbst bezieht.

Beim ersten Start kann Windows nach einer Firewall-Freigabe fragen. Für den Zugriff
aus dem Heimnetz muss YFRemote für **private Netzwerke** zugelassen werden.

### Bedienung

Die Browseroberfläche bietet unter anderem:

- Navigationstasten und OK/Enter
- Zurück und Vollbild
- vorherigen, nächsten, geschlossenen oder wiederhergestellten Browser-Tab
- ein Touchpad mit Links- und Rechtsklick
- einstellbare Mausgeschwindigkeit

Einige Medientasten sind in der aktuellen Version noch deaktiviert und entsprechend
gekennzeichnet.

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
