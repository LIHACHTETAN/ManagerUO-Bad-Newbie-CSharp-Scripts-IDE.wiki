[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Diagnostik und Selbstbeobachtung

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Inspektion von Objekten, Fliesen und Gumpen, Überprüfung von Namen, Parametern und Signaturen API. Das Vorhandensein einer Signatur bestätigt nicht die Möglichkeit einer Spielaktion im aktuellen Zustand.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Help | [UO.Help](DE-UO-Topic-diagnostics-introspection#uo-help) |
| Dump | [UO.Dump](DE-UO-Topic-diagnostics-introspection#uo-dump) |
| Info | [UO.Info](DE-UO-Topic-diagnostics-introspection#uo-info) |
| InfoTile | [UO.InfoTile](DE-UO-Topic-diagnostics-introspection#uo-infotile) |
| InfoGump | [UO.InfoGump](DE-UO-Topic-diagnostics-introspection#uo-infogump) |
| API Name Exists | [UO.ApiNameExists](DE-UO-Topic-diagnostics-introspection#uo-apinameexists) |
| API Signature Exists | [UO.ApiSignatureExists](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists) |
| API Parameter Exists | [UO.ApiParameterExists](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists) |
| Version | [UO.Version](DE-UO-Topic-diagnostics-introspection#uo-version) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Inspektion

[UO.Help](DE-UO-Topic-diagnostics-introspection#uo-help) · [UO.Dump](DE-UO-Topic-diagnostics-introspection#uo-dump) · [UO.Info](DE-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](DE-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.GetInfo](DE-UO-Topic-diagnostics-introspection#uo-getinfo) · [UO.ExtendedInfo](DE-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [UO.InfoTile](DE-UO-Topic-diagnostics-introspection#uo-infotile) · [UO.InfoGump](DE-UO-Topic-diagnostics-introspection#uo-infogump) · [UO.InfoGumps](DE-UO-Topic-diagnostics-introspection#uo-infogumps) · [UO.ApiNameExists](DE-UO-Topic-diagnostics-introspection#uo-apinameexists) · [UO.ApiParameterExists](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [UO.ApiSignatureExists](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [UO.Version](DE-UO-Topic-diagnostics-introspection#uo-version) · [UO.ClientInfo](DE-UO-Topic-diagnostics-introspection#uo-clientinfo)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.InfoGump

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-diagnostics-introspection#uo-infogump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-diagnostics-introspection#uo-apinameexists)

```csharp
return UO.ApiNameExists("UO.GetType");
```

## Vollständige Befehlsreferenz

---

<a name="uo-apinameexists"></a>
## UO.ApiNameExists

[Українська](UO-Topic-diagnostics-introspection#uo-apinameexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apinameexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apinameexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apinameexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apinameexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apinameexists)

<a name="uo-apinameexists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ApiNameExists(object? name);
```

Überprüft die Registrierung des Namens der aufgerufenen nativen Funktion.

<a name="uo-apinameexists-parameter"></a>
### Parameter

- `name` – Obligatorisch string: Der genaue registrierte Name, nicht der aufrufende Ausdruck. Groß- und Kleinschreibung sind nicht wichtig; UO. wird nicht automatisch hinzugefügt. Ein leerer oder unbekannter Name ergibt 0. Benutzerprozeduren werden nicht berücksichtigt.

<a name="uo-apinameexists-rückgabewert"></a>
### Rückgabewert

`int`: `1` bedeutet, dass der Name registriert ist, `0`, dass er nicht registriert ist. Verwende in C# `result != 0` oder `result == 0`. Ein Vergleich von `int` mit `true` oder `false` ist ungültig. Die Registrierung bestätigt keine Serveraktion.

<a name="uo-apinameexists-verhalten"></a>
### Verhalten

<a name="uo-apinameexists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-apinameexists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="uo-apinameexists-1-uoapinameexists--1--direktes-skript"></a>
#### 1. UO.ApiNameExists – 1 – direktes Skript

**Parameter und Ablauf:**

- Das erste Beispiel testet den Spielnamen mit einem expliziten UO. und gibt 1 zurück. Der genaue Name, der getestet wird, und die Anzahl der erforderlichen Argumente sind im Aufruf sichtbar.

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="uo-apinameexists-2-uoapinameexists--2--skriptfunktion"></a>
#### 2. UO.ApiNameExists — 2 — Skriptfunktion

Hier wird nur die Registrierung nativer Namen geprüft. `Convert.ToInt32` ist eine .NET-Methode und kein Eintrag der UO-API; `ApiNameExists` liefert deshalb `0`. Die Methode bleibt in normalem C# verfügbar.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="uo-apinameexists-3-uoapinameexists--3--szenarioklasse"></a>
#### 3. UO.ApiNameExists – 3 – Szenarioklasse

Jedes numerische Ergebnis wird mit `0` verglichen; `&&` verknüpft danach zwei `bool`-Werte. Für diese Namen ist das Ergebnis `false`.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apinameexists-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-apinameexists-uoapinameexistsname--uoapinameexistsstring"></a>
#### `UO.ApiNameExists(name)` — `UO.ApiNameExists(String)`

**Parameter:** `name` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiNameExists`](DE-Runtime-Helpers-0#helper-0b04464a550f85ad).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](DE-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-apiparameterexists"></a>
## UO.ApiParameterExists

[Українська](UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

<a name="uo-apiparameterexists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ApiParameterExists(object? name);
```

Prüft, ob ein Laufzeitwert oder ein benanntes Objekt registriert ist.

<a name="uo-apiparameterexists-parameter"></a>
### Parameter

- `name` – Obligatorisch string: Der genaue registrierte Name, nicht der aufrufende Ausdruck. Groß- und Kleinschreibung sind nicht wichtig; UO. wird nicht automatisch hinzugefügt. Ein leerer oder unbekannter Name ergibt 0. Benutzerprozeduren werden nicht berücksichtigt.

<a name="uo-apiparameterexists-rückgabewert"></a>
### Rückgabewert

`int`: `1` bedeutet, dass der Name registriert ist, `0`, dass er nicht registriert ist. Verwende in C# `result != 0` oder `result == 0`. Ein Vergleich von `int` mit `true` oder `false` ist ungültig. Die Registrierung bestätigt keine Serveraktion.

<a name="uo-apiparameterexists-verhalten"></a>
### Verhalten

<a name="uo-apiparameterexists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-apiparameterexists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="uo-apiparameterexists-1-uoapiparameterexists--1--direktes-skript"></a>
#### 1. UO.ApiParameterExists – 1 – direktes Skript

**Parameter und Ablauf:**

- Das erste Beispiel testet den Spielnamen mit einem expliziten UO. und gibt 1 zurück. Der genaue Name, der getestet wird, und die Anzahl der erforderlichen Argumente sind im Aufruf sichtbar.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="uo-apiparameterexists-2-uoapiparameterexists--2--skriptfunktion"></a>
#### 2. UO.ApiParameterExists — 2 — Skriptfunktion

Der registrierte Selektor `backpack` wird geprüft und liefert `1`. Dabei werden weder C#-Methodenparameter noch die Existenz eines Rucksacks in der Spielwelt geprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="uo-apiparameterexists-3-uoapiparameterexists--3--szenarioklasse"></a>
#### 3. UO.ApiParameterExists – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Das dritte Beispiel enthält eine vollständige Hilfsfunktion. Es vergleicht die entfernte Kurzform oder nicht unterstützte Arität mit der verfügbaren Form. Die Parameter Name, First, Second und Count bleiben Namen/Zähler unverändert. Das Ergebnis ist 0 für Anrufprüfungen und 0:1 für Wertprüfungen.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apiparameterexists-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-apiparameterexists-uoapiparameterexistsname--uoapiparameterexistsstring"></a>
#### `UO.ApiParameterExists(name)` — `UO.ApiParameterExists(String)`

**Parameter:** `name` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`](DE-Runtime-Helpers-5#helper-5a06539c0d471ef3).
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](DE-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ApiParameterExists(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.Length == 0)

                return 0;



            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))

                return 1;



            return metadata.IntrinsicVariableExists(value) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-apisignatureexists"></a>
## UO.ApiSignatureExists

[Українська](UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

<a name="uo-apisignatureexists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ApiSignatureExists(object? name, object? argumentCount);
```

Testet die Registrierung eines Namens mit der angegebenen Anzahl von Argumenten.

<a name="uo-apisignatureexists-parameter"></a>
### Parameter

- `name` – Obligatorisch string: Der genaue registrierte Name, nicht der aufrufende Ausdruck. Groß- und Kleinschreibung sind nicht wichtig; UO. wird nicht automatisch hinzugefügt. Ein leerer oder unbekannter Name ergibt 0. Benutzerprozeduren werden nicht berücksichtigt.
- `argumentCount` – Erforderlicher int: die Gesamtzahl der Positionsargumente, einschließlich der optionalen, die explizit übergeben werden. Eine negative oder nicht unterstützte Menge ergibt 0. Die Typen der Argumente selbst werden nicht überprüft.

<a name="uo-apisignatureexists-rückgabewert"></a>
### Rückgabewert

`int`: `1` bedeutet, dass der Name registriert ist, `0`, dass er nicht registriert ist. Verwende in C# `result != 0` oder `result == 0`. Ein Vergleich von `int` mit `true` oder `false` ist ungültig. Die Registrierung bestätigt keine Serveraktion.

<a name="uo-apisignatureexists-verhalten"></a>
### Verhalten

<a name="uo-apisignatureexists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-apisignatureexists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="uo-apisignatureexists-1-uoapisignatureexists--1--direktes-skript"></a>
#### 1. UO.ApiSignatureExists – 1 – direktes Skript

**Parameter und Ablauf:**

- Das erste Beispiel testet den Spielnamen mit einem expliziten UO. und gibt 1 zurück. Der genaue Name, der getestet wird, und die Anzahl der erforderlichen Argumente sind im Aufruf sichtbar.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="uo-apisignatureexists-2-uoapisignatureexists--2--skriptfunktion"></a>
#### 2. UO.ApiSignatureExists — 2 — Skriptfunktion

Die Formen von `UO.FindType` mit einem und mit null Argumenten werden geprüft. Das Ergebnis ist die Zeichenfolge `"1:0"`; die Form ohne Argumente ist nicht registriert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="uo-apisignatureexists-3-uoapisignatureexists--3--szenarioklasse"></a>
#### 3. UO.ApiSignatureExists – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Das dritte Beispiel enthält eine vollständige Hilfsfunktion. Es vergleicht die entfernte Kurzform oder nicht unterstützte Arität mit der verfügbaren Form. Die Parameter Name, First, Second und Count bleiben Namen/Zähler unverändert. Das Ergebnis ist 0 für Anrufprüfungen und 0:1 für Wertprüfungen.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apisignatureexists-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-apisignatureexists-uoapisignatureexistsname-argumentcount--uoapisignatureexistsstringinteger"></a>
#### `UO.ApiSignatureExists(name, argumentCount)` — `UO.ApiSignatureExists(String,Integer)`

**Parameter:** `name` (String), `argumentCount` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`](DE-Runtime-Helpers-3#helper-300ad5ea123b474b).
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](DE-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](DE-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientinfo"></a>
## UO.ClientInfo

[Українська](UO-Topic-diagnostics-introspection#uo-clientinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-clientinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-clientinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-clientinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-clientinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-clientinfo)

<a name="uo-clientinfo-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ClientInfo();
```

Liest kurze Informationen über den laufenden Client.

<a name="uo-clientinfo-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clientinfo-rückgabewert"></a>
### Rückgabewert

Array aus drei string: [0] – Produktname, [1] – Version des laufenden Clients, [2] – Client-Verzeichnis. Die Indizes beginnen mit 0. Dies ist weder die Zeichenfolge JSON noch ein Wörterbuch.

<a name="uo-clientinfo-verhalten"></a>
### Verhalten

- Daten werden von RuntimeProductName, RuntimeProductVersion und ClientPath gelesen. Der Befehl ändert nichts und sendet nichts an den Server.
- Verwenden Sie ArrayLength vor der Indizierung in einer allgemeinen Hilfsfunktion. Verwechseln Sie Client-Informationen nicht mit Charakterstatistiken oder Serverversionen.
- Liest Informationen über den aktuellen ClassicUO-Client.

<a name="uo-clientinfo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clientinfo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clientinfo-1-lesen-sie-alle-drei-felder--direktes-skript"></a>
#### 1. Lesen Sie alle drei Felder – direktes Skript

**Parameter und Ablauf:**

- 0 – Produkt, 1 – Version, 2 – Katalog. Der Versionswert wird beim Start übernommen; im Beispiel ist es nicht behoben.

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="uo-clientinfo-2-schleife-durch-array--skriptfunktion"></a>
#### 2. Schleife durch Array – Skriptfunktion

**Parameter und Ablauf:**

- ArrayLength gibt die Anzahl der Felder zurück. Der letzte gültige Index ist gleich der Länge minus 1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientinfo-3-komplette-client-signatur-abruffunktion--skriptklasse"></a>
#### 3. Komplette Client-Signatur-Abruffunktion – Skriptklasse

**Parameter und Ablauf:**

- ClientCaption gibt eine Zeichenfolge mit Titel und Version zurück. Das ursprüngliche Array wird nicht verändert.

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientinfo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clientinfo-uoclientinfo--uoclientinfo"></a>
#### `UO.ClientInfo()` — `UO.ClientInfo()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f163501b231ae31c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](DE-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](DE-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](DE-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clientinfo":

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(bridge.RuntimeProductName),

                        new InjectionValue(bridge.RuntimeProductVersion),

                        new InjectionValue(bridge.ClientPath)

                    });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dump"></a>
## UO.Dump

[Українська](UO-Topic-diagnostics-introspection#uo-dump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-dump) · [English](EN-UO-Topic-diagnostics-introspection#uo-dump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-dump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-dump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-dump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-dump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-dump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-dump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-dump)

<a name="uo-dump-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Dump();
void UO.Dump(object? @object);
```

Druckt einen Diagnose-Snapshot eines dem Client bekannten Objekts.

<a name="uo-dump-parameter"></a>
### Parameter

- `object` – Optional serial/Link. Ohne Argument wird „bridge.LastTarget“ verwendet.

<a name="uo-dump-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-dump-verhalten"></a>
### Verhalten

- Die Nachricht enthält serial als 0xXXXXXXXX, Name, graphic/type, hue und X/Y/Z. Die Felder werden aus dem lokalen Modell gelesen; Ein fehlendes Objekt führt zu einem leeren Namen und Nullfeldern. Der Befehl fordert nicht die neuesten Servereigenschaften an.

<a name="uo-dump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-dump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="uo-dump-1-schnappschuss-des-letzten-ziels--direktes-skript"></a>
#### 1. Schnappschuss des letzten Ziels – direktes Skript

**Parameter und Ablauf:**

- Ein fehlendes Argument bedeutet LastTarget.

```csharp
UO.Dump();
```

<a name="uo-dump-2-selbstaufnahme--skriptfunktion"></a>
#### 2. Selbstaufnahme – Skriptfunktion

**Parameter und Ablauf:**

- Alle Felder sind spezifisch für Ihren eigenen Charakter.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Dump("self");
    return null;
}
```

<a name="uo-dump-3-schnappschuss-des-geprüften-objekts--skriptklasse"></a>
#### 3. Schnappschuss des geprüften Objekts – Skriptklasse

**Parameter und Ablauf:**

- Die Exists-Prüfung trennt ein fehlendes Modell von einem Objekt mit Nullfeldern.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dump-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-dump-uodump--uodump"></a>
#### `UO.Dump()` — `UO.Dump()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<a name="uo-dump-uodumpobject--uodumpany"></a>
#### `UO.Dump(object)` — `UO.Dump(Any)`

**Parameter:** `object` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-extendedinfo"></a>
## UO.ExtendedInfo

[Українська](UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-extendedinfo)

<a name="uo-extendedinfo-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ExtendedInfo();
```

Gibt vier Felder der aktuellen Clientverbindungskonfiguration zurück.

<a name="uo-extendedinfo-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-extendedinfo-rückgabewert"></a>
### Rückgabewert

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="uo-extendedinfo-verhalten"></a>
### Verhalten

- Die Reihenfolge der Felder ist festgelegt. ClientPath und CurrentProfilePath sind Clientpfade. GameServerAddress und GameServerPort lesen globale Einstellungen.GlobalSettings.IP/Port: Dies ist die konfigurierte Adresse, die nicht die tatsächliche Peer-Manager-Sitzung überprüft. Die Liste enthält kein Passwort und fordert den Server nicht zur Eingabe von Informationen auf. Vor der Auswahl eines Profils/einer Verbindung sind Leerwerte möglich.

<a name="uo-extendedinfo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-extendedinfo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extendedinfo-1-ausgabefelder--direktskript"></a>
#### 1. Ausgabefelder – Direktskript

**Parameter und Ablauf:**

- Das Array enthält gemischte Typen, daher wird Convert.ToString verwendet.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-extendedinfo-2-adresse-und-port-drucken--skriptfunktion"></a>
#### 2. Adresse und Port drucken – Skriptfunktion

**Parameter und Ablauf:**

- Die Indizes 2 und 3 sind die Adresse und der Port.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="uo-extendedinfo-3-profilpfad-lesen--skriptklasse"></a>
#### 3. Profilpfad lesen – Skriptklasse

**Parameter und Ablauf:**

- Index 1 – CurrentProfilePath, nicht ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-extendedinfo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-extendedinfo-uoextendedinfo--uoextendedinfo"></a>
#### `UO.ExtendedInfo()` — `UO.ExtendedInfo()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-6a2694280753a353).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](DE-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](DE-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](DE-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](DE-Runtime-Helpers-7#helper-7e99ac1c31c5224d): `bridge.GameServerPort`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getinfo"></a>
## UO.GetInfo

[Українська](UO-Topic-diagnostics-introspection#uo-getinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-getinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-getinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-getinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-getinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-getinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-getinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-getinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-getinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-getinfo)

<a name="uo-getinfo-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetInfo(object? arg);
```

Gibt den Zeichennamen nur für die genaue Zeichenauswahl zurück.

<a name="uo-getinfo-parameter"></a>
### Parameter

- `arg` - string. Der genaue Wert von Zeichenaufrufen unter Berücksichtigung der Groß-/Kleinschreibung GetName("self"); Alle anderen Werte werden nicht erkannt.

<a name="uo-getinfo-rückgabewert"></a>
### Rückgabewert

string – der Name Ihres Charakters für Charakter; String-Literal UNKNOWN für alle anderen Argumente. Wenn kein Zeichen vorhanden ist, ist der Name möglicherweise leer.

<a name="uo-getinfo-verhalten"></a>
### Verhalten

- Beim Vergleich StringComparison.Ordinal wird die Groß-/Kleinschreibung beachtet. Es wird nur die Zeichenauswahl unterstützt. Der Befehl stellt keine Netzwerkanfragen: Er liest den Namen aus dem lokalen Zeichenmodell. Fenster FillInfoWindow wird separat gesteuert.

<a name="uo-getinfo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getinfo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetInfo("character");
UO.Print("GetInfo: " + Convert.ToString(result));
```

<a name="uo-getinfo-1-charaktername--direktes-skript"></a>
#### 1. Charaktername – direktes Skript

**Parameter und Ablauf:**

- Das genaue Zeichenliteral lautet self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

<a name="uo-getinfo-2-anderer-fall--skriptfunktion"></a>
#### 2. Anderer Fall – Skriptfunktion

**Parameter und Ablauf:**

- Das Zeichen stimmt nicht überein und gibt UNKNOWN zurück.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

<a name="uo-getinfo-3-unbekannter-selektor--skriptklasse"></a>
#### 3. Unbekannter Selektor – Skriptklasse

**Parameter und Ablauf:**

- Das Profil wird von dieser Implementierung nicht unterstützt.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getinfo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getinfo-uogetinfoarg--uogetinfostring"></a>
#### `UO.GetInfo(arg)` — `UO.GetInfo(String)`

**Parameter:** `arg` (String)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetInfo`](DE-Runtime-Helpers-F#helper-f4bc12154782bfdc).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](DE-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private string GetInfo(string arg)

        {

            if (arg.Equals("character", StringComparison.Ordinal))

                return GetName("self");



            return "UNKNOWN";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-help"></a>
## UO.Help

[Українська](UO-Topic-diagnostics-introspection#uo-help) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-help) · [English](EN-UO-Topic-diagnostics-introspection#uo-help) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-help) · [Français](FR-UO-Topic-diagnostics-introspection#uo-help) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-help) · [Español](ES-UO-Topic-diagnostics-introspection#uo-help) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-help) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-help) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-help)

<a name="uo-help-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Help();
```

<a name="uo-help-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-help-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-help-verhalten"></a>
### Verhalten

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="uo-help-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-help-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Help");
UO.Help();
```

<a name="uo-help-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Zeigt einen lokalen Hinweis zu C# IDE.

```csharp
UO.Help();
```

<a name="uo-help-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias zeigt eine Zeile über UO.*, das konfigurierte Chat-Präfix und Optionen > C# IDE > Manuell über SystemMessage an. Es wird keine Hilfeanfrage an den Server gesendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Help();
    UO.OpenIDE();
    return null;
}
```

<a name="uo-help-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-help-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-help-uohelp--uohelp"></a>
#### `UO.Help()` — `UO.Help()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-F#helper-f515f9c3254e6c2f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "help": SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual."); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-info"></a>
## UO.Info

## C#-Signaturen

```csharp
string UO.Info();
string UO.Info(object? serial);
string UO.Info(object? type, object? x, object? y);
string UO.Info(object? type, object? x, object? y, object? z);
```

### Verhalten und Ergebnis

Info-Abfragen geben Daten an das Skript zurück und öffnen bei vorhandenem Spielfenster zusätzlich eine Tabelle mit getrennten Feldern und Werten, Trennlinien, Auswahl, Ctrl+C und Scrollen. Ohne Renderer werden keine Fenster erstellt. Nur dem Client bekannte Daten sind verfügbar.

Info untersucht Gegenstände oder Charaktere; InfoTile Land und Statics; InfoGump ein Serverfenster; InfoGumps alle aktiven Serverfenster. Info und InfoTile ohne Argumente bieten im Spielfenster ein Ziel an. Ohne Fenster sind serial oder Koordinaten erforderlich; der Rückgabetext ohne Argumente ist die Zielaufforderung.

### Parameter

- `serial` — Seriennummer des Objekts oder gespeicherter Alias.
- `type` — Grafik-ID; -1 steht für jeden Typ an der Position.
- `x` — X-Weltkoordinate.
- `y` — Y-Weltkoordinate.
- `z` — Z-Höhe; die Kurzform verwendet 0.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

### Chatbefehle

```text
#info
#UO.Info id 0x40001234
#info type 0x0EED
#info xy 1450 1690
#info type 0x0EED xy 1450 1690 0
```

### Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

### 1

```csharp
string report = UO.Info(0x40001234);
UO.Print(report);
```

### 2

```csharp
string InspectSelf() => UO.Info("self");
UO.Print(InspectSelf());
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
{
    string report = UO.Info(serial);
    UO.Print(report);
}
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.Info(0x40001234);
        api.Print(report);
    }
}
```

### Interne Aufrufe

```text
CSharpGameApi.Info
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Info
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-info-c-signaturen"></a>
<a name="uo-info-parameter"></a>
<a name="uo-info-rückgabewert"></a>
<a name="uo-info-verhalten"></a>
<a name="uo-info-eigenständige-c-skripte"></a>
<a name="uo-info-einfaches-beispiel"></a>
<a name="uo-info-1-angaben-zu-ihrer-person-aus-dem-drehbuch--direktskript"></a>
<a name="uo-info-2-überprüfen-sie-benanntes-objekt--skriptfunktion"></a>
<a name="uo-info-3-letztes-ziel-und-separate-lesung-type--szenarioklasse"></a>
<a name="uo-info-implementierung-des-befehls"></a>
<a name="uo-info-uoinfo--uoinfo"></a>
<a name="uo-info-uoinfoobject--uoinfoany"></a>

---

<a name="uo-infocolor"></a>
## UO.InfoColor

## C#-Signaturen

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

### Verhalten und Ergebnis

Info-Abfragen geben Daten an das Skript zurück und öffnen bei vorhandenem Spielfenster zusätzlich eine Tabelle mit getrennten Feldern und Werten, Trennlinien, Auswahl, Ctrl+C und Scrollen. Ohne Renderer werden keine Fenster erstellt. Nur dem Client bekannte Daten sind verfügbar.

Info untersucht Gegenstände oder Charaktere; InfoTile Land und Statics; InfoGump ein Serverfenster; InfoGumps alle aktiven Serverfenster. Info und InfoTile ohne Argumente bieten im Spielfenster ein Ziel an. Ohne Fenster sind serial oder Koordinaten erforderlich; der Rückgabetext ohne Argumente ist die Zielaufforderung.

### Parameter

- `serial` — Seriennummer des Objekts oder gespeicherter Alias.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

### Chatbefehle

```text
#infocolor 0x40001234
```

### Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

### 1

```csharp
UO.Print(UO.InfoColor(0x40001234));
```

### 2

```csharp
string report = UO.InfoColor();
UO.Print(report);
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Print(UO.InfoColor(serial));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoColor(0x40001234));
    }
}
```

### Interne Aufrufe

```text
CSharpGameApi.InfoColor
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoColor
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infocolor-c-signaturen"></a>
<a name="uo-infocolor-parameter"></a>
<a name="uo-infocolor-rückgabewert"></a>
<a name="uo-infocolor-verhalten"></a>
<a name="uo-infocolor-eigenständige-c-skripte"></a>
<a name="uo-infocolor-einfaches-beispiel"></a>
<a name="uo-infocolor-1-direkter-aufruf--direktes-skript"></a>
<a name="uo-infocolor-2-explizite-option--skriptfunktion"></a>
<a name="uo-infocolor-3-vollständige-hilfsfunktion--skriptklasse"></a>
<a name="uo-infocolor-implementierung-des-befehls"></a>
<a name="uo-infocolor-uoinfocolor--uoinfocolor"></a>
<a name="uo-infocolor-uoinfocolorobject--uoinfocolorany"></a>

---

<a name="uo-infogump"></a>
## UO.InfoGump

## C#-Signaturen

```csharp
string UO.InfoGump();
string UO.InfoGump(object? gump);
```

### Verhalten und Ergebnis

Info-Abfragen geben Daten an das Skript zurück und öffnen bei vorhandenem Spielfenster zusätzlich eine Tabelle mit getrennten Feldern und Werten, Trennlinien, Auswahl, Ctrl+C und Scrollen. Ohne Renderer werden keine Fenster erstellt. Nur dem Client bekannte Daten sind verfügbar.

InfoGump() sowie InfoGump last / Info Gump Last Gump lesen das letzte aktive Serverfenster. Eine ID wählt ein bestimmtes Fenster. Der Inspektor ersetzt das letzte Server-gump nicht. InfoGumps liefert die Liste und öffnet bei angehängtem Renderer ihre Tabelle.

### Parameter

- `gump` — Serverfenster-ID oder Index; -1 wählt das letzte aktive.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

### Chatbefehle

```text
#infogump
#infogump last
#info gump last gump
#infogump 0x12345678
```

### Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

### 1

```csharp
string report = UO.InfoGump();
UO.Print(report);
```

### 2

```csharp
UO.Print(UO.InfoGump(0x12345678));
```

### 3

```csharp
string ReadLatestWindow() => UO.InfoGump();
UO.Print(ReadLatestWindow());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.InfoGump();
        api.Print(report);
    }
}
```

### Interne Aufrufe

```text
CSharpGameApi.InfoGump
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGump
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infogump-c-signaturen"></a>
<a name="uo-infogump-parameter"></a>
<a name="uo-infogump-rückgabewert"></a>
<a name="uo-infogump-verhalten"></a>
<a name="uo-infogump-eigenständige-c-skripte"></a>
<a name="uo-infogump-einfaches-beispiel"></a>
<a name="uo-infogump-1-inspektor-öffnen--direktes-skript"></a>
<a name="uo-infogump-2-entdecken-sie-spezifische-id---skriptfunktionen"></a>
<a name="uo-infogump-3-sehen-sie-sich-die-liste-und-dann-ein-bestimmtes-fenster-an--eine-skriptklasse"></a>
<a name="uo-infogump-implementierung-des-befehls"></a>
<a name="uo-infogump-uoinfogump--uoinfogump"></a>
<a name="uo-infogump-uoinfogumpgump--uoinfogumpany"></a>

---

<a name="uo-infogumps"></a>
## UO.InfoGumps

## C#-Signaturen

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

### Verhalten und Ergebnis

Info-Abfragen geben Daten an das Skript zurück und öffnen bei vorhandenem Spielfenster zusätzlich eine Tabelle mit getrennten Feldern und Werten, Trennlinien, Auswahl, Ctrl+C und Scrollen. Ohne Renderer werden keine Fenster erstellt. Nur dem Client bekannte Daten sind verfügbar.

InfoGump() sowie InfoGump last / Info Gump Last Gump lesen das letzte aktive Serverfenster. Eine ID wählt ein bestimmtes Fenster. Der Inspektor ersetzt das letzte Server-gump nicht. InfoGumps liefert die Liste und öffnet bei angehängtem Renderer ihre Tabelle.

### Parameter

- `gump` — Serverfenster-ID oder Index; -1 wählt das letzte aktive.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

### Chatbefehle

```text
#infogumps
```

### Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

### 1

```csharp
UO.Print(UO.InfoGumps());
```

### 2

```csharp
string report = UO.InfoGumps(0x12345678);
UO.Print(report);
```

### 3

```csharp
string ReadAllWindows() => UO.InfoGumps();
UO.Print(ReadAllWindows());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoGumps());
    }
}
```

### Interne Aufrufe

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infogumps-c-signaturen"></a>
<a name="uo-infogumps-parameter"></a>
<a name="uo-infogumps-rückgabewert"></a>
<a name="uo-infogumps-verhalten"></a>
<a name="uo-infogumps-eigenständige-c-skripte"></a>
<a name="uo-infogumps-einfaches-beispiel"></a>
<a name="uo-infogumps-1-inspektor-öffnen--direktes-skript"></a>
<a name="uo-infogumps-2-entdecken-sie-spezifische-id---skriptfunktionen"></a>
<a name="uo-infogumps-3-sehen-sie-sich-die-liste-und-dann-ein-bestimmtes-fenster-an--eine-skriptklasse"></a>
<a name="uo-infogumps-implementierung-des-befehls"></a>
<a name="uo-infogumps-uoinfogumps--uoinfogumps"></a>
<a name="uo-infogumps-uoinfogumpsgump--uoinfogumpsany"></a>

---

<a name="uo-infotile"></a>
## UO.InfoTile

## C#-Signaturen

```csharp
string UO.InfoTile();
string UO.InfoTile(object? x);
string UO.InfoTile(object? x, object? y);
string UO.InfoTile(object? x, object? y, object? map);
string UO.InfoTile(object? type, object? x, object? y, object? z);
string UO.InfoTile(object? type, object? x, object? y, object? z, object? map);
```

### Verhalten und Ergebnis

Info-Abfragen geben Daten an das Skript zurück und öffnen bei vorhandenem Spielfenster zusätzlich eine Tabelle mit getrennten Feldern und Werten, Trennlinien, Auswahl, Ctrl+C und Scrollen. Ohne Renderer werden keine Fenster erstellt. Nur dem Client bekannte Daten sind verfügbar.

Info untersucht Gegenstände oder Charaktere; InfoTile Land und Statics; InfoGump ein Serverfenster; InfoGumps alle aktiven Serverfenster. Info und InfoTile ohne Argumente bieten im Spielfenster ein Ziel an. Ohne Fenster sind serial oder Koordinaten erforderlich; der Rückgabetext ohne Argumente ist die Zielaufforderung.

### Parameter

- `map` — Kartennummer; sonst aktuelle Karte.
- `type` — Grafik-ID; -1 steht für jeden Typ an der Position.
- `x` — X-Weltkoordinate.
- `y` — Y-Weltkoordinate.
- `z` — Z-Höhe; die Kurzform verwendet 0.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

### Chatbefehle

```text
#infotile
#info tile xy 1450 1690
#infotile 1450 1690 0
#infotile type 0x0EED 1450 1690 0 0
```

### Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

### 1

```csharp
UO.Print(UO.InfoTile(1450, 1690));
```

### 2

```csharp
string report = UO.InfoTile(1450, 1690, 0);
UO.Print(report);
```

### 3

```csharp
UO.Print(UO.InfoTile(0x0EED, 1450, 1690, 0, 0));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoTile(1450, 1690));
    }
}
```

### Interne Aufrufe

```text
CSharpGameApi.InfoTile
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoTile
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infotile-c-signaturen"></a>
<a name="uo-infotile-parameter"></a>
<a name="uo-infotile-rückgabewert"></a>
<a name="uo-infotile-verhalten"></a>
<a name="uo-infotile-eigenständige-c-skripte"></a>
<a name="uo-infotile-einfaches-beispiel"></a>
<a name="uo-infotile-1-der-boden-unter-der-figur--direktes-drehbuch"></a>
<a name="uo-infotile-2-eine-bestimmte-zelle-ist-eine-skriptfunktion"></a>
<a name="uo-infotile-3-benachbarte-zelle-entlang-x--szenarioklasse"></a>
<a name="uo-infotile-implementierung-des-befehls"></a>
<a name="uo-infotile-uoinfotile--uoinfotile"></a>
<a name="uo-infotile-uoinfotilex--uoinfotileany"></a>
<a name="uo-infotile-uoinfotilex-y--uoinfotileanyany"></a>

---

<a name="uo-version"></a>
## UO.Version

[Українська](UO-Topic-diagnostics-introspection#uo-version) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-version) · [English](EN-UO-Topic-diagnostics-introspection#uo-version) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-version) · [Français](FR-UO-Topic-diagnostics-introspection#uo-version) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-version) · [Español](ES-UO-Topic-diagnostics-introspection#uo-version) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-version) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-version) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-version)

<a name="uo-version-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Version();
```

Druckt den Namen und die Laufzeitversion des Produkts.

<a name="uo-version-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-version-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-version-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias gibt Bridge.RuntimeProductName und Bridge.RuntimeProductVersion über SystemMessage aus. Dies ist eine Protokollzeichenfolge, nicht die zurückgegebene Versionsnummer.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="uo-version-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-version-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Version");
UO.Version();
```

<a name="uo-version-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Druckt den Namen und die Laufzeitversion des Produkts.

```csharp
UO.Version();
```

<a name="uo-version-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias gibt Bridge.RuntimeProductName und Bridge.RuntimeProductVersion über SystemMessage aus. Dies ist eine Protokollzeichenfolge, nicht die zurückgegebene Versionsnummer.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Version();
    UO.Help();
    return null;
}
```

<a name="uo-version-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-version-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-version-uoversion--uoversion"></a>
#### `UO.Version()` — `UO.Version()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-00ae4218cfb47a48).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](DE-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](DE-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
