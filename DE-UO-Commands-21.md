# UO-Befehle 21

<a name="entry-api-uo-print"></a>

[Українська](UO-Commands-25#entry-api-uo-print) · [Русский](RU-UO-Commands-25#entry-api-uo-print) · [English](EN-UO-Commands-19#entry-api-uo-print) · [Deutsch](DE-UO-Commands-21#entry-api-uo-print) · [Français](FR-UO-Commands-21#entry-api-uo-print) · [Italiano](IT-UO-Commands-20#entry-api-uo-print) · [Español](ES-UO-Commands-20#entry-api-uo-print) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-print) · [日本語](JA-UO-Commands-22#entry-api-uo-print) · [한국어](KO-UO-Commands-21#entry-api-uo-print)

<a name="entry-api-uo-print-uoprint"></a>
## UO.Print

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-print-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Print(object? msg);
void UO.Print(object? msg, object? color);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="entry-api-uo-print-parameter"></a>
### Parameter

- `color` - UO hue, nicht RGB. Zahl oder Hexadezimalzeichenfolge; Die Brücke verwendet die niedrigen 16-Bits. Nicht zu verwechseln mit graphic/type. 0x0044 ist im Beispiel das ausgewählte hue. Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.

<a name="entry-api-uo-print-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-print-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-print-beispiel-csx"></a>
### Beispiel .csx

```csharp
UO.Print("C# script started");
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

<a name="entry-api-uo-print-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-print-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.Print("Hello from C#");
```

<a name="entry-api-uo-print-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

<a name="entry-api-uo-print-2-überlastungswarnung--skriptfunktion"></a>
#### 2. Überlastungswarnung – Skriptfunktion

**Parameter und Ablauf:**

- Das Gewicht und das Maximum des Zeichens werden gelesen. Ein Null-/unbekanntes Maximum gilt nicht als Überlastung. Wenn Gewicht >= Maximum, wird eine Zeile gedruckt und Main endet; Gegenstände werden nicht weggeworfen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Print("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum), 0x0044);
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-print-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
#### 3. Nur Gewichtungsänderungen melden – Skriptklasse

**Parameter und Ablauf:**

- Main merkt sich das Gewicht, wartet 1000 Millisekunden und ruft das vollständig deklarierte ReportWeight auf. Der Assistent druckt nur, wenn sich das Gewicht geändert hat, und gibt das neue Gewicht für die nächste Überprüfung zurück. Es erzeugt selbst keine Endlosschleife.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Print("Weight changed: " + Convert.ToString(current), 0x0044);
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-print-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-print-uoprintmsg--uoprintany"></a>
#### `UO.Print(msg)` — `UO.Print(Any)`

**Parameter:** `msg` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](DE-Runtime-Helpers-4#helper-4c2c34ebac4ab5a7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a name="entry-api-uo-print-uoprintmsg-color--uoprintanyany"></a>
#### `UO.Print(msg, color)` — `UO.Print(Any,Any)`

**Parameter:** `msg` (Any), `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](DE-Runtime-Helpers-5#helper-53434bcf4a88ec2d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-privategettile"></a>

[Українська](UO-Commands-25#entry-api-uo-privategettile) · [Русский](RU-UO-Commands-25#entry-api-uo-privategettile) · [English](EN-UO-Commands-19#entry-api-uo-privategettile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-privategettile) · [Français](FR-UO-Commands-21#entry-api-uo-privategettile) · [Italiano](IT-UO-Commands-20#entry-api-uo-privategettile) · [Español](ES-UO-Commands-20#entry-api-uo-privategettile) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-privategettile) · [日本語](JA-UO-Commands-22#entry-api-uo-privategettile) · [한국어](KO-UO-Commands-21#entry-api-uo-privategettile)

<a name="entry-api-uo-privategettile-uoprivategettile"></a>
## UO.PrivateGetTile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-privategettile-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.PrivateGetTile(object? x, object? y, object? unknown, object? minTile, object? maxTile);
```

Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.

<a name="entry-api-uo-privategettile-parameter"></a>
### Parameter

- `x` — int Weltkoordinaten der aktuellen Karte.
- `y` — int Weltkoordinaten der aktuellen Karte.
- `unknown` – Der Legacy-Parameter int bleibt in der Syntax erhalten, wird aber von der Bridge nicht verwendet.
- `minTile` - int inklusive Grenzen graphic. Die Reihenfolge ändert sich nicht automatisch; minTile>maxTile stimmt nicht überein.
- `maxTile` - int inklusive Grenzen graphic. Die Reihenfolge ändert sich nicht automatisch; minTile>maxTile stimmt nicht überein.

<a name="entry-api-uo-privategettile-rückgabewert"></a>
### Rückgabewert

string „0xXXXX“ des ersten passenden graphic; „0x0000“ – kein Treffer oder Karte nicht geladen. Auch das reale graphic=0 hat diese Darstellung.

<a name="entry-api-uo-privategettile-verhalten"></a>
### Verhalten

- PrivateGetTile durchläuft die TNext-Kette aller Zellobjekte in Kartenreihenfolge und vergleicht graphic>=minTile && graphic<=maxTile. Nur „Statisch“ filtert nicht und berücksichtigt nicht hue/Höhe.
- Keine Pathfinder-/Server-Anfrage. Für präzise strukturierte Geometrie verwenden Sie GetWorldCell/ReadStaticsXY. Der Wächter einer fehlenden Karte gibt den vorherigen No-Match-Wächter zurück.

<a name="entry-api-uo-privategettile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-privategettile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
UO.Print("PrivateGetTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-privategettile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

<a name="entry-api-uo-privategettile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PrivateGetTile durchläuft die TNext-Kette aller Zellobjekte in Kartenreihenfolge und vergleicht graphic>=minTile && graphic<=maxTile. Nur „Statisch“ filtert nicht und berücksichtigt nicht hue/Höhe.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

<a name="entry-api-uo-privategettile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Keine Pathfinder-/Server-Anfrage. Für präzise strukturierte Geometrie verwenden Sie GetWorldCell/ReadStaticsXY. Der Wächter einer fehlenden Karte gibt den vorherigen No-Match-Wächter zurück.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-privategettile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-privategettile-uoprivategettilex-y-unknown-mintile-maxtile--uoprivategettileintegerintegerintegerintegerinteger"></a>
#### `UO.PrivateGetTile(x, y, unknown, minTile, maxTile)` — `UO.PrivateGetTile(Integer,Integer,Integer,Integer,Integer)`

**Parameter:** `x` (Integer), `y` (Integer), `unknown` (Integer), `minTile` (Integer), `maxTile` (Integer)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`](DE-Runtime-Helpers-5#helper-570ab35c8ec26b8b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile`](DE-Runtime-Helpers-F#helper-f125a59b04870f35): `bridge.PrivateGetTile(x, y, unknown, minTile, maxTile)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)

            => bridge.PrivateGetTile(x, y, unknown, minTile, maxTile);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-proxyip"></a>

[Українська](UO-Commands-25#entry-api-uo-proxyip) · [Русский](RU-UO-Commands-25#entry-api-uo-proxyip) · [English](EN-UO-Commands-19#entry-api-uo-proxyip) · [Deutsch](DE-UO-Commands-21#entry-api-uo-proxyip) · [Français](FR-UO-Commands-21#entry-api-uo-proxyip) · [Italiano](IT-UO-Commands-20#entry-api-uo-proxyip) · [Español](ES-UO-Commands-20#entry-api-uo-proxyip) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-proxyip) · [日本語](JA-UO-Commands-22#entry-api-uo-proxyip) · [한국어](KO-UO-Commands-21#entry-api-uo-proxyip)

<a name="entry-api-uo-proxyip-uoproxyip"></a>
## UO.ProxyIP

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-proxyip-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ProxyIP();
```

Liest die Proxy-Adresse des aktuellen Profils, um die ausgewählte Route vor der Verbindung zu überprüfen.

<a name="entry-api-uo-proxyip-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-proxyip-rückgabewert"></a>
### Rückgabewert

string: Der angegebene IP oder DNS ist der Proxy-Name. Eine leere Zeichenfolge für einen direkten Join. DNS-Name wird hier nicht in IP umgewandelt; Dies ist nicht die Adresse des Spieleservers.

<a name="entry-api-uo-proxyip-verhalten"></a>
### Verhalten

- Es gibt keine Parameter. Liest die Einstellungen des Besitzers dieser Sitzung, auch ohne Verbindung. Aktiviert oder deaktiviert den Proxy nicht, greift nicht darauf zu, stellt keine erneute Verbindung her und gibt das Passwort nicht preis. Ein regulärer Full ohne verwalteten Proxy gibt direkte Verbindungswerte zurück. Um Verbindungsänderungen zu übernehmen, ändern Sie das Profil und starten Sie die Sitzung neu. Das Profil wird sowohl für die Anmeldung als auch für die Spieleverbindung verwendet.

<a name="entry-api-uo-proxyip-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-proxyip-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ProxyIP();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-proxyip-1-uoproxyip--1--direktes-skript"></a>
#### 1. UO.ProxyIP – 1 – direktes Skript

**Parameter und Ablauf:**

- Main gibt die aktuelle Einstellung zurück. Für Proxy.example.invalid:1080 lautet die Adresse „proxy.example.invalid“, Port 1080, UseProxy == 1. Für Direktverbindung jeweils „“, 0, 0. Die Beispieldomäne ist ein Stub, kein funktionierender Proxy.

```csharp
return UO.ProxyIP();
```

<a name="entry-api-uo-proxyip-2-uoproxyip--2--skriptfunktion"></a>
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

<a name="entry-api-uo-proxyip-3-uoproxyip--3--szenarioklasse"></a>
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
<a name="entry-api-uo-proxyip-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-proxyip-uoproxyip--uoproxyip"></a>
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


<a name="entry-api-uo-proxyport"></a>

[Українська](UO-Commands-25#entry-api-uo-proxyport) · [Русский](RU-UO-Commands-25#entry-api-uo-proxyport) · [English](EN-UO-Commands-19#entry-api-uo-proxyport) · [Deutsch](DE-UO-Commands-21#entry-api-uo-proxyport) · [Français](FR-UO-Commands-21#entry-api-uo-proxyport) · [Italiano](IT-UO-Commands-20#entry-api-uo-proxyport) · [Español](ES-UO-Commands-20#entry-api-uo-proxyport) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-proxyport) · [日本語](JA-UO-Commands-23#entry-api-uo-proxyport) · [한국어](KO-UO-Commands-21#entry-api-uo-proxyport)

<a name="entry-api-uo-proxyport-uoproxyport"></a>
## UO.ProxyPort

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-proxyport-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ProxyPort();
```

Liest den Proxy-Port des aktuellen Profils, um das Adresse/Port-Paar zu überprüfen.

<a name="entry-api-uo-proxyport-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-proxyport-rückgabewert"></a>
### Rückgabewert

int: konfigurierter Proxy-Port in 1..65535; 0 für direkte Verbindung. Dies ist kein Gameserver-Port.

<a name="entry-api-uo-proxyport-verhalten"></a>
### Verhalten

- Es gibt keine Parameter. Liest die Einstellungen des Besitzers dieser Sitzung, auch ohne Verbindung. Aktiviert oder deaktiviert den Proxy nicht, greift nicht darauf zu, stellt keine erneute Verbindung her und gibt das Passwort nicht preis. Ein regulärer Full ohne verwalteten Proxy gibt direkte Verbindungswerte zurück. Um Verbindungsänderungen zu übernehmen, ändern Sie das Profil und starten Sie die Sitzung neu. Das Profil wird sowohl für die Anmeldung als auch für die Spieleverbindung verwendet.

<a name="entry-api-uo-proxyport-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-proxyport-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ProxyPort();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-proxyport-1-uoproxyport--1--direktes-skript"></a>
#### 1. UO.ProxyPort – 1 – direktes Skript

**Parameter und Ablauf:**

- Main gibt die aktuelle Einstellung zurück. Für Proxy.example.invalid:1080 lautet die Adresse „proxy.example.invalid“, Port 1080, UseProxy == 1. Für Direktverbindung jeweils „“, 0, 0. Die Beispieldomäne ist ein Stub, kein funktionierender Proxy.

```csharp
return UO.ProxyPort();
```

<a name="entry-api-uo-proxyport-2-uoproxyport--2--skriptfunktion"></a>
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

<a name="entry-api-uo-proxyport-3-uoproxyport--3--szenarioklasse"></a>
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
<a name="entry-api-uo-proxyport-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-proxyport-uoproxyport--uoproxyport"></a>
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


<a name="entry-api-uo-questrequest"></a>

[Українська](UO-Commands-25#entry-api-uo-questrequest) · [Русский](RU-UO-Commands-25#entry-api-uo-questrequest) · [English](EN-UO-Commands-19#entry-api-uo-questrequest) · [Deutsch](DE-UO-Commands-21#entry-api-uo-questrequest) · [Français](FR-UO-Commands-21#entry-api-uo-questrequest) · [Italiano](IT-UO-Commands-20#entry-api-uo-questrequest) · [Español](ES-UO-Commands-20#entry-api-uo-questrequest) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-questrequest) · [日本語](JA-UO-Commands-23#entry-api-uo-questrequest) · [한국어](KO-UO-Commands-21#entry-api-uo-questrequest)

<a name="entry-api-uo-questrequest-uoquestrequest"></a>
## UO.QuestRequest

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-questrequest-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.QuestRequest();
```

Fordert das Server-Task-Menü an.

<a name="entry-api-uo-questrequest-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-questrequest-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-questrequest-verhalten"></a>
### Verhalten

- QuestRequest übergibt GameActions.RequestQuestMenu(_world) an den Spielstream. Das Team liest oder erstellt keine Aufgaben.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="entry-api-uo-questrequest-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-questrequest-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.QuestRequest");
UO.QuestRequest();
```

<a name="entry-api-uo-questrequest-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert das Server-Task-Menü an.

```csharp
UO.QuestRequest();
```

<a name="entry-api-uo-questrequest-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- QuestRequest übergibt GameActions.RequestQuestMenu(_world) an den Spielstream. Das Team liest oder erstellt keine Aufgaben.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.QuestRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-questrequest-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.QuestRequest();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-questrequest-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-questrequest-uoquestrequest--uoquestrequest"></a>
#### `UO.QuestRequest()` — `UO.QuestRequest()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-ff20f15b59b31eb1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`](DE-Runtime-Helpers-D#helper-da6b3ab7c1fdb4cf): `bridge.QuestRequest()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "questrequest": bridge.QuestRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-rclick"></a>

[Українська](UO-Commands-25#entry-api-uo-rclick) · [Русский](RU-UO-Commands-25#entry-api-uo-rclick) · [English](EN-UO-Commands-19#entry-api-uo-rclick) · [Deutsch](DE-UO-Commands-21#entry-api-uo-rclick) · [Français](FR-UO-Commands-21#entry-api-uo-rclick) · [Italiano](IT-UO-Commands-20#entry-api-uo-rclick) · [Español](ES-UO-Commands-21#entry-api-uo-rclick) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-rclick) · [日本語](JA-UO-Commands-23#entry-api-uo-rclick) · [한국어](KO-UO-Commands-21#entry-api-uo-rclick)

<a name="entry-api-uo-rclick-uorclick"></a>
## UO.RClick

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-rclick-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RClick(object? x, object? y);
```

Synthetisiert einen einzelnen Mausklick: rechte Maustaste.

<a name="entry-api-uo-rclick-parameter"></a>
### Parameter

- `x` – int X in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.
- `y` – int Y in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.

<a name="entry-api-uo-rclick-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-rclick-verhalten"></a>
### Verhalten

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow und dann MouseButton einmal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.
- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

<a name="entry-api-uo-rclick-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-rclick-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RClick");
UO.RClick(100, 100);
```

<a name="entry-api-uo-rclick-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen einzelnen Mausklick: rechte Maustaste.

```csharp
UO.RClick(100, 100);
```

<a name="entry-api-uo-rclick-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow und dann MouseButton einmal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.RClick(x, y);
    return null;
}
```

<a name="entry-api-uo-rclick-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-rclick-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-rclick-uorclickx-y--uorclickintegerinteger"></a>
#### `UO.RClick(x, y)` — `UO.RClick(Integer,Integer)`

**Parameter:** `x` (Integer), `y` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RClick`](DE-Runtime-Helpers-E#helper-edca463230848e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`](DE-Runtime-Helpers-3#helper-37aafedad230a938): `bridge.RClick(x, y)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => bridge.RClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-rdblclick"></a>

[Українська](UO-Commands-25#entry-api-uo-rdblclick) · [Русский](RU-UO-Commands-25#entry-api-uo-rdblclick) · [English](EN-UO-Commands-19#entry-api-uo-rdblclick) · [Deutsch](DE-UO-Commands-21#entry-api-uo-rdblclick) · [Français](FR-UO-Commands-21#entry-api-uo-rdblclick) · [Italiano](IT-UO-Commands-20#entry-api-uo-rdblclick) · [Español](ES-UO-Commands-21#entry-api-uo-rdblclick) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-rdblclick) · [日本語](JA-UO-Commands-23#entry-api-uo-rdblclick) · [한국어](KO-UO-Commands-21#entry-api-uo-rdblclick)

<a name="entry-api-uo-rdblclick-uordblclick"></a>
## UO.RDblClick

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-rdblclick-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RDblClick(object? x, object? y);
```

Synthetisiert einen doppelten Mausklick: rechte Maustaste.

<a name="entry-api-uo-rdblclick-parameter"></a>
### Parameter

- `x` – int X in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.
- `y` – int Y in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.

<a name="entry-api-uo-rdblclick-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-rdblclick-verhalten"></a>
### Verhalten

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton zweimal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.
- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

<a name="entry-api-uo-rdblclick-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-rdblclick-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RDblClick");
UO.RDblClick(100, 100);
```

<a name="entry-api-uo-rdblclick-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen doppelten Mausklick: rechte Maustaste.

```csharp
UO.RDblClick(100, 100);
```

<a name="entry-api-uo-rdblclick-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton zweimal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

<a name="entry-api-uo-rdblclick-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-rdblclick-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-rdblclick-uordblclickx-y--uordblclickintegerinteger"></a>
#### `UO.RDblClick(x, y)` — `UO.RDblClick(Integer,Integer)`

**Parameter:** `x` (Integer), `y` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RDblClick`](DE-Runtime-Helpers-6#helper-6a68a1150730bca4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick`](DE-Runtime-Helpers-E#helper-e9d0cde1421da7f8): `bridge.RDblClick(x, y)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void RDblClick(int x, int y) => bridge.RDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-race"></a>

[Українська](UO-Commands-25#entry-api-uo-race) · [Русский](RU-UO-Commands-25#entry-api-uo-race) · [English](EN-UO-Commands-19#entry-api-uo-race) · [Deutsch](DE-UO-Commands-21#entry-api-uo-race) · [Français](FR-UO-Commands-21#entry-api-uo-race) · [Italiano](IT-UO-Commands-20#entry-api-uo-race) · [Español](ES-UO-Commands-21#entry-api-uo-race) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-race) · [日本語](JA-UO-Commands-23#entry-api-uo-race) · [한국어](KO-UO-Commands-21#entry-api-uo-race)

<a name="entry-api-uo-race-uorace"></a>
## UO.Race

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-race-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Race();
```

Liest die Rasse des Charakters aus dem Clientmodell.

<a name="entry-api-uo-race-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-race-rückgabewert"></a>
### Rückgabewert

int – 1=Mensch, 2=Elf, 3=Wasserspeier entsprechend dem Kundenmodell. 0 bedeutet, dass kein Zeichen geladen ist. Es ist nicht body/graphic und nicht serial.

<a name="entry-api-uo-race-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-race-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-race-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.Race();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-race-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die Rasse des Charakters wird im Wert gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.Race();
UO.Print("Race: " + Convert.ToString(value));
```

<a name="entry-api-uo-race-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Die Rasse des Charakters wird in der angezeigten Berechnung oder Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Race();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-race-3-sehen-sie-sich-die-veränderung-in-einer-sekunde-an--skriptunterricht"></a>
#### 3. Sehen Sie sich die Veränderung in einer Sekunde an – Skriptunterricht

**Parameter und Ablauf:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. UO.Wait(1000) gibt eine Pause in Millisekunden zwischen den Aufnahmen.
- Änderung im Vergleich: Charakterrasse. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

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
        var before = UO.Race();
        await Delay(1000);
        var after = UO.Race();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-race-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-race-uorace--uorace"></a>
#### `UO.Race()` — `UO.Race()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4716b8fce85d4337).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](DE-Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "race": return new InjectionValue(bridge.Race);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-random"></a>

[Українська](UO-Commands-25#entry-api-uo-random) · [Русский](RU-UO-Commands-25#entry-api-uo-random) · [English](EN-UO-Commands-19#entry-api-uo-random) · [Deutsch](DE-UO-Commands-21#entry-api-uo-random) · [Français](FR-UO-Commands-21#entry-api-uo-random) · [Italiano](IT-UO-Commands-21#entry-api-uo-random) · [Español](ES-UO-Commands-21#entry-api-uo-random) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-random) · [日本語](JA-UO-Commands-23#entry-api-uo-random) · [한국어](KO-UO-Commands-21#entry-api-uo-random)

<a name="entry-api-uo-random-uorandom"></a>
## UO.Random

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-random-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Random(object? max);
int UO.Random(object? min, object? max);
```

Gibt eine zufällige Ganzzahl zurück. Die neue Form UO.Random(min, max) wählt die Zahl VON min BIS max. einschließlich aus. Die bisherige Form UO.Random(max) bleibt erhalten: Es wird von 0 bis max−1 ausgewählt. Das Ergebnis kann in einer Variablen gespeichert und als Verzögerung, Koordinate, Index oder Bedingung verwendet werden.

<a name="entry-api-uo-random-parameter"></a>
### Parameter

- `min` – Das erste Argument der Zwei-Argument-Form ist NUR die untere Grenze, eine ganze Zahl von −2147483648 bis 2147483647. Kann negativ, null oder positiv sein. Sollte nicht mehr als max. In der Ein-Argument-Form gibt es kein Minimum und die übergebene Zahl bedeutet Maximum.
- `max` – In Form mit zwei Argumenten das zweite Argument, die enthaltene Obergrenze int von −2147483648 bis 2147483647. In der früheren Ein-Argument-Form ein einzelnes Argument, AUSGESCHLOSSENE Obergrenze, eine ganze Zahl von 0 bis 2147483647; Random(0) gibt 0 zurück. Ein negatives Maximum in Ein-Argument-Form ist nicht zulässig.

<a name="entry-api-uo-random-rückgabewert"></a>
### Rückgabewert

int ist eine pseudozufällige Ganzzahl. Mit zwei Argumenten min ≤ result ≤ max; beide Ränder können herausfallen. Mit einem positiven Argument 0 ≤ Ergebnis < max. Die Wiederholung einer zuvor gezogenen Zahl ist akzeptabel: Das Team wählt keine Zahlen ohne Wiederholungen aus.

<a name="entry-api-uo-random-verhalten"></a>
### Verhalten

- Es werden genau zwei Formen unterstützt: UO.Random(max) und UO.Random(min, max). Ein Anruf ohne Argumente wird nicht registriert. Verwenden Sie für einen „von“- und „bis“-Bereich zwei Argumente.
- Random(5, 5) gibt immer 5 zurück. Random(10, 1) meldet einen Bereichsfehler: Grenzen werden nicht stillschweigend ausgetauscht. Random(-10, -1) ist korrekt, da −10 kleiner als −1 ist.
- Beide Grenzen sind ganze Zahlen int; Für Dezimalbrüche können Sie ganze Einheiten der gewünschten Skala auswählen und dann dividieren. Beispielsweise gibt Random(0, 100) / 100.0 diskrete Werte von 0 bis 1 in Schritten von 0,01 an.
- Der gesamte Bereich von Random(-2147483648, 2147483647) ist akzeptabel. Die Implementierung fügt 1 nicht zu max in int hinzu und führt daher nicht zu einem Überlauf an der Obergrenze. Bei großen Bereichen werden zusätzliche Werte verworfen, damit der Rest der Division die Auswahl nicht verzerrt.
- Der Anruf berechnet die Nummer lokal, sendet keine Pakete und pausiert selbst nicht. Für eine zufällige Pause übergeben Sie das Ergebnis an UO.Wait. Ihr Skript sollte die vom Server geforderte Mindestlatenz einhalten.
- Speichern Sie das Ergebnis in var, wenn Sie dieselbe Zahl mehrmals benötigen. Zwei separate Aufrufe von Random können unterschiedliche Werte zurückgeben. Der Befehl prüft nicht, ob das ausgewählte Feld für Bewegung oder Transfer gültig ist: Dies wird durch den entsprechenden Spielbefehl überprüft.

<a name="entry-api-uo-random-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-random-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Random(10);
UO.Print("Random: " + Convert.ToString(result));
```

<a name="entry-api-uo-random-1-zufallszahl-von-1-bis-6--direktes-skript"></a>
#### 1. Zufallszahl von 1 bis 6 – direktes Skript

**Parameter und Ablauf:**

- Min wird niedriger =1, Max wird höher =6. Es gibt genau sechs mögliche Werte: 1, 2, 3, 4, 5 und 6.
- Roll speichert eine empfangene Nummer. Print zeigt genau dies an; Convert.ToString konvertiert int in einen String. Wenn Sie es erneut ausführen, wird möglicherweise dieselbe Nummer angezeigt.

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

<a name="entry-api-uo-random-2-zufällige-pause-zwischen-350-und-700-millisekunden--skriptfunktion"></a>
#### 2. Zufällige Pause zwischen 350 und 700 Millisekunden – Skriptfunktion

**Parameter und Ablauf:**

- min=350 und max=700 definieren die aktivierten Verzögerungsgrenzen. Das Ergebnis, beispielsweise 350, 512 oder 700, wird in die Verzögerung geschrieben.
- UO.Wait empfängt ein Verzögerungsargument in Millisekunden. Die Pause erfolgt in UO.Wait; Random berechnet nur die Zahl.
- Wählen Sie die Untergrenze basierend auf den Aktionen und Anforderungen Ihres Servers. Die zufällige Verzögerung ersetzt nicht das Warten auf die Antwort des Servers, wenn die nächste Aktion diese Antwort erfordert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

<a name="entry-api-uo-random-3-wählen-sie-eine-von-drei-aktionen-als-bedingung--szenarioklasse"></a>
#### 3. Wählen Sie eine von drei Aktionen als Bedingung – Szenarioklasse

**Parameter und Ablauf:**

- min=1, max=3: Auswahl ist 1, 2 oder 3. Jeder Zweig entspricht einer der gültigen Nummern.
- Der Aufruf von Random wird einmal vor dem if ausgeführt. Wenn Sie es in jeder Bedingung erneut aufrufen, handelt es sich um unterschiedliche Wahlen.
- Ersetzen Sie Print durch die gewünschten Aktionen in Ihrem Skript und behalten Sie die Bedingung, den Bereich und die Serverantwortprüfungen für diese Aktionen bei.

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
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-random-4-wählen-sie-einen-platz-für-massmove-im-rucksack--direktes-skript"></a>
#### 4. Wählen Sie einen Platz für MassMove im Rucksack – direktes Skript

**Parameter und Ablauf:**

- Erstes Random: min=50, max=90, Ergebnis x. Zweitens: min=60, max=100, Ergebnis y. Dies sind zwei unabhängige Koordinaten innerhalb des Containers, keine Bildschirmkoordinaten oder Kartenkoordinaten.
- In MassMove Verzögerung=350 ms, Menge=10 ganzzahlige Elemente, type=0 wird durch die erste manuelle Übertragung bestimmt, Ziel=backpack, x/y werden aus den Variablen übernommen, z=0.
- Ziehen Sie nach dem Befehl das Sample mit der Maus aus dem Originalcontainer. Diese gesamte Einbeziehung von MassMove verwendet eine ausgewählte Position. Das Randomisieren der Position jedes einzelnen Elements erfordert eine Schleife mit separatem MoveItem und nicht einen einzelnen Aufruf von MassMove.
- Wählen Sie den X/Y-Bereich innerhalb des verfügbaren Bereichs Ihres Rucksacks. Der Server kann die Platzierung von Elementen ändern.

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

<a name="entry-api-uo-random-5-negativer-offset-relativ-zur-originalkoordinate--skriptfunktion"></a>
#### 5. Negativer Offset relativ zur Originalkoordinate – Skriptfunktion

**Parameter und Ablauf:**

- In beiden Aufrufen sind min=−2 und max=2: −2, −1, 0, 1, 2 möglich. GetX/GetY liest die Koordinaten des Zeichens ohne Argumente.
- x/y ist nur eine berechnete Zelle in einem Quadrat um das Zeichen. In diesem Beispiel werden keine Objekte bewegt oder geworfen.
- Eine zufällige Zelle kann unpassierbar sein oder sich außerhalb der Kartengrenze befinden. Führen Sie vor Spielhandlungen entsprechende Koordinaten- und Streckenkontrollen durch.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

<a name="entry-api-uo-random-6-kompatibilität-mit-randommax--szenarioklasse-beibehalten"></a>
#### 6. Kompatibilität mit Random(max) – Szenarioklasse beibehalten

**Parameter und Ablauf:**

- In Random(count) gibt es nur max=10: keine Obergrenze, 0..9 möglich. Die Nummer 10 erscheint nicht.
- In Random(0, count−1) min=0 und max=9 einschließlich: Der gültige Bereich ist derselbe, aber der Aufruf trifft eine neue unabhängige Auswahl.
- count muss für die Indexauswahl positiv sein. Der spezielle kompatible Fall Random(0)=0 bedeutet nicht, dass die leere Sammlung ein Element am Index 0 hat.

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
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

<a name="entry-api-uo-random-7-gleiche-grenzen-und-volle-reichweite-int--direktes-skript"></a>
#### 7. Gleiche Grenzen und volle Reichweite int – direktes Skript

**Parameter und Ablauf:**

- min=7 und max=7 ergeben ein einzelnes Ergebnis 7.
- min=−100 und max=−50 ergeben nur negative Zahlen, einschließlich beider Grenzen.
- Der letzte Aufruf deckt das gesamte vorzeichenbehaftete 32-Bit int ab. Das Ergebnis kann positiv, negativ oder Null sein.
- Grenzen werden vom Kleinen zum Größeren weitergegeben. Der fehlerhafte Aufruf von Random(10, 1) stoppt mit der Meldung min darf max nicht überschreiten; Es muss nicht für einen invertierten Bereich verwendet werden.

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-random-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-random-uorandommax--uorandominteger"></a>
#### `UO.Random(max)` — `UO.Random(Integer)`

**Parameter:** `max` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Random`](DE-Runtime-Helpers-A#helper-a767e5ec40eb6013).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Random(int max)

        {

            lock (randomSync) return random.Next(max);

        }
```

<a name="entry-api-uo-random-uorandommin-max--uorandomintegerinteger"></a>
#### `UO.Random(min, max)` — `UO.Random(Integer,Integer)`

**Parameter:** `min` (Integer), `max` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Random`](DE-Runtime-Helpers-7#helper-728aeedd59e7f6e1).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Random(int min, int max)

        {

            if (min > max)

                throw new NativeSubrutineException("UO.Random(min, max): min must not exceed max.");

            if (min == max) return min;

            long count = (long)max - min + 1;

            lock (randomSync)

            {

                if (count <= int.MaxValue)

                    return (int)(min + (long)random.Next((int)count));



                // Inclusive Int32.MaxValue and the full signed range must not

                // overflow. Rejection avoids modulo bias; reuse the four bytes.

                const ulong domain = 1UL << 32;

                ulong limit = domain - domain % (ulong)count;

                uint sample;

                do

                {

                    random.NextBytes(randomRangeBytes);

                    sample = BitConverter.ToUInt32(randomRangeBytes, 0);

                } while (sample >= limit);

                return (int)(min + (long)(sample % (ulong)count));

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-readstaticsxy"></a>

[Українська](UO-Commands-25#entry-api-uo-readstaticsxy) · [Русский](RU-UO-Commands-25#entry-api-uo-readstaticsxy) · [English](EN-UO-Commands-19#entry-api-uo-readstaticsxy) · [Deutsch](DE-UO-Commands-21#entry-api-uo-readstaticsxy) · [Français](FR-UO-Commands-21#entry-api-uo-readstaticsxy) · [Italiano](IT-UO-Commands-21#entry-api-uo-readstaticsxy) · [Español](ES-UO-Commands-21#entry-api-uo-readstaticsxy) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-readstaticsxy) · [日本語](JA-UO-Commands-23#entry-api-uo-readstaticsxy) · [한국어](KO-UO-Commands-21#entry-api-uo-readstaticsxy)

<a name="entry-api-uo-readstaticsxy-uoreadstaticsxy"></a>
## UO.ReadStaticsXY

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-readstaticsxy-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ReadStaticsXY(object? x, object? y, object? worldNum);
```

Liest flache statische Datensätze der aktuellen Karte in der Zelle.

<a name="entry-api-uo-readstaticsxy-parameter"></a>
### Parameter

- `x` — int Weltkoordinaten der Zelle.
- `y` — int Weltkoordinaten der Zelle.
- `worldNum` — int-Nummer der aktuellen Karte. Eine andere Karte wird nicht geladen und gibt ein leeres Array aus.

<a name="entry-api-uo-readstaticsxy-rückgabewert"></a>
### Rückgabewert

Array int, Tripel [graphic, Z, hue, graphic, Z, hue, ...]. Keine Zuordnung/Nichtübereinstimmung WorldNum ist ein leeres Array.

<a name="entry-api-uo-readstaticsxy-verhalten"></a>
### Verhalten

- Bridge.GetStaticTiles umfasst Static, Multi und Item aus der TNext-Kette der Zelle; Land ist ausgeschlossen. Dies ist kein Pascal-Datensatz oder ein Array aus verschachtelten Datensätzen mit drei Elementen.
- Anzahl der Datensätze = ArrayLength(Ergebnis)/3. Es werden nur heruntergeladene Daten gelesen; Es gibt keine Anfragen für unbekannte Geometrie an den Server.

<a name="entry-api-uo-readstaticsxy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-readstaticsxy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-readstaticsxy-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest flache statische Datensätze der aktuellen Karte in der Zelle.

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

<a name="entry-api-uo-readstaticsxy-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.GetStaticTiles umfasst Static, Multi und Item aus der TNext-Kette der Zelle; Land ist ausgeschlossen. Dies ist kein Pascal-Datensatz oder ein Array aus verschachtelten Datensätzen mit drei Elementen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-readstaticsxy-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Anzahl der Datensätze = ArrayLength(Ergebnis)/3. Es werden nur heruntergeladene Daten gelesen; Es gibt keine Anfragen für unbekannte Geometrie an den Server.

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
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-readstaticsxy-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-readstaticsxy-uoreadstaticsxyx-y-worldnum--uoreadstaticsxyanyanyany"></a>
#### `UO.ReadStaticsXY(x, y, worldNum)` — `UO.ReadStaticsXY(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `worldNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-1da96ec3e607319a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](DE-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "readstaticsxy":

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-receiveobjectname"></a>

[Українська](UO-Commands-25#entry-api-uo-receiveobjectname) · [Русский](RU-UO-Commands-25#entry-api-uo-receiveobjectname) · [English](EN-UO-Commands-19#entry-api-uo-receiveobjectname) · [Deutsch](DE-UO-Commands-21#entry-api-uo-receiveobjectname) · [Français](FR-UO-Commands-21#entry-api-uo-receiveobjectname) · [Italiano](IT-UO-Commands-21#entry-api-uo-receiveobjectname) · [Español](ES-UO-Commands-21#entry-api-uo-receiveobjectname) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-receiveobjectname) · [日本語](JA-UO-Commands-23#entry-api-uo-receiveobjectname) · [한국어](KO-UO-Commands-21#entry-api-uo-receiveobjectname)

<a name="entry-api-uo-receiveobjectname-uoreceiveobjectname"></a>
## UO.ReceiveObjectName

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-receiveobjectname-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ReceiveObjectName(object? id);
void UO.ReceiveObjectName(object? id, object? timeout);
```

Fordert den Namen eines Objekts mit einer Einzelklick-Anfrage an.

<a name="entry-api-uo-receiveobjectname-parameter"></a>
### Parameter

- `id` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `timeout` – Optional int, Millisekunden; Der Standardwert ist 0. Ein negativer Wert erhöht die Vorfreude nicht.

<a name="entry-api-uo-receiveobjectname-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-receiveobjectname-verhalten"></a>
### Verhalten

- Bridge.ReceiveObjectName ruft Click(id) auf und wartet dann bis max(0,timeout) bis GetName(id) leer ist; Pause nicht länger als 25 ms. Ein bereits bekannter Name beendet das Warten sofort.
- Ohne Timeout wird nur Click ausgeführt. Es gibt keinen Rückgabenamen: GetName separat lesen; Das Ende der Wartezeit kann eine Zeitüberschreitung bedeuten.

<a name="entry-api-uo-receiveobjectname-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-receiveobjectname-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ReceiveObjectName");
UO.ReceiveObjectName("lasttarget");
```

<a name="entry-api-uo-receiveobjectname-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert den Namen eines Objekts mit einer Einzelklick-Anfrage an.

```csharp
UO.ReceiveObjectName("lasttarget");
```

<a name="entry-api-uo-receiveobjectname-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.ReceiveObjectName ruft Click(id) auf und wartet dann bis max(0,timeout) bis GetName(id) leer ist; Pause nicht länger als 25 ms. Ein bereits bekannter Name beendet das Warten sofort.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-receiveobjectname-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ohne Timeout wird nur Click ausgeführt. Es gibt keinen Rückgabenamen: GetName separat lesen; Das Ende der Wartezeit kann eine Zeitüberschreitung bedeuten.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-receiveobjectname-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-receiveobjectname-uoreceiveobjectnameid--uoreceiveobjectnameany"></a>
#### `UO.ReceiveObjectName(id)` — `UO.ReceiveObjectName(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`](DE-Runtime-Helpers-C#helper-cd2f61ecfb215ff7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](DE-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id) => bridge.ReceiveObjectName(GetObject(id), 0);
```

<a name="entry-api-uo-receiveobjectname-uoreceiveobjectnameid-timeout--uoreceiveobjectnameanyany"></a>
#### `UO.ReceiveObjectName(id, timeout)` — `UO.ReceiveObjectName(Any,Any)`

**Parameter:** `id` (Any), `timeout` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`](DE-Runtime-Helpers-1#helper-13660913ea1708f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](DE-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id, InjectionValue timeout) => bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removeearrings"></a>

[Українська](UO-Commands-25#entry-api-uo-removeearrings) · [Русский](RU-UO-Commands-25#entry-api-uo-removeearrings) · [English](EN-UO-Commands-20#entry-api-uo-removeearrings) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removeearrings) · [Français](FR-UO-Commands-21#entry-api-uo-removeearrings) · [Italiano](IT-UO-Commands-21#entry-api-uo-removeearrings) · [Español](ES-UO-Commands-21#entry-api-uo-removeearrings) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removeearrings) · [日本語](JA-UO-Commands-23#entry-api-uo-removeearrings) · [한국어](KO-UO-Commands-21#entry-api-uo-removeearrings)

<a name="entry-api-uo-removeearrings-uoremoveearrings"></a>
## UO.RemoveEarrings

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-removeearrings-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RemoveEarrings();
```

Fordert die Entfernung eines Elements aus der Ohrschicht an.

<a name="entry-api-uo-removeearrings-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-removeearrings-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-removeearrings-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft Unequip("Ear") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.
- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

<a name="entry-api-uo-removeearrings-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-removeearrings-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RemoveEarrings");
UO.RemoveEarrings();
```

<a name="entry-api-uo-removeearrings-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Entfernung eines Elements aus der Ohrschicht an.

```csharp
UO.RemoveEarrings();
```

<a name="entry-api-uo-removeearrings-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft Unequip("Ear") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Ear"));
    UO.RemoveEarrings();
    return null;
}
```

<a name="entry-api-uo-removeearrings-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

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
        UO.RemoveEarrings();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ear"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removeearrings-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-removeearrings-uoremoveearrings--uoremoveearrings"></a>
#### `UO.RemoveEarrings()` — `UO.RemoveEarrings()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-3#helper-3f06b7493510c8ef).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](DE-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ear")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removeearrings": Unequip("Ear"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removefigure"></a>

[Українська](UO-Commands-25#entry-api-uo-removefigure) · [Русский](RU-UO-Commands-25#entry-api-uo-removefigure) · [English](EN-UO-Commands-20#entry-api-uo-removefigure) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removefigure) · [Français](FR-UO-Commands-21#entry-api-uo-removefigure) · [Italiano](IT-UO-Commands-21#entry-api-uo-removefigure) · [Español](ES-UO-Commands-21#entry-api-uo-removefigure) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removefigure) · [日本語](JA-UO-Commands-23#entry-api-uo-removefigure) · [한국어](KO-UO-Commands-21#entry-api-uo-removefigure)

<a name="entry-api-uo-removefigure-uoremovefigure"></a>
## UO.RemoveFigure

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-removefigure-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.RemoveFigure(object? figureID);
```

Löscht eine lokale Kartenfigur anhand ihres ID.

<a name="entry-api-uo-removefigure-parameter"></a>
### Parameter

- `figureID` - int ID, zurückgegeben AddFigure. Dies ist kein serial-Artikel und kein ID-Gump.

<a name="entry-api-uo-removefigure-rückgabewert"></a>
### Rückgabewert

int – das Ergebnis von Bridge.RemoveMapFigure: 1/0 durch das Vorhandensein einer entfernten Figur. Der Laufzeiteintrag wird unabhängig vom Ergebnis der Bridge gelöscht.

<a name="entry-api-uo-removefigure-verhalten"></a>
### Verhalten

- Ruft zuerst „bridge.RemoveMapFigure“ auf, dann „state.MapFigures.Remove(id)“ und gibt dann das Bridge-Ergebnis zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.
- Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrie ändern sich nicht.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-removefigure-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-removefigure-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
var id = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print("Removed flag: " + Convert.ToString(UO.RemoveFigure(id)));
```

<a name="entry-api-uo-removefigure-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht eine lokale Kartenfigur anhand ihres ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

<a name="entry-api-uo-removefigure-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ruft zuerst „bridge.RemoveMapFigure“ auf, dann „state.MapFigures.Remove(id)“ und gibt dann das Bridge-Ergebnis zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-removefigure-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrie ändern sich nicht.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removefigure-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-removefigure-uoremovefigurefigureid--uoremovefigureany"></a>
#### `UO.RemoveFigure(figureID)` — `UO.RemoveFigure(Any)`

**Parameter:** `figureID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-375a2e2749cb27c5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](DE-Runtime-Helpers-9#helper-9ea2278d07741555): `bridge.RemoveMapFigure(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removefromparty"></a>

[Українська](UO-Commands-25#entry-api-uo-removefromparty) · [Русский](RU-UO-Commands-25#entry-api-uo-removefromparty) · [English](EN-UO-Commands-20#entry-api-uo-removefromparty) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removefromparty) · [Français](FR-UO-Commands-21#entry-api-uo-removefromparty) · [Italiano](IT-UO-Commands-21#entry-api-uo-removefromparty) · [Español](ES-UO-Commands-21#entry-api-uo-removefromparty) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removefromparty) · [日本語](JA-UO-Commands-23#entry-api-uo-removefromparty) · [한국어](KO-UO-Commands-21#entry-api-uo-removefromparty)

<a name="entry-api-uo-removefromparty-uoremovefromparty"></a>
## UO.RemoveFromParty

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-removefromparty-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RemoveFromParty(object? objID);
```

Fordert die Entfernung eines Gruppenmitglieds durch serial an.

<a name="entry-api-uo-removefromparty-parameter"></a>
### Parameter

- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="entry-api-uo-removefromparty-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-removefromparty-verhalten"></a>
### Verhalten

- PartyRemove ruft RequestPartyRemoveMember auf. Die Auflösung hängt von der Rolle des aktuellen Charakters und Servers ab; Die Teilnehmerliste wird durch diesen Befehl nicht synchron geändert.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="entry-api-uo-removefromparty-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-removefromparty-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RemoveFromParty");
UO.RemoveFromParty(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-removefromparty-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Entfernung eines Gruppenmitglieds durch serial an.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RemoveFromParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-removefromparty-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PartyRemove ruft RequestPartyRemoveMember auf. Die Auflösung hängt von der Rolle des aktuellen Charakters und Servers ab; Die Teilnehmerliste wird durch diesen Befehl nicht synchron geändert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RemoveFromParty(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-removefromparty-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RemoveFromParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removefromparty-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-removefromparty-uoremovefrompartyobjid--uoremovefrompartyany"></a>
#### `UO.RemoveFromParty(objID)` — `UO.RemoveFromParty(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-5135f5c72290f1f2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove`](DE-Runtime-Helpers-5#helper-567c42d9e71b0547): `bridge.PartyRemove(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removefromparty": bridge.PartyRemove(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removehat"></a>

[Українська](UO-Commands-25#entry-api-uo-removehat) · [Русский](RU-UO-Commands-25#entry-api-uo-removehat) · [English](EN-UO-Commands-20#entry-api-uo-removehat) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removehat) · [Français](FR-UO-Commands-21#entry-api-uo-removehat) · [Italiano](IT-UO-Commands-21#entry-api-uo-removehat) · [Español](ES-UO-Commands-21#entry-api-uo-removehat) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removehat) · [日本語](JA-UO-Commands-23#entry-api-uo-removehat) · [한국어](KO-UO-Commands-22#entry-api-uo-removehat)

<a name="entry-api-uo-removehat-uoremovehat"></a>
## UO.RemoveHat

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-removehat-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RemoveHat();
```

Fordert die Entfernung eines Elements aus der Hat-Ebene an.

<a name="entry-api-uo-removehat-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-removehat-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-removehat-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft Unequip("Hat") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung an den Rucksack an.
- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

<a name="entry-api-uo-removehat-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-removehat-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RemoveHat");
UO.RemoveHat();
```

<a name="entry-api-uo-removehat-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Entfernung eines Elements aus der Hat-Ebene an.

```csharp
UO.RemoveHat();
```

<a name="entry-api-uo-removehat-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft Unequip("Hat") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung an den Rucksack an.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Hat"));
    UO.RemoveHat();
    return null;
}
```

<a name="entry-api-uo-removehat-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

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
        UO.RemoveHat();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Hat"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removehat-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-removehat-uoremovehat--uoremovehat"></a>
#### `UO.RemoveHat()` — `UO.RemoveHat()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-0bcf51482e4989b8).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](DE-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Hat")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removehat": Unequip("Hat"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removeneckless"></a>

[Українська](UO-Commands-25#entry-api-uo-removeneckless) · [Русский](RU-UO-Commands-25#entry-api-uo-removeneckless) · [English](EN-UO-Commands-20#entry-api-uo-removeneckless) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removeneckless) · [Français](FR-UO-Commands-21#entry-api-uo-removeneckless) · [Italiano](IT-UO-Commands-21#entry-api-uo-removeneckless) · [Español](ES-UO-Commands-21#entry-api-uo-removeneckless) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removeneckless) · [日本語](JA-UO-Commands-23#entry-api-uo-removeneckless) · [한국어](KO-UO-Commands-22#entry-api-uo-removeneckless)

<a name="entry-api-uo-removeneckless-uoremoveneckless"></a>
## UO.RemoveNeckless

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-removeneckless-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RemoveNeckless();
```

Fordert an, dass ein Element aus der Halsebene entfernt wird.

<a name="entry-api-uo-removeneckless-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-removeneckless-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-removeneckless-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft Unequip("Neck") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.
- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

<a name="entry-api-uo-removeneckless-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-removeneckless-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RemoveNeckless");
UO.RemoveNeckless();
```

<a name="entry-api-uo-removeneckless-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert an, dass ein Element aus der Halsebene entfernt wird.

```csharp
UO.RemoveNeckless();
```

<a name="entry-api-uo-removeneckless-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft Unequip("Neck") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Neck"));
    UO.RemoveNeckless();
    return null;
}
```

<a name="entry-api-uo-removeneckless-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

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
        UO.RemoveNeckless();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Neck"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removeneckless-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-removeneckless-uoremoveneckless--uoremoveneckless"></a>
#### `UO.RemoveNeckless()` — `UO.RemoveNeckless()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-8#helper-84049abe4c67622d).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](DE-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Neck")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removeneckless": Unequip("Neck"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removering"></a>

[Українська](UO-Commands-25#entry-api-uo-removering) · [Русский](RU-UO-Commands-25#entry-api-uo-removering) · [English](EN-UO-Commands-20#entry-api-uo-removering) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removering) · [Français](FR-UO-Commands-21#entry-api-uo-removering) · [Italiano](IT-UO-Commands-21#entry-api-uo-removering) · [Español](ES-UO-Commands-21#entry-api-uo-removering) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removering) · [日本語](JA-UO-Commands-23#entry-api-uo-removering) · [한국어](KO-UO-Commands-22#entry-api-uo-removering)

<a name="entry-api-uo-removering-uoremovering"></a>
## UO.RemoveRing

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-removering-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RemoveRing();
```

Fordert die Entfernung eines Elements aus der Ringebene an.

<a name="entry-api-uo-removering-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-removering-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-removering-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft Unequip("Ring") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.
- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

<a name="entry-api-uo-removering-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-removering-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RemoveRing");
UO.RemoveRing();
```

<a name="entry-api-uo-removering-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Entfernung eines Elements aus der Ringebene an.

```csharp
UO.RemoveRing();
```

<a name="entry-api-uo-removering-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft Unequip("Ring") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Ring"));
    UO.RemoveRing();
    return null;
}
```

<a name="entry-api-uo-removering-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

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
        UO.RemoveRing();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ring"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removering-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-removering-uoremovering--uoremovering"></a>
#### `UO.RemoveRing()` — `UO.RemoveRing()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-7#helper-785a24104a2d26a8).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](DE-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ring")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removering": Unequip("Ring"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removeuserstatic"></a>

[Українська](UO-Commands-25#entry-api-uo-removeuserstatic) · [Русский](RU-UO-Commands-25#entry-api-uo-removeuserstatic) · [English](EN-UO-Commands-20#entry-api-uo-removeuserstatic) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removeuserstatic) · [Français](FR-UO-Commands-22#entry-api-uo-removeuserstatic) · [Italiano](IT-UO-Commands-21#entry-api-uo-removeuserstatic) · [Español](ES-UO-Commands-21#entry-api-uo-removeuserstatic) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removeuserstatic) · [日本語](JA-UO-Commands-23#entry-api-uo-removeuserstatic) · [한국어](KO-UO-Commands-22#entry-api-uo-removeuserstatic)

<a name="entry-api-uo-removeuserstatic-uoremoveuserstatic"></a>
## UO.RemoveUserStatic

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-removeuserstatic-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.RemoveUserStatic(object? id);
```

Löscht den statischen Benutzerdatensatz unter ID.

<a name="entry-api-uo-removeuserstatic-parameter"></a>
### Parameter

- `id` - int ID, zurückgegeben AddUserStatic; nicht graphic/type.

<a name="entry-api-uo-removeuserstatic-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – der Datensatz wurde gelöscht, 0 – ID fehlte.

<a name="entry-api-uo-removeuserstatic-verhalten"></a>
### Verhalten

- Erster Zustand.UserStatics.Remove; Nur wenn der Löschvorgang erfolgreich ist, wird bridge.RemoveUserStatic(id) aufgerufen. Das Löschen gilt nicht für standardmäßige statische Kartendateien.
- Die lokale benutzerdefinierte Geometrie wird aus dem aktuellen Status entfernt. Serverelemente und andere ID-Elemente ändern sich nicht.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-removeuserstatic-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-removeuserstatic-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.RemoveUserStatic(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-removeuserstatic-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht den statischen Benutzerdatensatz unter ID.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

<a name="entry-api-uo-removeuserstatic-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Erster Zustand.UserStatics.Remove; Nur wenn der Löschvorgang erfolgreich ist, wird bridge.RemoveUserStatic(id) aufgerufen. Das Löschen gilt nicht für standardmäßige statische Kartendateien.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-removeuserstatic-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die lokale benutzerdefinierte Geometrie wird aus dem aktuellen Status entfernt. Serverelemente und andere ID-Elemente ändern sich nicht.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removeuserstatic-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-removeuserstatic-uoremoveuserstaticid--uoremoveuserstaticany"></a>
#### `UO.RemoveUserStatic(id)` — `UO.RemoveUserStatic(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4fdf839bc9bfac86).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](DE-Runtime-Helpers-3#helper-317327557b75a109): `bridge.RemoveUserStatic(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removeuserstatic":

                {

                    int id = Arg(0);

                    bool removed = state.UserStatics.Remove(id);

                    if (removed) bridge.RemoveUserStatic(id);

                    return new InjectionValue(removed ? 1 : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-rename"></a>

[Українська](UO-Commands-25#entry-api-uo-rename) · [Русский](RU-UO-Commands-25#entry-api-uo-rename) · [English](EN-UO-Commands-20#entry-api-uo-rename) · [Deutsch](DE-UO-Commands-21#entry-api-uo-rename) · [Français](FR-UO-Commands-22#entry-api-uo-rename) · [Italiano](IT-UO-Commands-21#entry-api-uo-rename) · [Español](ES-UO-Commands-21#entry-api-uo-rename) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-rename) · [日本語](JA-UO-Commands-23#entry-api-uo-rename) · [한국어](KO-UO-Commands-22#entry-api-uo-rename)

<a name="entry-api-uo-rename-uorename"></a>
## UO.Rename

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-rename-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Rename(object? mobile, object? newName);
```

Fordert eine Änderung des Charakter-/Haustiernamens an.

<a name="entry-api-uo-rename-parameter"></a>
### Parameter

- `mobile` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `newName` – Text bis ToString; als übermittelt gespeichert.

<a name="entry-api-uo-rename-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-rename-verhalten"></a>
### Verhalten

- Die Reihenfolge ist serial, dann der neue Name. Bridge.RenameMobile ruft GameActions.Rename(serial, Name) auf. API überprüft CanChangeName nicht und ändert auch nicht das lokale Name selbst.
- Der Server prüft die Berechtigung zum Umbenennen. Für Haustiere prüfen Sie zunächst MobileCanBeRenamed; Die Anfrage stellt keine Garantie für die Annahme des Namens dar.

<a name="entry-api-uo-rename-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-rename-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Rename");
UO.Rename(UO.GetSerial("lasttarget"), "Companion");
```

<a name="entry-api-uo-rename-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert eine Änderung des Charakter-/Haustiernamens an.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.Rename(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-rename-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Die Reihenfolge ist serial, dann der neue Name. Bridge.RenameMobile ruft GameActions.Rename(serial, Name) auf. API überprüft CanChangeName nicht und ändert auch nicht das lokale Name selbst.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.Rename(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-rename-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Server prüft die Berechtigung zum Umbenennen. Für Haustiere prüfen Sie zunächst MobileCanBeRenamed; Die Anfrage stellt keine Garantie für die Annahme des Namens dar.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.Rename(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-rename-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-rename-uorenamemobile-newname--uorenameanyany"></a>
#### `UO.Rename(mobile, newName)` — `UO.Rename(Any,Any)`

**Parameter:** `mobile` (Any), `newName` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-1#helper-1387a61308ce822c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](DE-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "rename": bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-renamemobile"></a>

[Українська](UO-Commands-25#entry-api-uo-renamemobile) · [Русский](RU-UO-Commands-26#entry-api-uo-renamemobile) · [English](EN-UO-Commands-20#entry-api-uo-renamemobile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-renamemobile) · [Français](FR-UO-Commands-22#entry-api-uo-renamemobile) · [Italiano](IT-UO-Commands-21#entry-api-uo-renamemobile) · [Español](ES-UO-Commands-21#entry-api-uo-renamemobile) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-renamemobile) · [日本語](JA-UO-Commands-23#entry-api-uo-renamemobile) · [한국어](KO-UO-Commands-22#entry-api-uo-renamemobile)

<a name="entry-api-uo-renamemobile-uorenamemobile"></a>
## UO.RenameMobile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-renamemobile-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RenameMobile(object? mobID, object? newName);
```

Fordert eine Änderung des Charakter-/Haustiernamens an.

<a name="entry-api-uo-renamemobile-parameter"></a>
### Parameter

- `mobID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `newName` – Text bis ToString; als übermittelt gespeichert.

<a name="entry-api-uo-renamemobile-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-renamemobile-verhalten"></a>
### Verhalten

- Die Reihenfolge ist serial, dann der neue Name. Bridge.RenameMobile ruft GameActions.Rename(serial, Name) auf. API überprüft CanChangeName nicht und ändert auch nicht das lokale Name selbst.
- Der Server prüft die Berechtigung zum Umbenennen. Für Haustiere prüfen Sie zunächst MobileCanBeRenamed; Die Anfrage stellt keine Garantie für die Annahme des Namens dar.

<a name="entry-api-uo-renamemobile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-renamemobile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RenameMobile");
UO.RenameMobile(UO.GetSerial("lasttarget"), "Companion");
```

<a name="entry-api-uo-renamemobile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert eine Änderung des Charakter-/Haustiernamens an.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.RenameMobile(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-renamemobile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Die Reihenfolge ist serial, dann der neue Name. Bridge.RenameMobile ruft GameActions.Rename(serial, Name) auf. API überprüft CanChangeName nicht und ändert auch nicht das lokale Name selbst.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.RenameMobile(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-renamemobile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Server prüft die Berechtigung zum Umbenennen. Für Haustiere prüfen Sie zunächst MobileCanBeRenamed; Die Anfrage stellt keine Garantie für die Annahme des Namens dar.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.RenameMobile(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-renamemobile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-renamemobile-uorenamemobilemobid-newname--uorenamemobileanyany"></a>
#### `UO.RenameMobile(mobID, newName)` — `UO.RenameMobile(Any,Any)`

**Parameter:** `mobID` (Any), `newName` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-06692ce79f3865ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](DE-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "renamemobile": bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-reqprofile"></a>

[Українська](UO-Commands-25#entry-api-uo-reqprofile) · [Русский](RU-UO-Commands-26#entry-api-uo-reqprofile) · [English](EN-UO-Commands-20#entry-api-uo-reqprofile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-reqprofile) · [Français](FR-UO-Commands-22#entry-api-uo-reqprofile) · [Italiano](IT-UO-Commands-21#entry-api-uo-reqprofile) · [Español](ES-UO-Commands-21#entry-api-uo-reqprofile) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-reqprofile) · [日本語](JA-UO-Commands-23#entry-api-uo-reqprofile) · [한국어](KO-UO-Commands-22#entry-api-uo-reqprofile)

<a name="entry-api-uo-reqprofile-uoreqprofile"></a>
## UO.ReqProfile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-reqprofile-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? mobile);
```

Druckt den bekannten Profiltext des Charakters.

<a name="entry-api-uo-reqprofile-parameter"></a>
### Parameter

- `mobile` – Optional serial/Alias. Ohne Argument - „lasttarget“. Dies ist kein lokales Einstellungsprofil ClassicUO.

<a name="entry-api-uo-reqprofile-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-reqprofile-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile, dann prüft bis zu 3 Sekunden CharacterPanels.Profile.CurrentText mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei Timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.
- Für den string-Wert verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.

<a name="entry-api-uo-reqprofile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-reqprofile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="entry-api-uo-reqprofile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Druckt den bekannten Profiltext des Charakters.

```csharp
UO.ReqProfile();
```

<a name="entry-api-uo-reqprofile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile, dann prüft bis zu 3 Sekunden CharacterPanels.Profile.CurrentText mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei Timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="entry-api-uo-reqprofile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Für den string-Wert verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-reqprofile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-reqprofile-uoreqprofile--uoreqprofile"></a>
#### `UO.ReqProfile()` — `UO.ReqProfile()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](DE-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a name="entry-api-uo-reqprofile-uoreqprofilemobile--uoreqprofileany"></a>
#### `UO.ReqProfile(mobile)` — `UO.ReqProfile(Any)`

**Parameter:** `mobile` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](DE-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-reqvirtuesgump"></a>

[Українська](UO-Commands-25#entry-api-uo-reqvirtuesgump) · [Русский](RU-UO-Commands-26#entry-api-uo-reqvirtuesgump) · [English](EN-UO-Commands-20#entry-api-uo-reqvirtuesgump) · [Deutsch](DE-UO-Commands-21#entry-api-uo-reqvirtuesgump) · [Français](FR-UO-Commands-22#entry-api-uo-reqvirtuesgump) · [Italiano](IT-UO-Commands-21#entry-api-uo-reqvirtuesgump) · [Español](ES-UO-Commands-21#entry-api-uo-reqvirtuesgump) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-reqvirtuesgump) · [日本語](JA-UO-Commands-23#entry-api-uo-reqvirtuesgump) · [한국어](KO-UO-Commands-22#entry-api-uo-reqvirtuesgump)

<a name="entry-api-uo-reqvirtuesgump-uoreqvirtuesgump"></a>
## UO.ReqVirtuesGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-reqvirtuesgump-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ReqVirtuesGump();
```

Fordert das Tugendfenster eines Charakters an.

<a name="entry-api-uo-reqvirtuesgump-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-reqvirtuesgump-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-reqvirtuesgump-verhalten"></a>
### Verhalten

- RequestVirtuesGump, wenn es einen Spieler gibt, ruft ReplyGump mit gumpID=0x1CD, Button=1 und serial Zeichen auf. Ohne Player gibt es keine Anfrage.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="entry-api-uo-reqvirtuesgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-reqvirtuesgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ReqVirtuesGump");
UO.ReqVirtuesGump();
```

<a name="entry-api-uo-reqvirtuesgump-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert das Tugendfenster eines Charakters an.

```csharp
UO.ReqVirtuesGump();
```

<a name="entry-api-uo-reqvirtuesgump-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- RequestVirtuesGump, wenn es einen Spieler gibt, ruft ReplyGump mit gumpID=0x1CD, Button=1 und serial Zeichen auf. Ohne Player gibt es keine Anfrage.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.ReqVirtuesGump();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-reqvirtuesgump-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.ReqVirtuesGump();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-reqvirtuesgump-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-reqvirtuesgump-uoreqvirtuesgump--uoreqvirtuesgump"></a>
#### `UO.ReqVirtuesGump()` — `UO.ReqVirtuesGump()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a6d8fc3e1551d9d6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump`](DE-Runtime-Helpers-6#helper-6289b0b09ce205e6): `bridge.RequestVirtuesGump()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "reqvirtuesgump": bridge.RequestVirtuesGump(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-requestcontextmenu"></a>

[Українська](UO-Commands-25#entry-api-uo-requestcontextmenu) · [Русский](RU-UO-Commands-26#entry-api-uo-requestcontextmenu) · [English](EN-UO-Commands-20#entry-api-uo-requestcontextmenu) · [Deutsch](DE-UO-Commands-21#entry-api-uo-requestcontextmenu) · [Français](FR-UO-Commands-22#entry-api-uo-requestcontextmenu) · [Italiano](IT-UO-Commands-21#entry-api-uo-requestcontextmenu) · [Español](ES-UO-Commands-21#entry-api-uo-requestcontextmenu) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-requestcontextmenu) · [日本語](JA-UO-Commands-23#entry-api-uo-requestcontextmenu) · [한국어](KO-UO-Commands-22#entry-api-uo-requestcontextmenu)

<a name="entry-api-uo-requestcontextmenu-uorequestcontextmenu"></a>
## UO.RequestContextMenu

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-requestcontextmenu-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RequestContextMenu(object? objID);
```

Fordert das Kontextmenü des Objekts an.

<a name="entry-api-uo-requestcontextmenu-parameter"></a>
### Parameter

- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="entry-api-uo-requestcontextmenu-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-requestcontextmenu-verhalten"></a>
### Verhalten

- Eine ausdrückliche Skriptanforderung benötigt keine Umschalttaste und ignoriert die GUI-Einstellung HoldShiftForContext. Die Antwort separat mit GetContextMenu lesen; es wird kein Eintrag gewählt. Normale GUI-Klicks behalten ihre Umschalttastenprüfung.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="entry-api-uo-requestcontextmenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-requestcontextmenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RequestContextMenu");
UO.RequestContextMenu(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-requestcontextmenu-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert das Kontextmenü des Objekts an.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-requestcontextmenu-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Eine ausdrückliche Skriptanforderung benötigt keine Umschalttaste und ignoriert die GUI-Einstellung HoldShiftForContext. Die Antwort separat mit GetContextMenu lesen; es wird kein Eintrag gewählt. Normale GUI-Klicks behalten ihre Umschalttastenprüfung.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestContextMenu(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-requestcontextmenu-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestContextMenu(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-requestcontextmenu-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-requestcontextmenu-uorequestcontextmenuobjid--uorequestcontextmenuany"></a>
#### `UO.RequestContextMenu(objID)` — `UO.RequestContextMenu(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-64030c7faa9d8334).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`](DE-Runtime-Helpers-D#helper-d8aa8bddee0bd98d): `bridge.RequestContextMenu(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "requestcontextmenu": bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-requeststats"></a>

[Українська](UO-Commands-26#entry-api-uo-requeststats) · [Русский](RU-UO-Commands-26#entry-api-uo-requeststats) · [English](EN-UO-Commands-20#entry-api-uo-requeststats) · [Deutsch](DE-UO-Commands-21#entry-api-uo-requeststats) · [Français](FR-UO-Commands-22#entry-api-uo-requeststats) · [Italiano](IT-UO-Commands-21#entry-api-uo-requeststats) · [Español](ES-UO-Commands-21#entry-api-uo-requeststats) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-requeststats) · [日本語](JA-UO-Commands-23#entry-api-uo-requeststats) · [한국어](KO-UO-Commands-22#entry-api-uo-requeststats)

<a name="entry-api-uo-requeststats-uorequeststats"></a>
## UO.RequestStats

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-requeststats-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RequestStats(object? objID);
```

Fordert den Status des Charakters mit serial an.

<a name="entry-api-uo-requeststats-parameter"></a>
### Parameter

- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="entry-api-uo-requeststats-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-requeststats-verhalten"></a>
### Verhalten

- RequestStats ruft RequestMobileStatus(_world, serial, true) auf. Der Aufruf gibt kein Array von Merkmalen zurück und wartet nicht auf eine Antwort; Auf GetHP/GetStr folgt das Auslesen des lokalen Modells.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="entry-api-uo-requeststats-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-requeststats-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RequestStats");
UO.RequestStats(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-requeststats-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert den Status des Charakters mit serial an.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestStats(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-requeststats-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- RequestStats ruft RequestMobileStatus(_world, serial, true) auf. Der Aufruf gibt kein Array von Merkmalen zurück und wartet nicht auf eine Antwort; Auf GetHP/GetStr folgt das Auslesen des lokalen Modells.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestStats(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-requeststats-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestStats(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-requeststats-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-requeststats-uorequeststatsobjid--uorequeststatsany"></a>
#### `UO.RequestStats(objID)` — `UO.RequestStats(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4a108fd7c54cfdd3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`](DE-Runtime-Helpers-C#helper-c9d10f51d414e453): `bridge.RequestStats(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "requeststats": bridge.RequestStats(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resetprofile"></a>

[Українська](UO-Commands-26#entry-api-uo-resetprofile) · [Русский](RU-UO-Commands-26#entry-api-uo-resetprofile) · [English](EN-UO-Commands-20#entry-api-uo-resetprofile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resetprofile) · [Français](FR-UO-Commands-22#entry-api-uo-resetprofile) · [Italiano](IT-UO-Commands-21#entry-api-uo-resetprofile) · [Español](ES-UO-Commands-21#entry-api-uo-resetprofile) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resetprofile) · [日本語](JA-UO-Commands-23#entry-api-uo-resetprofile) · [한국어](KO-UO-Commands-22#entry-api-uo-resetprofile)

<a name="entry-api-uo-resetprofile-uoresetprofile"></a>
## UO.ResetProfile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-resetprofile-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ResetProfile();
```

Setzt das aktive Profil auf die Standardwerte zurück.

<a name="entry-api-uo-resetprofile-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-resetprofile-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-resetprofile-verhalten"></a>
### Verhalten

- ResetProfile ruft ProfileManager auf.ResetCurrentProfileToDefault; Wenn kein aktives Profil vorhanden ist, wird ein Fehler angezeigt. Ändert lokale Einstellungen, sodass gespeicherte Benutzerwerte möglicherweise verloren gehen.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="entry-api-uo-resetprofile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-resetprofile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ResetProfile");
UO.ResetProfile();
```

<a name="entry-api-uo-resetprofile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Setzt das aktive Profil auf die Standardwerte zurück.

```csharp
UO.ResetProfile();
```

<a name="entry-api-uo-resetprofile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ResetProfile ruft ProfileManager auf.ResetCurrentProfileToDefault; Wenn kein aktives Profil vorhanden ist, wird ein Fehler angezeigt. Ändert lokale Einstellungen, sodass gespeicherte Benutzerwerte möglicherweise verloren gehen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

<a name="entry-api-uo-resetprofile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resetprofile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resetprofile-uoresetprofile--uoresetprofile"></a>
#### `UO.ResetProfile()` — `UO.ResetProfile()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-C#helper-c9cec2dc5efa45f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](DE-Runtime-Helpers-0#helper-0b4cbedf06f0c46b): `bridge.ResetProfile()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resistcold"></a>

[Українська](UO-Commands-26#entry-api-uo-resistcold) · [Русский](RU-UO-Commands-26#entry-api-uo-resistcold) · [English](EN-UO-Commands-20#entry-api-uo-resistcold) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resistcold) · [Français](FR-UO-Commands-22#entry-api-uo-resistcold) · [Italiano](IT-UO-Commands-21#entry-api-uo-resistcold) · [Español](ES-UO-Commands-21#entry-api-uo-resistcold) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resistcold) · [日本語](JA-UO-Commands-23#entry-api-uo-resistcold) · [한국어](KO-UO-Commands-22#entry-api-uo-resistcold)

<a name="entry-api-uo-resistcold-uoresistcold"></a>
## UO.ResistCold

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-resistcold-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ResistCold();
```

Liest das Widerstandsfeld des aktuellen Charakters: kalt.

<a name="entry-api-uo-resistcold-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-resistcold-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-resistcold-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.ColdResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resistcold-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-resistcold-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ResistCold();
UO.Print("ResistCold: " + Convert.ToString(result));
```

<a name="entry-api-uo-resistcold-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.ResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-resistcold-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistCold();
    await Delay(500);
    var after = UO.ResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-resistcold-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resistcold-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resistcold-uoresistcold--uoresistcold"></a>
#### `UO.ResistCold()` — `UO.ResistCold()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistCold]`](DE-Runtime-Helpers-2#helper-23d20c9b3caf4567).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](DE-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resistenergy"></a>

[Українська](UO-Commands-26#entry-api-uo-resistenergy) · [Русский](RU-UO-Commands-26#entry-api-uo-resistenergy) · [English](EN-UO-Commands-20#entry-api-uo-resistenergy) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resistenergy) · [Français](FR-UO-Commands-22#entry-api-uo-resistenergy) · [Italiano](IT-UO-Commands-21#entry-api-uo-resistenergy) · [Español](ES-UO-Commands-21#entry-api-uo-resistenergy) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resistenergy) · [日本語](JA-UO-Commands-23#entry-api-uo-resistenergy) · [한국어](KO-UO-Commands-22#entry-api-uo-resistenergy)

<a name="entry-api-uo-resistenergy-uoresistenergy"></a>
## UO.ResistEnergy

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-resistenergy-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ResistEnergy();
```

Liest das Widerstandsfeld des aktuellen Charakters: Energie.

<a name="entry-api-uo-resistenergy-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-resistenergy-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-resistenergy-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.EnergyResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resistenergy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-resistenergy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ResistEnergy();
UO.Print("ResistEnergy: " + Convert.ToString(result));
```

<a name="entry-api-uo-resistenergy-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.ResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-resistenergy-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistEnergy();
    await Delay(500);
    var after = UO.ResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-resistenergy-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resistenergy-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resistenergy-uoresistenergy--uoresistenergy"></a>
#### `UO.ResistEnergy()` — `UO.ResistEnergy()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistEnergy]`](DE-Runtime-Helpers-2#helper-25fcdaebcdd0153b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](DE-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resistfire"></a>

[Українська](UO-Commands-26#entry-api-uo-resistfire) · [Русский](RU-UO-Commands-26#entry-api-uo-resistfire) · [English](EN-UO-Commands-20#entry-api-uo-resistfire) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resistfire) · [Français](FR-UO-Commands-22#entry-api-uo-resistfire) · [Italiano](IT-UO-Commands-21#entry-api-uo-resistfire) · [Español](ES-UO-Commands-21#entry-api-uo-resistfire) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resistfire) · [日本語](JA-UO-Commands-23#entry-api-uo-resistfire) · [한국어](KO-UO-Commands-22#entry-api-uo-resistfire)

<a name="entry-api-uo-resistfire-uoresistfire"></a>
## UO.ResistFire

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-resistfire-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ResistFire();
```

Liest das Widerstandsfeld des aktuellen Charakters: Feuer.

<a name="entry-api-uo-resistfire-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-resistfire-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-resistfire-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.FireResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resistfire-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-resistfire-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ResistFire();
UO.Print("ResistFire: " + Convert.ToString(result));
```

<a name="entry-api-uo-resistfire-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.ResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-resistfire-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistFire();
    await Delay(500);
    var after = UO.ResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-resistfire-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resistfire-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resistfire-uoresistfire--uoresistfire"></a>
#### `UO.ResistFire()` — `UO.ResistFire()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistFire]`](DE-Runtime-Helpers-9#helper-90f7fbb76b6d9fa1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](DE-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resistphysical"></a>

[Українська](UO-Commands-26#entry-api-uo-resistphysical) · [Русский](RU-UO-Commands-26#entry-api-uo-resistphysical) · [English](EN-UO-Commands-20#entry-api-uo-resistphysical) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resistphysical) · [Français](FR-UO-Commands-22#entry-api-uo-resistphysical) · [Italiano](IT-UO-Commands-21#entry-api-uo-resistphysical) · [Español](ES-UO-Commands-21#entry-api-uo-resistphysical) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resistphysical) · [日本語](JA-UO-Commands-23#entry-api-uo-resistphysical) · [한국어](KO-UO-Commands-22#entry-api-uo-resistphysical)

<a name="entry-api-uo-resistphysical-uoresistphysical"></a>
## UO.ResistPhysical

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-resistphysical-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ResistPhysical();
```

Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.

<a name="entry-api-uo-resistphysical-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-resistphysical-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-resistphysical-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.PhysicalResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PhysicalResistance – Server-Rüstungs-/Statusfeld: Der klassische Server kann die Rüstungsbewertung übertragen, und Regeln mit Widerständen können physischen Widerstand übertragen. API konvertiert nicht von einem zum anderen und berechnet nicht den Prozentsatz der Schadensreduzierung. Armor und physische Aliase lesen dasselbe Feld.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resistphysical-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-resistphysical-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ResistPhysical();
UO.Print("ResistPhysical: " + Convert.ToString(result));
```

<a name="entry-api-uo-resistphysical-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.ResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-resistphysical-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPhysical();
    await Delay(500);
    var after = UO.ResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-resistphysical-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resistphysical-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resistphysical-uoresistphysical--uoresistphysical"></a>
#### `UO.ResistPhysical()` — `UO.ResistPhysical()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistPhysical]`](DE-Runtime-Helpers-8#helper-8e30cdfdb2e0e596).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](DE-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resistpoison"></a>

[Українська](UO-Commands-26#entry-api-uo-resistpoison) · [Русский](RU-UO-Commands-26#entry-api-uo-resistpoison) · [English](EN-UO-Commands-20#entry-api-uo-resistpoison) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resistpoison) · [Français](FR-UO-Commands-22#entry-api-uo-resistpoison) · [Italiano](IT-UO-Commands-21#entry-api-uo-resistpoison) · [Español](ES-UO-Commands-21#entry-api-uo-resistpoison) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resistpoison) · [日本語](JA-UO-Commands-23#entry-api-uo-resistpoison) · [한국어](KO-UO-Commands-22#entry-api-uo-resistpoison)

<a name="entry-api-uo-resistpoison-uoresistpoison"></a>
## UO.ResistPoison

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-resistpoison-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ResistPoison();
```

Liest das Widerstandsfeld des aktuellen Charakters: Gift.

<a name="entry-api-uo-resistpoison-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-resistpoison-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-resistpoison-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.PoisonResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resistpoison-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-resistpoison-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ResistPoison();
UO.Print("ResistPoison: " + Convert.ToString(result));
```

<a name="entry-api-uo-resistpoison-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.ResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-resistpoison-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPoison();
    await Delay(500);
    var after = UO.ResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-resistpoison-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resistpoison-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-resistpoison-uoresistpoison--uoresistpoison"></a>
#### `UO.ResistPoison()` — `UO.ResistPoison()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistPoison]`](DE-Runtime-Helpers-9#helper-9888fd1f6e282d98).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](DE-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-salute"></a>

[Українська](UO-Commands-26#entry-api-uo-salute) · [Русский](RU-UO-Commands-26#entry-api-uo-salute) · [English](EN-UO-Commands-20#entry-api-uo-salute) · [Deutsch](DE-UO-Commands-21#entry-api-uo-salute) · [Français](FR-UO-Commands-22#entry-api-uo-salute) · [Italiano](IT-UO-Commands-21#entry-api-uo-salute) · [Español](ES-UO-Commands-21#entry-api-uo-salute) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-salute) · [日本語](JA-UO-Commands-23#entry-api-uo-salute) · [한국어](KO-UO-Commands-22#entry-api-uo-salute)

<a name="entry-api-uo-salute-uosalute"></a>
## UO.Salute

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-salute-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Salute();
```

Fordert eine Begrüßungsanimation an.

<a name="entry-api-uo-salute-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-salute-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-salute-verhalten"></a>
### Verhalten

- Salute ruft GameActions.EmoteAction("salute") über Invoke auf. Dies ist eine Zeichenaktion, kein UO.Say-Text.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="entry-api-uo-salute-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-salute-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Salute");
UO.Salute();
```

<a name="entry-api-uo-salute-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert eine Begrüßungsanimation an.

```csharp
UO.Salute();
```

<a name="entry-api-uo-salute-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Salute ruft GameActions.EmoteAction("salute") über Invoke auf. Dies ist eine Zeichenaktion, kein UO.Say-Text.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Salute();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-salute-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.Salute();
        UO.Wait(1000);
        UO.Print("Salute requested");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-salute-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-salute-uosalute--uosalute"></a>
#### `UO.Salute()` — `UO.Salute()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#helper-b3399a6a704b1b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`](DE-Runtime-Helpers-8#helper-8bbd2de8d27cc8d9): `bridge.Salute()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "salute": bridge.Salute(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-saveconfig"></a>

[Українська](UO-Commands-26#entry-api-uo-saveconfig) · [Русский](RU-UO-Commands-26#entry-api-uo-saveconfig) · [English](EN-UO-Commands-20#entry-api-uo-saveconfig) · [Deutsch](DE-UO-Commands-21#entry-api-uo-saveconfig) · [Français](FR-UO-Commands-22#entry-api-uo-saveconfig) · [Italiano](IT-UO-Commands-21#entry-api-uo-saveconfig) · [Español](ES-UO-Commands-21#entry-api-uo-saveconfig) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-saveconfig) · [日本語](JA-UO-Commands-23#entry-api-uo-saveconfig) · [한국어](KO-UO-Commands-22#entry-api-uo-saveconfig)

<a name="entry-api-uo-saveconfig-uosaveconfig"></a>
## UO.SaveConfig

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-saveconfig-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SaveConfig();
```

Speichert das aktuelle ClassicUO-Profil.

<a name="entry-api-uo-saveconfig-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-saveconfig-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-saveconfig-verhalten"></a>
### Verhalten

- SaveConfig ruft ProfileManager.SaveCurrentProfile über Invoke auf. Der Befehl schreibt die lokalen Profileinstellungen; Der Pfad wird von ProfileManager übernommen.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="entry-api-uo-saveconfig-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-saveconfig-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SaveConfig");
UO.SaveConfig();
```

<a name="entry-api-uo-saveconfig-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert das aktuelle ClassicUO-Profil.

```csharp
UO.SaveConfig();
```

<a name="entry-api-uo-saveconfig-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- SaveConfig ruft ProfileManager.SaveCurrentProfile über Invoke auf. Der Befehl schreibt die lokalen Profileinstellungen; Der Pfad wird von ProfileManager übernommen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

<a name="entry-api-uo-saveconfig-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-saveconfig-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-saveconfig-uosaveconfig--uosaveconfig"></a>
#### `UO.SaveConfig()` — `UO.SaveConfig()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.SaveConfig`](DE-Runtime-Helpers-D#helper-d550dc34614cab80).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](DE-Runtime-Helpers-5#helper-5a556197256f5342): `bridge.SaveConfig()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-savehotkeys"></a>

[Українська](UO-Commands-26#entry-api-uo-savehotkeys) · [Русский](RU-UO-Commands-26#entry-api-uo-savehotkeys) · [English](EN-UO-Commands-20#entry-api-uo-savehotkeys) · [Deutsch](DE-UO-Commands-21#entry-api-uo-savehotkeys) · [Français](FR-UO-Commands-22#entry-api-uo-savehotkeys) · [Italiano](IT-UO-Commands-21#entry-api-uo-savehotkeys) · [Español](ES-UO-Commands-21#entry-api-uo-savehotkeys) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-savehotkeys) · [日本語](JA-UO-Commands-23#entry-api-uo-savehotkeys) · [한국어](KO-UO-Commands-22#entry-api-uo-savehotkeys)

<a name="entry-api-uo-savehotkeys-uosavehotkeys"></a>
## UO.SaveHotkeys

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-savehotkeys-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SaveHotkeys();
```

Speichert Makros und Hotkeys.

<a name="entry-api-uo-savehotkeys-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-savehotkeys-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-savehotkeys-verhalten"></a>
### Verhalten

- SaveHotkeys ruft _world.Macros.Save über Invoke auf. Die lokale Makrotabelle des aktuellen Profils wird gespeichert.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="entry-api-uo-savehotkeys-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-savehotkeys-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SaveHotkeys");
UO.SaveHotkeys();
```

<a name="entry-api-uo-savehotkeys-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert Makros und Hotkeys.

```csharp
UO.SaveHotkeys();
```

<a name="entry-api-uo-savehotkeys-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- SaveHotkeys ruft _world.Macros.Save über Invoke auf. Die lokale Makrotabelle des aktuellen Profils wird gespeichert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

<a name="entry-api-uo-savehotkeys-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-savehotkeys-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-savehotkeys-uosavehotkeys--uosavehotkeys"></a>
#### `UO.SaveHotkeys()` — `UO.SaveHotkeys()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-3#helper-3a60414d2527c7fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](DE-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-say"></a>

[Українська](UO-Commands-26#entry-api-uo-say) · [Русский](RU-UO-Commands-26#entry-api-uo-say) · [English](EN-UO-Commands-20#entry-api-uo-say) · [Deutsch](DE-UO-Commands-21#entry-api-uo-say) · [Français](FR-UO-Commands-22#entry-api-uo-say) · [Italiano](IT-UO-Commands-21#entry-api-uo-say) · [Español](ES-UO-Commands-21#entry-api-uo-say) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-say) · [日本語](JA-UO-Commands-23#entry-api-uo-say) · [한국어](KO-UO-Commands-22#entry-api-uo-say)

<a name="entry-api-uo-say-uosay"></a>
## UO.Say

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-say-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Say(object? message);
```

Sendet die normale Sprache des Charakters an den Server: zum Beispiel eine Adresse an einen Bankier oder einen Befehl an ein Haustier.

<a name="entry-api-uo-say-parameter"></a>
### Parameter

<a name="entry-api-uo-say-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-say-verhalten"></a>
### Verhalten

- Für die Protokollversion 2.0.0 und höher sendet der Client Unicode-Sprache; für den Älteren - ASCII Rede. Der Name SayU zwingt das alte Protokoll nicht zu Unicode. Ohne explizite Farbe wird SpeechHue des Profils genommen; 0xFFFF in UO.UOSayColor wählt ebenfalls diese Farbe aus. Der Text wird an den Server gesendet, das Skript führt ihn jedoch nicht als Code aus.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-say-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-say-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Say");
UO.Say("bank");
```

<a name="entry-api-uo-say-1-kontaktieren-sie-einen-bankier--direktes-drehbuch"></a>
#### 1. Kontaktieren Sie einen Bankier – direktes Drehbuch

**Parameter und Ablauf:**

- Connected wird vor dem Versand geprüft. Bank ist eine Redewendung, nicht der Name API. Um eine Bank zu eröffnen, benötigen Sie in der Regel einen geeigneten NPC in der Nähe; Wenn der Server eine andere Phrase verwendet, ersetzen Sie diese.

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-say-2-befehl-an-ein-namentlich-ausgewähltes-haustier--skriptfunktion"></a>
#### 2. Befehl an ein namentlich ausgewähltes Haustier – Skriptfunktion

**Parameter und Ablauf:**

- petName ist der Name deines Haustiers, hier Shadow. Es ergibt eine Zeile: Shadow folgt mir. Dies ist ein Befehl an Ihr Haustier, Ihnen zu folgen, und nicht UO.Follow, das Ihren Charakter bewegt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.Say(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-say-3-fragen-sie-die-bank-nur-wenn-sie-überlastet-ist--skriptklasse"></a>
#### 3. Fragen Sie die Bank nur, wenn sie überlastet ist – Skriptklasse

**Parameter und Ablauf:**

- RequestBankIfHeavy prüft die Verbindung und das zuverlässig positive Maximalgewicht. Nur wenn es überlastet ist, sendet es Bank und gibt 1 als Zeichen einer gesendeten Anfrage zurück. 0 – Anfrage nicht gesendet. Dieses Ergebnis gehört dem Assistenten, nicht dem Sprachbefehl.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.Say("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-say-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-say-uosaymessage--uosaystring"></a>
#### `UO.Say(message)` — `UO.Say(String)`

**Parameter:** `message` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](DE-Runtime-Helpers-7#helper-768e8e197d391cd4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](DE-Runtime-Helpers-8#helper-8bd8b705484ddc52): `bridge.Say(message)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


