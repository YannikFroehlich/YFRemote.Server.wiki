YFRemote verlangt vor jeder Fernsteuerung eine einmalige Kopplung über eine PIN.
Die aktuelle PIN steht im Tray-Menü (Windows) beziehungsweise beim Start auf der
Konsole bzw. unter `journalctl --user -u yfremote` (Linux, siehe
[Installation](Installation)) und lässt sich dort jederzeit neu erzeugen. Ein
QR-Code öffnet die Geräteadresse direkt auf dem Smartphone und kann die PIN
optional im URL-Fragment vorausfüllen, ohne sie an den HTTP-Server zu
übertragen. Nach einer erfolgreichen Kopplung wird automatisch eine neue PIN
erzeugt, und ein Gerät erhält sein dauerhaftes Token erst, nachdem die Kopplung
sicher gespeichert wurde. Gekoppelte Geräte lassen sich im Tray-Menü einsehen
und einzeln entfernen; im Client kann sich das aktuelle Gerät unter
Einstellungen mit „Dieses Gerät entkoppeln“ auch selbst serverseitig abmelden.
Falsche PINs werden pro IP-Adresse begrenzt (5 Versuche, danach 60 Sekunden
Sperre).

Optional lässt sich HTTPS aktivieren (`Https:Enabled` in `appsettings.json`,
Port 5443). Der Server stellt dafür einmalig eine eigene, lokale
Zertifizierungsstelle aus und signiert damit ein Zertifikat für alle lokalen
IPv4-Adressen. Das Tray-Menü zeigt dazu „Zertifikat installieren...“ mit einem
QR-Code und einer Anleitung für Android und iOS. HTTP bleibt unabhängig davon
zusätzlich aktiv. Nach dem Aktivieren von HTTPS muss jedes Gerät sich einmal
neu koppeln, weil sich die Adresse (Origin) der Seite ändert.

Trotz Kopplungspflicht gilt: Verwende YFRemote nur in einem vertrauenswürdigen
privaten Netzwerk und gib Port `5050` (beziehungsweise `5443` bei aktiviertem
HTTPS) nicht im Router für das Internet frei.

---

Siehe auch: [Fehlerbehebung](Fehlerbehebung), [Entwicklung](Entwicklung).
