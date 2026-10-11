[Українська](API-UO-ProxyPort) · [Русский](RU-API-UO-ProxyPort) · [English](EN-API-UO-ProxyPort) · [Deutsch](DE-API-UO-ProxyPort) · [Français](FR-API-UO-ProxyPort) · [Italiano](IT-API-UO-ProxyPort) · [Español](ES-API-UO-ProxyPort) · [繁體中文](ZH-TW-API-UO-ProxyPort) · [日本語](JA-API-UO-ProxyPort) · [한국어](KO-API-UO-ProxyPort)

# UO.ProxyPort

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.ProxyPort();
```

Liest den Proxy-Port des aktuellen Profils, um das Adresse/Port-Paar zu überprüfen.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int: konfigurierter Proxy-Port in 1..65535; 0 für direkte Verbindung. Dies ist kein Gameserver-Port.

## Verhalten

- Es gibt keine Parameter. Liest die Einstellungen des Besitzers dieser Sitzung, auch ohne Verbindung. Aktiviert oder deaktiviert den Proxy nicht, greift nicht darauf zu, stellt keine erneute Verbindung her und gibt das Passwort nicht preis. Ein regulärer Full ohne verwalteten Proxy gibt direkte Verbindungswerte zurück. Um Verbindungsänderungen zu übernehmen, ändern Sie das Profil und starten Sie die Sitzung neu. Das Profil wird sowohl für die Anmeldung als auch für die Spieleverbindung verwendet.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. UO.ProxyPort – 1 – direktes Skript

**Parameter und Ablauf:**

- Main gibt die aktuelle Einstellung zurück. Für Proxy.example.invalid:1080 lautet die Adresse „proxy.example.invalid“, Port 1080, UseProxy == 1. Für Direktverbindung jeweils „“, 0, 0. Die Beispieldomäne ist ein Stub, kein funktionierender Proxy.

```csharp
return UO.ProxyPort();
```

### 2. UO.ProxyPort — 2 — Skriptfunktion

**Parameter und Ablauf:**

- RouteLabel erstellt die Signatur der konfigurierten Route: Adresse:Port oder „direkt“ für eine direkte Verbindung. Login und Passwort sind nicht lesbar.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.ProxyPort – 3 – Szenarioklasse

**Parameter und Ablauf:**

- RequireRoute erhält die Adresse = „proxy.example.invalid“, Port = 1080. Überprüft alle drei Einstellungen bis UO.Connect. Eine Nichtübereinstimmung ergibt 0 ohne Verbindung. Das Match bittet um eine Verbindung und gibt 1; Dies ist eine Anfrage, keine Bestätigung der Teilnahme am Spiel. Ersetzen Sie beide Stecker. UO.Connected separat prüfen.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
