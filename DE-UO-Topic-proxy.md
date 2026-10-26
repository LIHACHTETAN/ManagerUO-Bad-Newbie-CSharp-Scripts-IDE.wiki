[Українська](UO-Topic-proxy) · [Русский](RU-UO-Topic-proxy) · [English](EN-UO-Topic-proxy) · [Deutsch](DE-UO-Topic-proxy) · [Français](FR-UO-Topic-proxy) · [Italiano](IT-UO-Topic-proxy) · [Español](ES-UO-Topic-proxy) · [繁體中文](ZH-TW-UO-Topic-proxy) · [日本語](JA-UO-Topic-proxy) · [한국어](KO-UO-Topic-proxy)

# Proxy

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Kompatible Namen API für Proxys. Das bloße Vorhandensein eines Namens im Register beweist noch nicht die Berechtigung für den Transport: Die tatsächlichen Einschränkungen sind in jeder Karte angegeben.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| UseProxy | [UO.UseProxy](DE-UO-Topic-proxy#uouseproxy) |
| ProxyIP | [UO.ProxyIP](DE-UO-Topic-proxy#uoproxyip-1) |
| ProxyPort | [UO.ProxyPort](DE-UO-Topic-proxy#uoproxyport-1) |
| Authentication | [UO.UseProxy](DE-UO-Topic-proxy#uouseproxy) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Proxy-Konfiguration

[UO.UseProxy](DE-UO-Topic-proxy#uouseproxy) · [UO.ProxyIP](DE-UO-Topic-proxy#uoproxyip-1) · [UO.ProxyPort](DE-UO-Topic-proxy#uoproxyport-1)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.ProxyIP

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-proxy#uoproxyip-1)

```csharp
return UO.ProxyIP();
```

### UO.ProxyPort

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-proxy#uoproxyport-1)

```csharp
return UO.ProxyPort();
```

## Vollständige Befehlsreferenz

---

<a name="uo-proxyip"></a>
## UO.ProxyIP

[Українська](UO-Topic-proxy#uoproxyip-1) · [Русский](RU-UO-Topic-proxy#uoproxyip-1) · [English](EN-UO-Topic-proxy#uoproxyip-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyip-1) · [Français](FR-UO-Topic-proxy#uoproxyip-1) · [Italiano](IT-UO-Topic-proxy#uoproxyip-1) · [Español](ES-UO-Topic-proxy#uoproxyip-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyip-1) · [日本語](JA-UO-Topic-proxy#uoproxyip-1) · [한국어](KO-UO-Topic-proxy#uoproxyip-1)

<a name="uo-proxyip-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ProxyIP();
```

Liest die Proxy-Adresse des aktuellen Profils, um die ausgewählte Route vor der Verbindung zu überprüfen.

<a name="uo-proxyip-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-proxyip-rückgabewert"></a>
### Rückgabewert

string: Der angegebene IP oder DNS ist der Proxy-Name. Eine leere Zeichenfolge für einen direkten Join. DNS-Name wird hier nicht in IP umgewandelt; Dies ist nicht die Adresse des Spieleservers.

<a name="uo-proxyip-verhalten"></a>
### Verhalten

- Es gibt keine Parameter. Liest die Einstellungen des Besitzers dieser Sitzung, auch ohne Verbindung. Aktiviert oder deaktiviert den Proxy nicht, greift nicht darauf zu, stellt keine erneute Verbindung her und gibt das Passwort nicht preis. Ein regulärer Full ohne verwalteten Proxy gibt direkte Verbindungswerte zurück. Um Verbindungsänderungen zu übernehmen, ändern Sie das Profil und starten Sie die Sitzung neu. Das Profil wird sowohl für die Anmeldung als auch für die Spieleverbindung verwendet.

<a name="uo-proxyip-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-proxyip-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ProxyIP();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyip-1-uoproxyip--1--direktes-skript"></a>
#### 1. UO.ProxyIP – 1 – direktes Skript

**Parameter und Ablauf:**

- Main gibt die aktuelle Einstellung zurück. Für Proxy.example.invalid:1080 lautet die Adresse „proxy.example.invalid“, Port 1080, UseProxy == 1. Für Direktverbindung jeweils „“, 0, 0. Die Beispieldomäne ist ein Stub, kein funktionierender Proxy.

```csharp
return UO.ProxyIP();
```

<a name="uo-proxyip-2-uoproxyip--2--skriptfunktion"></a>
#### 2. UO.ProxyIP — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Das Array enthält zwei aufgelöste Adressen mit einer genauen Übereinstimmung. Die Schleife vergleicht den konfigurierten Namen nur, wenn UseProxy == 1 und gibt 1 zurück, wenn eine Übereinstimmung vorliegt, andernfalls 0. Ersetzen Sie die Namen durch Ihre eigenen. Dies ist eine Konfigurationsprüfung, nicht die Authentizität des Remote-Proxys.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
    allowed[0] = "proxy.example.invalid";
    allowed[1] = "127.0.0.1";
    if (Truth(UO.UseProxy()))
    {
        var index = 0;
        while (Truth(index < ArrayLength(allowed)))
        {
            if (Truth(UO.ProxyIP() == allowed[index]))
            {
                return 1;
            }

            index = index + 1;
        }
    }

    return 0;
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-proxyip-3-uoproxyip--3--szenarioklasse"></a>
#### 3. UO.ProxyIP – 3 – Szenarioklasse

**Parameter und Ablauf:**

- RequireRoute erhält die Adresse = „proxy.example.invalid“, Port = 1080. Überprüft alle drei Einstellungen bis UO.Connect. Eine Nichtübereinstimmung ergibt 0 ohne Verbindung. Das Match bittet um eine Verbindung und gibt 1; Dies ist eine Anfrage, keine Bestätigung der Teilnahme am Spiel. Ersetzen Sie beide Stecker. UO.Connected separat prüfen.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-proxyip-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-proxyip-uoproxyip--uoproxyip"></a>
#### `UO.ProxyIP()` — `UO.ProxyIP()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-553e956dc1c03feb).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "proxyip": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-proxyport"></a>
## UO.ProxyPort

[Українська](UO-Topic-proxy#uoproxyport-1) · [Русский](RU-UO-Topic-proxy#uoproxyport-1) · [English](EN-UO-Topic-proxy#uoproxyport-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyport-1) · [Français](FR-UO-Topic-proxy#uoproxyport-1) · [Italiano](IT-UO-Topic-proxy#uoproxyport-1) · [Español](ES-UO-Topic-proxy#uoproxyport-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyport-1) · [日本語](JA-UO-Topic-proxy#uoproxyport-1) · [한국어](KO-UO-Topic-proxy#uoproxyport-1)

<a name="uo-proxyport-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ProxyPort();
```

Liest den Proxy-Port des aktuellen Profils, um das Adresse/Port-Paar zu überprüfen.

<a name="uo-proxyport-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-proxyport-rückgabewert"></a>
### Rückgabewert

int: konfigurierter Proxy-Port in 1..65535; 0 für direkte Verbindung. Dies ist kein Gameserver-Port.

<a name="uo-proxyport-verhalten"></a>
### Verhalten

- Es gibt keine Parameter. Liest die Einstellungen des Besitzers dieser Sitzung, auch ohne Verbindung. Aktiviert oder deaktiviert den Proxy nicht, greift nicht darauf zu, stellt keine erneute Verbindung her und gibt das Passwort nicht preis. Ein regulärer Full ohne verwalteten Proxy gibt direkte Verbindungswerte zurück. Um Verbindungsänderungen zu übernehmen, ändern Sie das Profil und starten Sie die Sitzung neu. Das Profil wird sowohl für die Anmeldung als auch für die Spieleverbindung verwendet.

<a name="uo-proxyport-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-proxyport-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ProxyPort();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyport-1-uoproxyport--1--direktes-skript"></a>
#### 1. UO.ProxyPort – 1 – direktes Skript

**Parameter und Ablauf:**

- Main gibt die aktuelle Einstellung zurück. Für Proxy.example.invalid:1080 lautet die Adresse „proxy.example.invalid“, Port 1080, UseProxy == 1. Für Direktverbindung jeweils „“, 0, 0. Die Beispieldomäne ist ein Stub, kein funktionierender Proxy.

```csharp
return UO.ProxyPort();
```

<a name="uo-proxyport-2-uoproxyport--2--skriptfunktion"></a>
#### 2. UO.ProxyPort — 2 — Skriptfunktion

**Parameter und Ablauf:**

- RouteLabel erstellt die Signatur der konfigurierten Route: Adresse:Port oder „direkt“ für eine direkte Verbindung. Login und Passwort sind nicht lesbar.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-proxyport-3-uoproxyport--3--szenarioklasse"></a>
#### 3. UO.ProxyPort – 3 – Szenarioklasse

**Parameter und Ablauf:**

- RequireRoute erhält die Adresse = „proxy.example.invalid“, Port = 1080. Überprüft alle drei Einstellungen bis UO.Connect. Eine Nichtübereinstimmung ergibt 0 ohne Verbindung. Das Match bittet um eine Verbindung und gibt 1; Dies ist eine Anfrage, keine Bestätigung der Teilnahme am Spiel. Ersetzen Sie beide Stecker. UO.Connected separat prüfen.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-proxyport-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-proxyport-uoproxyport--uoproxyport"></a>
#### `UO.ProxyPort()` — `UO.ProxyPort()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-9bb9af5afb96e1a3).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "proxyport": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useproxy"></a>
## UO.UseProxy

[Українська](UO-Topic-proxy#uouseproxy) · [Русский](RU-UO-Topic-proxy#uouseproxy) · [English](EN-UO-Topic-proxy#uouseproxy) · [Deutsch](DE-UO-Topic-proxy#uouseproxy) · [Français](FR-UO-Topic-proxy#uouseproxy) · [Italiano](IT-UO-Topic-proxy#uouseproxy) · [Español](ES-UO-Topic-proxy#uouseproxy) · [繁體中文](ZH-TW-UO-Topic-proxy#uouseproxy) · [日本語](JA-UO-Topic-proxy#uouseproxy) · [한국어](KO-UO-Topic-proxy#uouseproxy)

<a name="uo-useproxy-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.UseProxy();
```

Überprüft, ob diese Sitzung für die Verbindung über einen Proxy konfiguriert ist.

<a name="uo-useproxy-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-useproxy-rückgabewert"></a>
### Rückgabewert

int 1 (true) wenn Proxy konfiguriert ist, andernfalls 0 (false). Überprüfen Sie in C#, ob (Ergebnis != 0) oder ob (Ergebnis == 1); Das Ergebnis ist vom Typ int, daher sind if (Ergebnis) und ein Vergleich mit true nicht zulässig. Das Gerät bestätigt weder die Proxy-Verfügbarkeit noch die erfolgreiche Autorisierung.

<a name="uo-useproxy-verhalten"></a>
### Verhalten

- Es gibt keine Parameter. Liest die Einstellungen des Besitzers dieser Sitzung, auch ohne Verbindung. Aktiviert oder deaktiviert den Proxy nicht, greift nicht darauf zu, stellt keine erneute Verbindung her und gibt das Passwort nicht preis. Ein regulärer Full ohne verwalteten Proxy gibt direkte Verbindungswerte zurück. Um Verbindungsänderungen zu übernehmen, ändern Sie das Profil und starten Sie die Sitzung neu. Das Profil wird sowohl für die Anmeldung als auch für die Spieleverbindung verwendet.

<a name="uo-useproxy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-useproxy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-useproxy-1-uouseproxy--1--direktes-skript"></a>
#### 1. UO.UseProxy – 1 – direktes Skript

**Parameter und Ablauf:**

- Main gibt die aktuelle Einstellung zurück. Für Proxy.example.invalid:1080 lautet die Adresse „proxy.example.invalid“, Port 1080, UseProxy == 1. Für Direktverbindung jeweils „“, 0, 0. Die Beispieldomäne ist ein Stub, kein funktionierender Proxy.

```csharp
return UO.UseProxy();
```

<a name="uo-useproxy-2-uouseproxy--2--skriptfunktion"></a>
#### 2. UO.UseProxy — 2 — Skriptfunktion

**Parameter und Ablauf:**

- RouteLabel erstellt die Signatur der konfigurierten Route: Adresse:Port oder „direkt“ für eine direkte Verbindung. Login und Passwort sind nicht lesbar.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-useproxy-3-uouseproxy--3--szenarioklasse"></a>
#### 3. UO.UseProxy – 3 – Szenarioklasse

**Parameter und Ablauf:**

- RequireRoute erhält die Adresse = „proxy.example.invalid“, Port = 1080. Überprüft alle drei Einstellungen bis UO.Connect. Eine Nichtübereinstimmung ergibt 0 ohne Verbindung. Das Match bittet um eine Verbindung und gibt 1; Dies ist eine Anfrage, keine Bestätigung der Teilnahme am Spiel. Ersetzen Sie beide Stecker. UO.Connected separat prüfen.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useproxy-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-d6e629239f63f115).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
