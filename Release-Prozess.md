Ein Merge nach `main` löst automatisch ein Release aus: der Workflow
`Auto Tag YFRemote` ermittelt aus den Commit-Messages (Conventional Commits,
z. B. `fix:`, `feat:`, `feat!:`) die nächste sinnvolle Version und stößt darüber
direkt den Release-Workflow an. Es ist also kein manuelles Taggen mehr nötig.

Der Release-Workflow testet und baut den Client aus `client/`, integriert ihn in
den Server und veröffentlicht EXE, MSI, portable ZIP-Datei sowie Velopack-Voll-
und Delta-Pakete. Client und Server stammen dabei immer aus demselben Commit.
Reine Client-Änderungen brauchen keinen Sonderweg: sie lösen wie jede andere
Änderung automatisch ein Release aus.

Soll ein Merge ausnahmsweise kein Release erzeugen — etwa bei reinen
Doku-Änderungen —, genügt `[skip release]` in der Merge-Commit-Message. `main` ist
außerdem durch den Pflicht-Check `build-and-test` geschützt, ein Merge läuft also
über einen Pull Request mit grüner CI.

Alternativ funktioniert weiterhin ein manuell gepushter Tag als Fallback:

```powershell
git tag -a v1.0.3 -m "YFRemote v1.0.3"
git push origin v1.0.3
```

### Typische Release-Artefakte

- `YFRemote-win-Setup.exe`
- `YFRemote-win.msi` (Installationsassistent mit wählbarem Zielordner)
- `YFRemote-win-Portable.zip`
- `YFRemote-X.Y.Z-full.nupkg`
- `YFRemote-X.Y.Z-delta.nupkg`, sofern ein vorheriges Release existiert
- `RELEASES`
- `releases.win.json`

Ein bereits veröffentlichter Versions-Tag wird nie wiederverwendet, verschoben
oder überschrieben. Ändert sich ein Release nachträglich, wird stattdessen die
semantische Version erhöht und ein neuer Tag erstellt.

Weitere verbindliche Projekt- und Release-Hinweise stehen in
[`AGENTS.md`](https://github.com/YannikFroehlich/YFRemote.Server/blob/main/AGENTS.md)
im Server-Repository.

---

Siehe auch: [Entwicklung](Entwicklung).
