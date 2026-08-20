**Das Tray-Symbol fehlt**

- Im Bereich der ausgeblendeten Taskleistensymbole nachsehen.
- YFRemote über das Startmenü erneut starten.
- Es kann immer nur eine YFRemote-Instanz gleichzeitig laufen.

**Die Seite öffnet sich auf dem Smartphone nicht**

- Prüfen, ob beide Geräte im selben Netzwerk sind.
- Die Geräteadresse aus dem Tray verwenden, nicht `localhost`.
- In der Windows-Firewall den Zugriff für private Netzwerke erlauben.
- Prüfen, ob ein Gast-WLAN die Kommunikation zwischen Geräten blockiert.

**Port 5050 ist bereits belegt**

- Andere laufende YFRemote-Instanzen oder Anwendungen auf Port `5050` beenden.
- Entwickler können den Port in `appsettings.json` ändern.

**YFRemote startet nicht**

Startfehler werden hier protokolliert:

```text
%LOCALAPPDATA%\YFRemote\Logs\startup-error.log
```

---

Siehe auch: [Verwendung](Verwendung), [Sicherheit](Sicherheit).
