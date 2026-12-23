**Das Tray-Symbol fehlt**

- Im Bereich der ausgeblendeten Taskleistensymbole nachsehen.
- YFRemote über das Startmenü erneut starten.
- Es kann immer nur eine YFRemote-Instanz gleichzeitig laufen.

**Die Seite öffnet sich auf dem Smartphone nicht**

- Prüfen, ob beide Geräte im selben Netzwerk sind.
- Die Geräteadresse aus dem Tray verwenden, nicht `localhost`.
- In der Windows-Firewall den Zugriff für private Netzwerke erlauben.
- Prüfen, ob ein Gast-WLAN die Kommunikation zwischen Geräten blockiert.

**Auf dem Handy steht „Aktuell kein Zugriff“**

- Das Gerät hat keine Rechte. Im YFRemote-Fenster auf `Dieser PC` das Gerät auswählen
  und unter `Berechtigungen...` Rechte geben. Das ist bei neuen USB-Geräten normal.

**Der Tab Controller, OBS, Folien oder Zweiter Monitor fehlt**

- Diese Tabs sind anfangs ausgeblendet: `Einstellungen` → `Tabs`.
- Der Controller braucht unter Windows den Treiber ViGEmBus, OBS seinen
  WebSocket-Server (in OBS: Werkzeuge → WebSocket-Servereinstellungen).

**Port 5050 ist bereits belegt**

- Andere laufende YFRemote-Instanzen oder Anwendungen auf Port `5050` beenden.
- Entwickler können den Port in `appsettings.json` ändern.

**YFRemote startet nicht**

Startfehler werden hier protokolliert:

```text
%LOCALAPPDATA%\YFRemote\Logs\startup-error.log
```

Im selben Ordner liegen die laufenden Protokolle. Im YFRemote-Fenster öffnet ihn
`Einstellungen` → `Diagnoseordner öffnen`.

**Die PIN wird abgelehnt oder das Gerät kommt nicht durch**

- PINs sind 10 Minuten gültig und werden nach jeder erfolgreichen Kopplung
  automatisch neu erzeugt — im Tray-Menü nachsehen, ob sie sich geändert hat.
- Nach 90 Tagen ohne Verbindung wird ein Gerät entkoppelt und muss neu gekoppelt
  werden.
- Nach 5 falschen Versuchen von derselben IP-Adresse sperrt der Server
  Kopplungsversuche für 60 Sekunden.

**(Linux) Eingaben kommen nicht an, obwohl der Server läuft**

- Prüfen, ob das Kernelmodul geladen ist: `lsmod | grep uinput`, sonst
  `sudo modprobe uinput`.
- Der ausführende Benutzer muss in der Gruppe `input` sein (Vorlage:
  `packaging/linux/99-yfremote-uinput.rules` im Repository) — eine neue
  Gruppenmitgliedschaft wirkt erst nach einer neuen Anmeldesitzung, nicht in
  der bereits offenen Shell.

---

Siehe auch: [Verwendung](Verwendung), [Sicherheit](Sicherheit).
