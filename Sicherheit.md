YFRemote verlangt vor jeder Fernsteuerung eine einmalige Kopplung über eine PIN.
Die aktuelle PIN steht im Tray-Menü (Windows) beziehungsweise beim Start auf der
Konsole bzw. unter `journalctl --user -u yfremote` (Linux, siehe
[Installation](Installation)) und lässt sich dort jederzeit neu erzeugen. Ein
QR-Code öffnet die Geräteadresse direkt auf dem Smartphone und kann die PIN
optional im URL-Fragment vorausfüllen, ohne sie an den HTTP-Server zu
übertragen. Nach einer erfolgreichen Kopplung wird automatisch eine neue PIN
erzeugt, und ein Gerät erhält sein dauerhaftes Token erst, nachdem die Kopplung
sicher gespeichert wurde. Gekoppelte Geräte stehen im YFRemote-Fenster auf der
Seite `Dieser PC` und lassen sich dort einzeln entfernen; im Client kann sich das aktuelle Gerät unter
Einstellungen mit „Dieses Gerät entkoppeln“ auch selbst serverseitig abmelden.
Falsche PINs werden pro IP-Adresse begrenzt (5 Versuche, danach 60 Sekunden
Sperre).

Jedes Gerät lässt sich auf einzelne Rechte beschränken: Medien, Maus und Tastatur,
Bildschirm, Dateien, Zwischenablage, Benachrichtigungen sowie PC und Apps
(`Berechtigungen...` auf der Seite `Dieser PC`). Ein per USB-Kabel verbundenes Gerät
koppelt sich ohne PIN, hat aber erst Zugriff, wenn du ihm dort Rechte gibst. Geräte,
die sich 90 Tage nicht verbunden haben, werden automatisch entkoppelt.

Optional lässt sich HTTPS aktivieren (Port 5443): im Tray-Menü unter `Einstellungen`
oder auf der gleichnamigen Seite des Fensters mit `HTTPS verwenden`. Ohne Oberfläche
geht es über `Https:Enabled` in `appsettings.json`. Der Server stellt dafür einmalig eine eigene, lokale
Zertifizierungsstelle aus und signiert damit ein Zertifikat für alle lokalen
IPv4-Adressen. An derselben Stelle zeigt „Zertifikat installieren...“ einen
QR-Code und eine Anleitung für Android und iOS. HTTP bleibt unabhängig davon
zusätzlich aktiv. Nach dem Aktivieren von HTTPS muss jedes Gerät sich einmal
neu koppeln, weil sich die Adresse (Origin) der Seite ändert.

Trotz Kopplungspflicht gilt: Verwende YFRemote nur in einem vertrauenswürdigen
privaten Netzwerk und gib Port `5050` (beziehungsweise `5443` bei aktiviertem
HTTPS) nicht im Router für das Internet frei. Für den Zugriff von unterwegs eignet sich
ein privates VPN wie [Tailscale](https://tailscale.com).

---

Siehe auch: [Fehlerbehebung](Fehlerbehebung), [Entwicklung](Entwicklung).
