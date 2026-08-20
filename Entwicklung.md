YFRemote besteht aus zwei öffentlichen Repositories:

- [`YFRemote.Client`](https://github.com/YannikFroehlich/YFRemote.Client): Angular-Oberfläche
- [`YFRemote.Server`](https://github.com/YannikFroehlich/YFRemote.Server): .NET-Server, Tray-App, Installer und Updates

### Entwicklungsumgebung

- Node.js 24 und npm
- .NET SDK 10
- Windows für Tray-App und Eingabesimulation

Server starten:

```powershell
dotnet restore
dotnet run
```

Der Entwicklungsstart verwendet ebenfalls das Tray. Velopack-Updates sind dabei
deaktiviert, weil sie nur aus einer installierten Version angewendet werden können.

Client testen und bauen:

```powershell
cd ..\..\client\YFRemote.Client
npm ci
npm test -- --watch=false
npm run build
```

Client in den Server integrieren und Windows-Build erstellen:

```powershell
cd ..\..\server\YFRemote.Server
New-Item -ItemType Directory -Path wwwroot -Force | Out-Null
Copy-Item ..\..\client\YFRemote.Client\dist\YFRemote.Client\browser\* wwwroot -Recurse -Force
dotnet publish -c Release -r win-x64 --self-contained true -o publish
```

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

### Endpunkte

```text
GET http://localhost:5050/health
ws://localhost:5050/ws
```

Beispielaktionen:

```json
{"type":"key","keys":["ENTER"]}
{"type":"hotkey","keys":["CTRL","TAB"]}
{"type":"mouseMove","deltaX":50,"deltaY":0}
{"type":"mouseClick","button":"left"}
{"type":"mouseScroll","delta":-120}
```

Die Tastatur- und Mausaktionen werden über `SendInput` aus `user32.dll` an die
interaktive Windows-Sitzung gesendet. Windows kann Eingaben in höher privilegierte
Programme blockieren, wenn YFRemote selbst nicht mit denselben Rechten läuft.

---

Siehe auch: [Release-Prozess](Release-Prozess), [Sicherheit](Sicherheit).
