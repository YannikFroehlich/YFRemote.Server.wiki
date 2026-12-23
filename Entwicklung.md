YFRemote liegt vollständig im Repository
[`YFRemote.Server`](https://github.com/YannikFroehlich/YFRemote.Server):

- `client/`: Angular-Oberfläche
- `android/`: Android-App (Kotlin, Ktor)
- Repository-Wurzel: .NET-Server, Tray-App, Installer und Updates

Alle folgenden Befehle gehen von der Repository-Wurzel aus.

### Entwicklungsumgebung

- Node.js 24 und npm
- .NET SDK 10
- Windows für Tray-App und Windows-Eingabesimulation (für Linux siehe unten)

Server starten:

```powershell
dotnet restore
dotnet run
```

Der Entwicklungsstart verwendet ebenfalls das Tray. Velopack-Updates sind dabei
deaktiviert, weil sie nur aus einer installierten Version angewendet werden können.

Client testen und bauen:

```powershell
cd client
npm ci
npm test -- --watch=false
npm run build
```

Client in den Server integrieren und Windows-Build erstellen:

```powershell
cd ..
New-Item -ItemType Directory -Path wwwroot -Force | Out-Null
Copy-Item client\dist\YFRemote.Client\browser\* wwwroot -Recurse -Force
dotnet publish -c Release -r win-x64 --self-contained true -o publish
```

`wwwroot` ist gitignored und enthält nur den kopierten Client-Build; `dotnet build`
baut den Client nicht mit.

Die Standardbindung steht in `appsettings.json`:

```json
{
  "Server": {
    "Host": "0.0.0.0",
    "Port": 5050
  }
}
```

Ein anderer Port kann beim Entwicklungsstart so gesetzt werden:

```powershell
dotnet run -- Server:Port=5060
```

HTTPS lässt sich für einen Testlauf ebenso zuschalten (siehe
[Sicherheit](Sicherheit)):

```powershell
dotnet run -- Https:Enabled=true
```

### Linux

Der Server ist auf `net10.0-windows` und `net10.0` multi-targeted, sodass sich
Build, Test und Publish auch für Linux portabel prüfen lassen, ohne den
Windows-Build zu verändern:

```powershell
dotnet build --configuration Release
dotnet test tests\YFRemote.Server.Tests\YFRemote.Server.Tests.csproj --configuration Release
dotnet publish -c Release -f net10.0 -r linux-arm64 --self-contained true -o publish-linux
```

Details zum `uinput`-Eingabepfad, den vom Windows-Code ausgeschlossenen
Dateien und zum aktuellen Verifikationsstand stehen in
[`AGENTS.md`](https://github.com/YannikFroehlich/YFRemote.Server/blob/main/AGENTS.md)
unter „Linux support“.

### Endpunkte

```text
GET http://localhost:5050/health
GET http://localhost:5050/ca.crt   (nur wenn Https:Enabled=true)
ws://localhost:5050/ws
```

Alle Endpunkte mit Rechten, Grenzen und Statuscodes stehen in
[`docs/ARCHITECTURE.md`](https://github.com/YannikFroehlich/YFRemote.Server/blob/main/docs/ARCHITECTURE.md#endpoints).

Beispielaktionen:

```json
{"type":"key","keys":["ENTER"]}
{"type":"hotkey","keys":["CTRL","TAB"]}
{"type":"mouseMove","deltaX":50,"deltaY":0}
{"type":"mouseClick","button":"left"}
{"type":"mouseScroll","delta":-120}
{"type":"shutdown"}
```

Die Tastatur- und Mausaktionen werden auf Windows über `SendInput` aus
`user32.dll` an die interaktive Sitzung gesendet, auf Linux über ein
virtuelles Eingabegerät via `/dev/uinput`. Windows kann Eingaben in höher
privilegierte Programme blockieren, wenn YFRemote selbst nicht mit denselben
Rechten läuft.

---

Siehe auch: [Release-Prozess](Release-Prozess), [Sicherheit](Sicherheit).
