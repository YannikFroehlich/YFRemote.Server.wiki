Direkte Pushes auf `develop` oder `main` sind nicht vorgesehen: Jede Änderung
geht über einen Feature-Branch zunächst per Pull Request nach `develop` und von
dort über einen weiteren Pull Request nach `main`. Vor dem Merge nach `main`
außerdem einen Eintrag unter `[Unreleased]` in
[`CHANGELOG.md`](https://github.com/YannikFroehlich/YFRemote.Server/blob/main/CHANGELOG.md)
ergänzen — der Release-Workflow übernimmt diesen Abschnitt unverändert in die
GitHub-Release-Notes. Nach dem Release benennt ein automatischer Pull Request nach
`develop` den Abschnitt in `## [X.Y.Z] - Datum` um und legt einen neuen, leeren an.

Ein Merge nach `main` löst automatisch ein Release aus: der Workflow
`Auto Tag YFRemote` ermittelt aus den Commit-Messages (Conventional Commits,
z. B. `fix:`, `feat:`, `feat!:`) die nächste sinnvolle Version und stößt darüber
direkt den Release-Workflow an. Es ist also kein manuelles Taggen mehr nötig.

Der Release-Workflow testet und baut den Client aus `client/`, integriert ihn in
den Server und veröffentlicht EXE, MSI sowie Velopack-Voll- und Delta-Pakete für
Windows, die signierte Android-APK sowie AppImages und Velopack-Pakete für Linux
(`x86_64`/`arm64`, Beta-Kanal, siehe unten). Client und Server stammen dabei
immer aus demselben Commit. Reine Client-Änderungen brauchen keinen Sonderweg:
sie lösen wie jede andere Änderung automatisch ein Release aus.

Soll ein Merge ausnahmsweise kein Release erzeugen — etwa bei reinen
Doku-Änderungen —, genügt `[skip release]` in der Merge-Commit-Message. `main`
und `develop` sind außerdem durch den Pflicht-Check `build-and-test` geschützt,
ein Merge läuft also über einen Pull Request mit grüner CI.

Alternativ funktioniert weiterhin ein manuell gepushter Tag als Fallback:

```powershell
git tag -a v1.0.3 -m "YFRemote v1.0.3"
git push origin v1.0.3
```

### Typische Release-Artefakte

- `YFRemote-win-Setup-X.Y.Z.exe`
- `YFRemote-win-X.Y.Z.msi` (Installationsassistent mit wählbarem Zielordner)
- `YFRemote-Android-vX.Y.Z.apk`
- `YFRemote-X.Y.Z-full.nupkg`
- `YFRemote-X.Y.Z-delta.nupkg`, sofern ein vorheriges Release existiert
- `RELEASES`
- `releases.win.json`
- `release-manifest.json` (Version plus Commit-SHA, aus dem released wurde)

Zusätzlich für Linux (Beta-Kanäle `linux-x64-beta`/`linux-arm64-beta`, siehe
[Installation](Installation)):

- `YFRemote-linux-x64-beta.AppImage` / `YFRemote-linux-arm64-beta.AppImage`
- `YFRemote-X.Y.Z-linux-x64-beta-full.nupkg` / `-delta.nupkg` (ebenso für
  `arm64`)
- `releases.linux-x64-beta.json` / `releases.linux-arm64-beta.json`

Diese Kanäle sind von den Windows-Paketen getrennt: Ein bereits installiertes
Windows-YFRemote sieht sie nicht und aktualisiert sich weiterhin nur über
`releases.win.json`.

Ein bereits veröffentlichter Versions-Tag wird nie wiederverwendet, verschoben
oder überschrieben. Ändert sich ein Release nachträglich, wird stattdessen die
semantische Version erhöht und ein neuer Tag erstellt.

Weitere verbindliche Projekt- und Release-Hinweise stehen in
[`AGENTS.md`](https://github.com/YannikFroehlich/YFRemote.Server/blob/main/AGENTS.md)
im Server-Repository.

---

Siehe auch: [Entwicklung](Entwicklung).
