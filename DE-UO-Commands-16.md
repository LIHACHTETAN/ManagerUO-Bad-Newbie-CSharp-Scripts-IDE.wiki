# UO-Befehle 16

<a name="entry-api-uo-help"></a>

[Українська](UO-Commands-19#entry-api-uo-help) · [Русский](RU-UO-Commands-19#entry-api-uo-help) · [English](EN-UO-Commands-15#entry-api-uo-help) · [Deutsch](DE-UO-Commands-16#entry-api-uo-help) · [Français](FR-UO-Commands-16#entry-api-uo-help) · [Italiano](IT-UO-Commands-15#entry-api-uo-help) · [Español](ES-UO-Commands-15#entry-api-uo-help) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-help) · [日本語](JA-UO-Commands-17#entry-api-uo-help) · [한국어](KO-UO-Commands-16#entry-api-uo-help)

<a name="entry-api-uo-help-uohelp"></a>
## UO.Help

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-help-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Help();
```

<a name="entry-api-uo-help-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-help-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-help-verhalten"></a>
### Verhalten

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="entry-api-uo-help-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-help-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Help");
UO.Help();
```

<a name="entry-api-uo-help-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Zeigt einen lokalen Hinweis zu C# IDE.

```csharp
UO.Help();
```

<a name="entry-api-uo-help-2-explizite-option--skriptfunktion"></a>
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

<a name="entry-api-uo-help-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="entry-api-uo-help-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-help-uohelp--uohelp"></a>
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


<a name="entry-api-uo-helprequest"></a>

[Українська](UO-Commands-19#entry-api-uo-helprequest) · [Русский](RU-UO-Commands-19#entry-api-uo-helprequest) · [English](EN-UO-Commands-15#entry-api-uo-helprequest) · [Deutsch](DE-UO-Commands-16#entry-api-uo-helprequest) · [Français](FR-UO-Commands-16#entry-api-uo-helprequest) · [Italiano](IT-UO-Commands-15#entry-api-uo-helprequest) · [Español](ES-UO-Commands-15#entry-api-uo-helprequest) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-helprequest) · [日本語](JA-UO-Commands-17#entry-api-uo-helprequest) · [한국어](KO-UO-Commands-16#entry-api-uo-helprequest)

<a name="entry-api-uo-helprequest-uohelprequest"></a>
## UO.HelpRequest

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-helprequest-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.HelpRequest();
```

Fordert das Server-Hilfemenü an.

<a name="entry-api-uo-helprequest-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-helprequest-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-helprequest-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility ruft HelpRequest auf, das GameActions.RequestHelp über Invoke sendet. Der Inhalt des Menüs wird vom Server bestimmt.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="entry-api-uo-helprequest-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-helprequest-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="entry-api-uo-helprequest-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert das Server-Hilfemenü an.

```csharp
UO.HelpRequest();
```

<a name="entry-api-uo-helprequest-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility ruft HelpRequest auf, das GameActions.RequestHelp über Invoke sendet. Der Inhalt des Menüs wird vom Server bestimmt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-helprequest-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-helprequest-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-helprequest-uohelprequest--uohelprequest"></a>
#### `UO.HelpRequest()` — `UO.HelpRequest()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4f826a5e374c9f15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](DE-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hex2int"></a>

[Українська](UO-Commands-19#entry-api-uo-hex2int) · [Русский](RU-UO-Commands-19#entry-api-uo-hex2int) · [English](EN-UO-Commands-15#entry-api-uo-hex2int) · [Deutsch](DE-UO-Commands-16#entry-api-uo-hex2int) · [Français](FR-UO-Commands-16#entry-api-uo-hex2int) · [Italiano](IT-UO-Commands-15#entry-api-uo-hex2int) · [Español](ES-UO-Commands-16#entry-api-uo-hex2int) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hex2int) · [日本語](JA-UO-Commands-17#entry-api-uo-hex2int) · [한국어](KO-UO-Commands-16#entry-api-uo-hex2int)

<a name="entry-api-uo-hex2int-uohex2int"></a>
## UO.Hex2Int

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-hex2int-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Hex2Int(object? value);
```

Konvertiert einen numerischen Wert oder numerischen Text in int.

<a name="entry-api-uo-hex2int-parameter"></a>
### Parameter

- `value` — int, double, double-Text oder Hex-Text mit 0x. Leerzeichen an den Rändern und am Schild sind erlaubt. Alias-Strings „self“/“lasttarget“ sind hier nicht erlaubt.

<a name="entry-api-uo-hex2int-rückgabewert"></a>
### Rückgabewert

int mit 32 Bits; hex 0xFFFFFFFF ergibt -1. double wird mit einer Bereichsprüfung auf Null gekürzt. Array und null in NumberConversions.ToInt ergibt 0.

<a name="entry-api-uo-hex2int-verhalten"></a>
### Verhalten

- Trotz des Namens wird Dezimaltext akzeptiert. Ungültiger Text ergibt FormatException, nicht unterstützter Typ ergibt InvalidCastException; Überlauf double – Konvertierungsfehler.
- Die umgekehrte Formatierung ist UO.Int2Hex. Eine Transformation beweist nicht die Existenz eines Objekts.

<a name="entry-api-uo-hex2int-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-hex2int-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Hex2Int("0x40001234");
UO.Print("Hex2Int: " + Convert.ToString(result));
```

<a name="entry-api-uo-hex2int-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Konvertiert einen numerischen Wert oder numerischen Text in int.

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

<a name="entry-api-uo-hex2int-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Trotz des Namens wird Dezimaltext akzeptiert. Ungültiger Text ergibt FormatException, nicht unterstützter Typ ergibt InvalidCastException; Überlauf double – Konvertierungsfehler.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

<a name="entry-api-uo-hex2int-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die umgekehrte Formatierung ist UO.Int2Hex. Eine Transformation beweist nicht die Existenz eines Objekts.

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
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hex2int-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-hex2int-uohex2intvalue--uohex2intany"></a>
#### `UO.Hex2Int(value)` — `UO.Hex2Int(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Hex2Int`](DE-Runtime-Helpers-A#helper-a02791b3a003926a).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Hex2Int(InjectionValue value) => NumberConversions.ToInt(value);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hidden"></a>

[Українська](UO-Commands-19#entry-api-uo-hidden) · [Русский](RU-UO-Commands-19#entry-api-uo-hidden) · [English](EN-UO-Commands-15#entry-api-uo-hidden) · [Deutsch](DE-UO-Commands-16#entry-api-uo-hidden) · [Français](FR-UO-Commands-16#entry-api-uo-hidden) · [Italiano](IT-UO-Commands-15#entry-api-uo-hidden) · [Español](ES-UO-Commands-16#entry-api-uo-hidden) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hidden) · [日本語](JA-UO-Commands-17#entry-api-uo-hidden) · [한국어](KO-UO-Commands-16#entry-api-uo-hidden)

<a name="entry-api-uo-hidden-uohidden"></a>
## UO.Hidden

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-hidden-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Hidden();
int UO.Hidden(object? id);
```

Testet die Tarnung des Charakters.

<a name="entry-api-uo-hidden-parameter"></a>
### Parameter

- `id` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="entry-api-uo-hidden-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsHidden, 0 hat keine Flagge oder mobile fehlt. Dies ist eine Serverflagge, keine Sichtbarkeit hinter einer Wand.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-hidden-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.

<a name="entry-api-uo-hidden-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-hidden-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Hidden();
UO.Print("Hidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-hidden-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.Hidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hidden-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Hidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hidden-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
#### 3. Beachten Sie eine Änderung in einer halben Sekunde – Skriptklasse

**Parameter und Ablauf:**

- Zwei Aufrufe ohne Argumente lesen self, UO.Wait(500) setzt 500 Millisekunden. Zwei Bilder werden verglichen; Zwischenübergänge können übersprungen werden. Es gibt kein endloses Warten.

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
        var before = UO.Hidden();
        await Delay(500);
        var after = UO.Hidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hidden-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-hidden-uohidden--uohidden"></a>
#### `UO.Hidden()` — `UO.Hidden()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](DE-Runtime-Helpers-6#helper-6c9510d369830259).
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](DE-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0): `Hidden("self")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Hidden() => Hidden("self");
```

<a name="entry-api-uo-hidden-uohiddenid--uohiddeninteger"></a>
#### `UO.Hidden(id)` — `UO.Hidden(Integer)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](DE-Runtime-Helpers-F#helper-fb1ebcc94971dab1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](DE-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => bridge.Hidden(id);
```

<a name="entry-api-uo-hidden-uohiddenid--uohiddenstring"></a>
#### `UO.Hidden(id)` — `UO.Hidden(String)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](DE-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0).
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](DE-Runtime-Helpers-F#helper-fb1ebcc94971dab1): `Hidden(GetObject(idText))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(idText)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Hidden(string idText) => Hidden(GetObject(idText));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-highjournal"></a>

[Українська](UO-Commands-19#entry-api-uo-highjournal) · [Русский](RU-UO-Commands-19#entry-api-uo-highjournal) · [English](EN-UO-Commands-15#entry-api-uo-highjournal) · [Deutsch](DE-UO-Commands-16#entry-api-uo-highjournal) · [Français](FR-UO-Commands-16#entry-api-uo-highjournal) · [Italiano](IT-UO-Commands-15#entry-api-uo-highjournal) · [Español](ES-UO-Commands-16#entry-api-uo-highjournal) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-highjournal) · [日本語](JA-UO-Commands-17#entry-api-uo-highjournal) · [한국어](KO-UO-Commands-16#entry-api-uo-highjournal)

<a name="entry-api-uo-highjournal-uohighjournal"></a>
## UO.HighJournal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-highjournal-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.HighJournal();
```

Gibt den maximal verfügbaren Protokollindex zurück.

<a name="entry-api-uo-highjournal-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-highjournal-rückgabewert"></a>
### Rückgabewert
int: -1 wenn das Magazin leer ist; andernfalls ist die Anzahl der gespeicherten Datensätze minus 1 der Index des ältesten verfügbaren Datensatzes. Journal/GetJournal verwenden Nullindizes vom neuen zum alten Datensatz; ein positives Ergebnis InJournal verwendet eine andere Einzelzählung.

<a name="entry-api-uo-highjournal-verhalten"></a>
### Verhalten

- Neue Nachrichten und Aufräumarbeiten verändern die Grenzen. Die Reihenfolge hier ist Journal(0) vom neuen Eintrag zum alten Eintrag.

<a name="entry-api-uo-highjournal-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-highjournal-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.HighJournal();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-highjournal-1-auf-einträge-prüfen--direktes-skript"></a>
#### 1. Auf Einträge prüfen – direktes Skript

**Parameter und Ablauf:**

- Eine negative Grenze bedeutet einen leeren Puffer.
- Wenn der Puffer nicht leer ist, liest Journal(0) einen neuen Eintrag.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-highjournal-2-anzahl-der-verfügbaren-zeilen--skriptfunktion"></a>
#### 2. Anzahl der verfügbaren Zeilen – Skriptfunktion

**Parameter und Ablauf:**

- HighJournal=-1, wenn das Protokoll leer ist, also total=0. LowJournal beschreibt die untere Grenze, nicht die Anzahl der Zeilen.
- Dies ist die Gesamtzahl der lokal gespeicherten Zeilen; LineCount bezieht sich auf die letzte Suche.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.HighJournal() + 1;
    UO.Print("Rows: " + Convert.ToString(total));
    return null;
}
```

<a name="entry-api-uo-highjournal-3-zeile-am-rand-lesen--skriptklasse"></a>
#### 3. Zeile am Rand lesen – Skriptklasse

**Parameter und Ablauf:**

- Der Index wird direkt an Journal übergeben, ohne dass eins abgezogen wird.
- Der Index kann sich mit eingehenden Nachrichten verschieben; Der Puffer wird zwischen Aufrufen nicht eingefroren.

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
        var index = UO.HighJournal();
        if (Truth(index >= 0))
        {
            var text = UO.Journal(index);
            UO.Print(text);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-highjournal-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-highjournal-uohighjournal--uohighjournal"></a>
#### `UO.HighJournal()` — `UO.HighJournal()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-d9c13e4475dd62d7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](DE-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignore"></a>

[Українська](UO-Commands-19#entry-api-uo-ignore) · [Русский](RU-UO-Commands-19#entry-api-uo-ignore) · [English](EN-UO-Commands-15#entry-api-uo-ignore) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignore) · [Français](FR-UO-Commands-16#entry-api-uo-ignore) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignore) · [Español](ES-UO-Commands-16#entry-api-uo-ignore) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignore) · [日本語](JA-UO-Commands-17#entry-api-uo-ignore) · [한국어](KO-UO-Commands-16#entry-api-uo-ignore)

<a name="entry-api-uo-ignore-uoignore"></a>
## UO.Ignore

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-ignore-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Ignore(object? objID);
void UO.Ignore(object? id, object? stateValue);
```

Fügt serial zur normalen Such-Ignorierungsliste hinzu oder entfernt sie daraus.

<a name="entry-api-uo-ignore-parameter"></a>
### Parameter

- `id` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `stateValue` – Optionaler Modus. Die Zahl 0 schaltet aus, eine Zahl ungleich Null schaltet ein. Die Zeilen „off“, „false“ (Groß- und Kleinschreibung wird nicht beachtet) und genau „0“ sind ausgeschaltet; Jede andere Zeile enthält. Ohne Modusargument - hinzufügen.

<a name="entry-api-uo-ignore-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-ignore-verhalten"></a>
### Verhalten

- Ignore(id) ruft Bridge.Ignore(serial) auf, wodurch serial zu State.IgnoredSerials hinzugefügt wird. Ignore(id,stateValue) wählt Ignore oder Unignore aus. Jede nicht leere Zeichenfolge kann nicht als wahr betrachtet werden: Die aufgelisteten Escape-Wörter werden separat verarbeitet.
- Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter vom Typ AddIgnoreList werden separat gespeichert.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-ignore-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-ignore-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Ignore");
UO.Ignore("lasttarget");
```

<a name="entry-api-uo-ignore-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fügt serial zur normalen Such-Ignorierungsliste hinzu oder entfernt sie daraus.

```csharp
UO.Ignore("lasttarget");
```

<a name="entry-api-uo-ignore-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ignore(id) ruft Bridge.Ignore(serial) auf, wodurch serial zu State.IgnoredSerials hinzugefügt wird. Ignore(id,stateValue) wählt Ignore oder Unignore aus. Jede nicht leere Zeichenfolge kann nicht als wahr betrachtet werden: Die aufgelisteten Escape-Wörter werden separat verarbeitet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

<a name="entry-api-uo-ignore-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter vom Typ AddIgnoreList werden separat gespeichert.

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
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignore-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-ignore-uoignoreobjid--uoignoreany"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Any)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7548cbe7e24542d9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](DE-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-ignore-uoignoreobjid--uoignoreinteger"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Integer)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](DE-Runtime-Helpers-6#helper-648ab5d0b9c490ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](DE-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => bridge.Ignore(id);
```

<a name="entry-api-uo-ignore-uoignoreobjid--uoignorestring"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(String)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](DE-Runtime-Helpers-F#helper-f539198b3c3c5dc6).
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](DE-Runtime-Helpers-6#helper-648ab5d0b9c490ae): `Ignore(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Ignore(string id) => Ignore(GetObject(id));
```

<a name="entry-api-uo-ignore-uoignoreid-statevalue--uoignoreanyany"></a>
#### `UO.Ignore(id, stateValue)` — `UO.Ignore(Any,Any)`

**Parameter:** `id` (Any), `stateValue` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](DE-Runtime-Helpers-C#helper-c16646f8f796896c).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](DE-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](DE-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(serial)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Ignore(InjectionValue id, InjectionValue stateValue)

        {

            int serial = GetObject(id);

            bool enabled = stateValue.Kind != InjectionValueKind.String

                ? NumberConversions.ToInt(stateValue) != 0

                : !stateValue.String.Equals("off", StringComparison.OrdinalIgnoreCase)

                    && !stateValue.String.Equals("false", StringComparison.OrdinalIgnoreCase)

                    && stateValue.String != "0";



            if (enabled)

                bridge.Ignore(serial);

            else

                bridge.Unignore(serial);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignoredistancecheck"></a>

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck"></a>
<a name="entry-api-uo-ignoredistancecheck-uoignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-ignoredistancecheck)

[Українська](UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignoredistancecheck)

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-signatures"></a>
<a name="entry-api-uo-ignoredistancecheck-c-signaturen"></a>
### C#-Signaturen

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-purpose"></a>
<a name="entry-api-uo-ignoredistancecheck-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — lokale Entfernungsprüfung überspringen.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-parameters"></a>
<a name="entry-api-uo-ignoredistancecheck-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-returns"></a>
<a name="entry-api-uo-ignoredistancecheck-rückgabewert"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-ownership"></a>
<a name="entry-api-uo-ignoredistancecheck-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-behavior"></a>
<a name="entry-api-uo-ignoredistancecheck-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Das Flag überspringt entsprechende lokale Entfernungsprüfungen beim Aufheben/Ziehen und Follow. Es lädt keine unbekannten Objekte; `DropCheckCoord` und Serverprüfungen gelten weiter.

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-examples"></a>
<a name="entry-api-uo-ignoredistancecheck-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-chat"></a>
<a name="entry-api-uo-ignoredistancecheck-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-related"></a>
<a name="entry-api-uo-ignoredistancecheck-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)


<a name="entry-api-uo-ignoreoff"></a>

[Українська](UO-Commands-19#entry-api-uo-ignoreoff) · [Русский](RU-UO-Commands-19#entry-api-uo-ignoreoff) · [English](EN-UO-Commands-15#entry-api-uo-ignoreoff) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignoreoff) · [Français](FR-UO-Commands-16#entry-api-uo-ignoreoff) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignoreoff) · [Español](ES-UO-Commands-16#entry-api-uo-ignoreoff) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignoreoff) · [日本語](JA-UO-Commands-17#entry-api-uo-ignoreoff) · [한국어](KO-UO-Commands-16#entry-api-uo-ignoreoff)

<a name="entry-api-uo-ignoreoff-uoignoreoff"></a>
## UO.IgnoreOff

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-ignoreoff-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.IgnoreOff(object? objID);
```

Entfernt einen serial aus der normalen Ignorierliste.

<a name="entry-api-uo-ignoreoff-parameter"></a>
### Parameter

- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="entry-api-uo-ignoreoff-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-ignoreoff-verhalten"></a>
### Verhalten

- Bridge.Unignore entfernt ID aus State.IgnoredSerials. Andere serial- und benannte AddIgnoreList-Filter werden nicht gelöscht; Gegenstände werden nicht aus der Welt entfernt.
- Lokale Änderung des Suchfilters; Pakete werden nicht gesendet.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-ignoreoff-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-ignoreoff-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.IgnoreOff");
UO.IgnoreOff(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-ignoreoff-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Entfernt einen serial aus der normalen Ignorierliste.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.IgnoreOff(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ignoreoff-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.Unignore entfernt ID aus State.IgnoredSerials. Andere serial- und benannte AddIgnoreList-Filter werden nicht gelöscht; Gegenstände werden nicht aus der Welt entfernt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.IgnoreOff(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ignoreoff-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Lokale Änderung des Suchfilters; Pakete werden nicht gesendet.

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
            UO.IgnoreOff(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignoreoff-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-ignoreoff-uoignoreoffobjid--uoignoreoffany"></a>
#### `UO.IgnoreOff(objID)` — `UO.IgnoreOff(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-773dbe2e8f23effc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](DE-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignorereset"></a>

[Українська](UO-Commands-19#entry-api-uo-ignorereset) · [Русский](RU-UO-Commands-19#entry-api-uo-ignorereset) · [English](EN-UO-Commands-15#entry-api-uo-ignorereset) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignorereset) · [Français](FR-UO-Commands-16#entry-api-uo-ignorereset) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignorereset) · [Español](ES-UO-Commands-16#entry-api-uo-ignorereset) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignorereset) · [日本語](JA-UO-Commands-17#entry-api-uo-ignorereset) · [한국어](KO-UO-Commands-16#entry-api-uo-ignorereset)

<a name="entry-api-uo-ignorereset-uoignorereset"></a>
## UO.IgnoreReset

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-ignorereset-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.IgnoreReset();
```

Löscht die normale Liste der ignorierten serial.

<a name="entry-api-uo-ignorereset-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-ignorereset-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-ignorereset-verhalten"></a>
### Verhalten

- Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der gesamten Bridge-Sitzung hinzugefügt wurden.
- Löscht nicht den Namen AddIgnoreList, löscht keine Objekte und setzt die Ergebnisse von FindType nicht zurück.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-ignorereset-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-ignorereset-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.IgnoreReset");
UO.IgnoreReset();
```

<a name="entry-api-uo-ignorereset-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht die normale Liste der ignorierten serial.

```csharp
UO.IgnoreReset();
```

<a name="entry-api-uo-ignorereset-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der gesamten Bridge-Sitzung hinzugefügt wurden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

<a name="entry-api-uo-ignorereset-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Löscht nicht den Namen AddIgnoreList, löscht keine Objekte und setzt die Ergebnisse von FindType nicht zurück.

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignorereset-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-ignorereset-uoignorereset--uoignorereset"></a>
#### `UO.IgnoreReset()` — `UO.IgnoreReset()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](DE-Runtime-Helpers-5#helper-54efd6ebcecd42b1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`](DE-Runtime-Helpers-B#helper-be6aa4f1671a990d): `bridge.IgnoreReset()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => bridge.IgnoreReset();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignorestaminacheck"></a>

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck"></a>
<a name="entry-api-uo-ignorestaminacheck-uoignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-ignorestaminacheck)

[Українська](UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignorestaminacheck)

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-signatures"></a>
<a name="entry-api-uo-ignorestaminacheck-c-signaturen"></a>
### C#-Signaturen

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-purpose"></a>
<a name="entry-api-uo-ignorestaminacheck-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — lokale Ausdauerschwelle überspringen.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-parameters"></a>
<a name="entry-api-uo-ignorestaminacheck-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-returns"></a>
<a name="entry-api-uo-ignorestaminacheck-rückgabewert"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `true`.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-ownership"></a>
<a name="entry-api-uo-ignorestaminacheck-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-behavior"></a>
<a name="entry-api-uo-ignorestaminacheck-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Für diesen Lauf setzt true `moveCheckStamina=0`, false setzt 1. Das Durchqueren von Figuren nutzt den eigenen Schwellwert `moveThroughNPC`; GUI IgnoreStamina ersetzt ihn nicht. Der Server kann Bewegung ablehnen.

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-examples"></a>
<a name="entry-api-uo-ignorestaminacheck-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-chat"></a>
<a name="entry-api-uo-ignorestaminacheck-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-related"></a>
<a name="entry-api-uo-ignorestaminacheck-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)


<a name="entry-api-uo-injournal"></a>

[Українська](UO-Commands-19#entry-api-uo-injournal) · [Русский](RU-UO-Commands-19#entry-api-uo-injournal) · [English](EN-UO-Commands-15#entry-api-uo-injournal) · [Deutsch](DE-UO-Commands-16#entry-api-uo-injournal) · [Français](FR-UO-Commands-16#entry-api-uo-injournal) · [Italiano](IT-UO-Commands-16#entry-api-uo-injournal) · [Español](ES-UO-Commands-16#entry-api-uo-injournal) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-injournal) · [日本語](JA-UO-Commands-17#entry-api-uo-injournal) · [한국어](KO-UO-Commands-16#entry-api-uo-injournal)

<a name="entry-api-uo-injournal-uoinjournal"></a>
## UO.InJournal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-injournal-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.InJournal(object? pattern);
int UO.InJournal(object? pattern, object? maxLinesOrIgnoreCase);
int UO.InJournal(object? pattern, object? serial, object? color);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime, object? newestOnly);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime, object? newestOnly, object? caseSensitive);
```

Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.

<a name="entry-api-uo-injournal-parameter"></a>
### Parameter

- `pattern` – Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `maxLinesOrIgnoreCase` – Nur die Form von zwei Argumenten: -1 – das gesamte verfügbare Protokoll, ohne Berücksichtigung der Groß-/Kleinschreibung; 0 – keine Leitungen prüfen; positive Zahl – prüfen Sie nicht mehr als diese Anzahl der letzten Zeilen, Groß-/Kleinschreibung beachten. Andere negative Werte sind auf 0 begrenzt.
- `serial` – Das dritte und die folgenden Argumente enthalten die erweiterte Form. Das zweite Argument dieser Form ist der numerische serial des Nachrichtenautors, nicht graphic/type. -1 deaktiviert den Filter; 0 wählt serial=0. Ein Hex-String, der eine Zahl enthält, wird ebenfalls in eine Zahl umgewandelt; Der Objektaliasname ist hier nicht zulässig.
- `color` – Das dritte Argument der erweiterten Form ist numerisch UO hue; -1 oder 0xFFFF deaktiviert den Filter. 0 wählt hue=0. Das ist nicht RGB.
- `startTime` – Optionales Startlabel Now(), int in Millisekunden. Bei einem positiven endTime bedeutet der Wert startTime=0 den Beginn der Ausführung. Fehlen beide Markierungen/nicht positiv, gibt es keinen Zeitfilter.
- `endTime` – Optionales Endlabel Now(), int in Millisekunden. Abwesend oder 0 – aktuelle Uhrzeit. Die Reihenfolge der positiven Grenzen ist nicht von Bedeutung. Die Zukunftsbezeichnung ist auf die aktuelle Zeit beschränkt.
- `newestOnly` – Optional bool, Standard false. true stoppt die Suche nach der ersten Übereinstimmung; LineCount dann 0 oder 1. false zählt alle übereinstimmenden Zeilen und wählt immer noch die neueste aus.
- `caseSensitive` – Optionale erweiterte Form bool, Standard false. Bei true wird die Groß-/Kleinschreibung beachtet. Bei einem Nur-Muster-Formular hingegen muss immer die Groß-/Kleinschreibung beachtet werden.

<a name="entry-api-uo-injournal-rückgabewert"></a>
### Rückgabewert
int: 0 – es gibt keine passende Linie; Eine positive Zahl ist die Position des neuesten übereinstimmenden Eintrags, gezählt vom Ende des gesamten Protokolls, beginnend mit 1. Dabei handelt es sich nicht um die Anzahl der Übereinstimmungen oder die Anzahl der Musteralternativen. Für den Nullindex verwenden Sie LineIndex/GetFoundedTextIndex, für die Anzahl der Übereinstimmungen verwenden Sie LineCount, für die alternative Zahl verwenden Sie GetFoundedTextID. Nachfolgende neue Nachrichten können den Index ändern, die gespeicherten Felder des ausgewählten Datensatzes bleiben jedoch verfügbar.

<a name="entry-api-uo-injournal-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Die Suche erwartet keinen neuen Text. Das leere Muster im aktuellen InJournal passt zu jeder Zeichenfolge, gibt ID jedoch keine Alternative; Um nach Zeichenfolgen zu suchen, verwenden Sie HighJournal/LowJournal.
- Die Form mit zwei Argumenten gibt den Grenzwert/Fall an, nicht serial. Für serial ist es zwingend erforderlich, auch Farbe zu übergeben. Ein Ein-Argument SetJournalLine kann den Suchbereich einschränken.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() stellt den Host der aktuellen Ausführung bereit: Dies ist eine ganzzahlige Anzahl von Millisekunden derselben nativen Uhr, die das Protokoll verwendet. Ersetzen Sie es nicht durch Environment.TickCount, Unix-Zeit oder Ihre eigene Stoppuhr: Der Ursprung wird anders sein. Rufen Sie in einem normalen .cs/.csproj-Programm context.Now() für die übergebenen CSharpScriptGlobals auf.

<a name="entry-api-uo-injournal-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-injournal-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.InJournal("You see");
UO.Print("InJournal: " + Convert.ToString(result));
```

<a name="entry-api-uo-injournal-1-prüfen-sie-die-groß--und-kleinschreibung-der-nachricht--direktes-skript"></a>
#### 1. Prüfen Sie die Groß- und Kleinschreibung der Nachricht – direktes Skript

**Parameter und Ablauf:**

- Muster=Sie sehen, es handelt sich um eine Teilzeichenfolge. Die Groß-/Kleinschreibung ist wichtig. „found=0“ bedeutet „abwesend“.
- Der Text wird aus dem gefundenen Eintrag kopiert; Das Eintreffen einer neuen Nachricht ersetzt diese nicht.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-2-bei-mehrfachauswahl-wird-die-groß-kleinschreibung-nicht-beachtet--skriptfunktion"></a>
#### 2. Bei Mehrfachauswahl wird die Groß-/Kleinschreibung nicht beachtet – Skriptfunktion

**Parameter und Ablauf:**

- Das zweite Argument -1 entfernt die Zeilenbeschränkung und deaktiviert die Groß-/Kleinschreibung.
- Ergebnis=0 für Erfolg, 1 für fehlgeschlagen; Dies ist die Nummer der Alternative, nicht die ID des Sprechers.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-3-überprüfen-sie-nur-die-letzten-zwanzig-zeilen--skriptklasse"></a>
#### 3. Überprüfen Sie nur die letzten zwanzig Zeilen – Skriptklasse

**Parameter und Ablauf:**

- 20 – maximale Anzahl der zu prüfenden Zeilen, Groß-/Kleinschreibung ist wichtig. Übereinstimmungen – die Anzahl der übereinstimmenden Zeilen im überprüften Bereich.
- gefunden enthält die Position plus 1, keine Übereinstimmungen. Das Schreiben von Diagnosetext kann ebenfalls zum Protokoll hinzugefügt werden.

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
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

<a name="entry-api-uo-injournal-4-alle-erweiterten-optionen--direktes-skript"></a>
#### 4. Alle erweiterten Optionen – direktes Skript

**Parameter und Ablauf:**

- serial=0x00001234 – Beispiel des Autors, Farbe=0x0044 – hue. Durch reale Werte ersetzen. gestartet/endTime – Millisekundenmarkierungen.
- true stoppt die Suche in der ersten Zeile; Bei false wird die Groß-/Kleinschreibung nicht beachtet. 350 ms separat wartend, InJournal wartet nicht selbst.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-5-nur-nach-zeit-filtern--skriptfunktion"></a>
#### 5. Nur nach Zeit filtern – Skriptfunktion

**Parameter und Ablauf:**

- serial=-1 und color=-1 deaktivieren beide Filter. Zwei Markierungen begrenzen die Zeit.
- newestOnly und caseSensitive entfallen: false und false. Ohne Übereinstimmung wird 0 zurückgegeben.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-injournal-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-injournal-uoinjournalpattern--uoinjournalany"></a>
#### `UO.InJournal(pattern)` — `UO.InJournal(Any)`

**Parameter:** `pattern` (Any/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-63120908418238ad).
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](DE-Runtime-Helpers-0#helper-09adaceb2be61ed2): `InJournal(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

<a name="entry-api-uo-injournal-uoinjournalpattern--uoinjournalstring"></a>
#### `UO.InJournal(pattern)` — `UO.InJournal(String)`

**Parameter:** `pattern` (Any/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](DE-Runtime-Helpers-0#helper-09adaceb2be61ed2).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalCore`](DE-Runtime-Helpers-B#helper-be348883783d5ef9): `InJournalCore(pattern, -1, ignoreCase: false)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern)

            => InJournalCore(pattern, -1, ignoreCase: false);
```

<a name="entry-api-uo-injournal-uoinjournalpattern-maxlinesorignorecase--uoinjournalstringinteger"></a>
#### `UO.InJournal(pattern, maxLinesOrIgnoreCase)` — `UO.InJournal(String,Integer)`

**Parameter:** `pattern` (String), `maxLinesOrIgnoreCase` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](DE-Runtime-Helpers-6#helper-68c36f19cb529c1a).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalCore`](DE-Runtime-Helpers-B#helper-be348883783d5ef9): `InJournalCore(pattern, maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase), ignoreCase: maxLinesOrIgnoreCase == -1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern, int maxLinesOrIgnoreCase)

            => InJournalCore(pattern,

                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),

                ignoreCase: maxLinesOrIgnoreCase == -1);
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color--uoinjournalanyanyany"></a>
#### `UO.InJournal(pattern, serial, color)` — `UO.InJournal(Any,Any,Any)`

**Parameter:** `pattern` (Any), `serial` (Any), `color` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](DE-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](DE-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime--uoinjournalanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime)` — `UO.InJournal(Any,Any,Any,Any)`

**Parameter:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](DE-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](DE-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime--uoinjournalanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime)` — `UO.InJournal(Any,Any,Any,Any,Any)`

**Parameter:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](DE-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](DE-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime-newestonly--uoinjournalanyanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime, newestOnly)` — `UO.InJournal(Any,Any,Any,Any,Any,Any)`

**Parameter:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any), `newestOnly` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](DE-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](DE-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime-newestonly-casesensitive--uoinjournalanyanyanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime, newestOnly, caseSensitive)` — `UO.InJournal(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any), `newestOnly` (Any), `caseSensitive` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](DE-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](DE-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-injournalbetweentimes"></a>

[Українська](UO-Commands-19#entry-api-uo-injournalbetweentimes) · [Русский](RU-UO-Commands-19#entry-api-uo-injournalbetweentimes) · [English](EN-UO-Commands-15#entry-api-uo-injournalbetweentimes) · [Deutsch](DE-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Français](FR-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Italiano](IT-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Español](ES-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-injournalbetweentimes) · [日本語](JA-UO-Commands-17#entry-api-uo-injournalbetweentimes) · [한국어](KO-UO-Commands-16#entry-api-uo-injournalbetweentimes)

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimes"></a>
## UO.InJournalBetweenTimes

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-injournalbetweentimes-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.InJournalBetweenTimes(object? pattern, object? startTime);
int UO.InJournalBetweenTimes(object? pattern, object? startTime, object? endTime);
int UO.InJournalBetweenTimes(object? pattern, object? startTime, object? endTime, object? limit);
```

Sucht nach einer Zeichenfolge zwischen zwei Ausführungszeitstempeln und speichert den neuesten übereinstimmenden Eintrag.

<a name="entry-api-uo-injournalbetweentimes-parameter"></a>
### Parameter

- `pattern` – Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `startTime` – Obligatorische Bezeichnung Now(): int Millisekunden ab dem Start der Laufzeit. 0 – Beginn der Ausführung. Dabei handelt es sich nicht um das Alter des Datensatzes oder das Bruchdatum LineTime.
- `endTime` – Optionale Now()-Endbezeichnung. Wenn es weggelassen wird oder nicht positiv ist, wird die aktuelle Zeit verwendet. Positive Grenzen können in umgekehrter Reihenfolge übermittelt werden; Die zukünftige Grenze ist auf die aktuelle Zeit begrenzt.
- `limit` – Optionales viertes Argument: -1 – keine Einschränkung und keine Berücksichtigung der Groß-/Kleinschreibung; positive Zahl – maximale Zeilenzahl im Intervall, Groß-/Kleinschreibung beachten; 0 und negative Werte außer -1 – Zeichenfolgen werden nicht überprüft.

<a name="entry-api-uo-injournalbetweentimes-rückgabewert"></a>
### Rückgabewert
int: 0 – es gibt keine passende Linie; Eine positive Zahl ist die Position des neuesten übereinstimmenden Eintrags, gezählt vom Ende des gesamten Protokolls, beginnend mit 1. Dabei handelt es sich nicht um die Anzahl der Übereinstimmungen oder die Anzahl der Musteralternativen. Für den Nullindex verwenden Sie LineIndex/GetFoundedTextIndex, für die Anzahl der Übereinstimmungen verwenden Sie LineCount, für die alternative Zahl verwenden Sie GetFoundedTextID. Nachfolgende neue Nachrichten können den Index ändern, die gespeicherten Felder des ausgewählten Datensatzes bleiben jedoch verfügbar.

<a name="entry-api-uo-injournalbetweentimes-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Bei Formularen mit zwei oder drei Argumenten muss die Groß-/Kleinschreibung beachtet werden. Ränder sind enthalten. Durch die Berechnung des Intervalls wird das Skript nicht angehalten.
- Übergeben Sie hier ganze Beschriftungen an Now(). LineTime gibt eine andere Einheit zurück. Primärverzeichnis: .

Now() stellt den Host der aktuellen Ausführung bereit: Dies ist eine ganzzahlige Anzahl von Millisekunden derselben nativen Uhr, die das Protokoll verwendet. Ersetzen Sie es nicht durch Environment.TickCount, Unix-Zeit oder Ihre eigene Stoppuhr: Der Ursprung wird anders sein. Rufen Sie in einem normalen .cs/.csproj-Programm context.Now() für die übergebenen CSharpScriptGlobals auf.

<a name="entry-api-uo-injournalbetweentimes-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-injournalbetweentimes-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.InJournalBetweenTimes("You see", 0, Now());
UO.Print("InJournalBetweenTimes: " + Convert.ToString(result));
```

<a name="entry-api-uo-injournalbetweentimes-1-nachrichten-nach-aktion-prüfen--direktes-skript"></a>
#### 1. Nachrichten nach Aktion prüfen – direktes Skript

**Parameter und Ablauf:**

- Der gestartete Wert wird bis UseSkill gespeichert. endTime weggelassen – bis zum aktuellen Zeitpunkt; „hidden“ ist ein Beispiel für serverseitigen Text.
- Der Fall wird berücksichtigt. Die Nachricht stellt keinen Beweis für den aktuellen Status dar; UO.Hidden() liest den Status des Charakters.

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournalbetweentimes-2-festes-intervall-ab-start--skriptfunktion"></a>
#### 2. Festes Intervall ab Start – Skriptfunktion

**Parameter und Ablauf:**

- startTime=0 — Beginn der Ausführung; beendet – gespeicherte Endbezeichnung in Millisekunden.
- Neue Nachrichten nach dem Ende werden nicht berücksichtigt. Auch alte Datensätze vor der Laufzeit liegen außerhalb des Intervalls.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-injournalbetweentimes-3-alternativen-ohne-berücksichtigung-von-intervallen-und-groß-kleinschreibung--skriptklasse"></a>
#### 3. Alternativen ohne Berücksichtigung von Intervallen und Groß-/Kleinschreibung – Skriptklasse

**Parameter und Ablauf:**

- Der letzte -1 entfernt die Zeilenbegrenzung und deaktiviert die Groß-/Kleinschreibung. Das dritte Argument ist die Endbezeichnung, nicht die Verzögerung.
- Ergebnis ID: 0 für Erfolg, 1 für fehlgeschlagen. Überprüfung gefunden > 0 ist erforderlich.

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
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-injournalbetweentimes-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime--uoinjournalbetweentimesanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime)` — `UO.InJournalBetweenTimes(Any,Any)`

**Parameter:** `pattern` (Any/String), `startTime` (Any/Integer)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime--uoinjournalbetweentimesstringinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime)` — `UO.InJournalBetweenTimes(String,Integer)`

**Parameter:** `pattern` (Any/String), `startTime` (Any/Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-0#helper-0c02891ca0c0f4fa).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](DE-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`](DE-Runtime-Helpers-8#helper-8d396f97bf6e0f77): `CurrentJournalTime()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime)

            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime--uoinjournalbetweentimesanyanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime)` — `UO.InJournalBetweenTimes(Any,Any,Any)`

**Parameter:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime--uoinjournalbetweentimesstringintegerinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime)` — `UO.InJournalBetweenTimes(String,Integer,Integer)`

**Parameter:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-B#helper-b775a713963ea1f5).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](DE-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)

            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime-limit--uoinjournalbetweentimesanyanyanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime, limit)` — `UO.InJournalBetweenTimes(Any,Any,Any,Any)`

**Parameter:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer), `limit` (Any/Integer)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime-limit--uoinjournalbetweentimesstringintegerintegerinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime, limit)` — `UO.InJournalBetweenTimes(String,Integer,Integer,Integer)`

**Parameter:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer), `limit` (Any/Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](DE-Runtime-Helpers-D#helper-dbe2274817a55478).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](DE-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

            => InJournalBetweenTimesCore(pattern, startTime, endTime,

                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-inparty"></a>

[Українська](UO-Commands-19#entry-api-uo-inparty) · [Русский](RU-UO-Commands-19#entry-api-uo-inparty) · [English](EN-UO-Commands-15#entry-api-uo-inparty) · [Deutsch](DE-UO-Commands-16#entry-api-uo-inparty) · [Français](FR-UO-Commands-16#entry-api-uo-inparty) · [Italiano](IT-UO-Commands-16#entry-api-uo-inparty) · [Español](ES-UO-Commands-16#entry-api-uo-inparty) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-inparty) · [日本語](JA-UO-Commands-17#entry-api-uo-inparty) · [한국어](KO-UO-Commands-16#entry-api-uo-inparty)

<a name="entry-api-uo-inparty-uoinparty"></a>
## UO.InParty

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-inparty-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.InParty();
```

Überprüft das Vorhandensein einer aktuellen Gruppe basierend auf dem Party-Status des Clients.

<a name="entry-api-uo-inparty-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-inparty-rückgabewert"></a>
### Rückgabewert

int 1 – ein serial-Anführer ungleich Null ist in der Partei bekannt. int 0 – es gibt keinen Anführer. Hierbei handelt es sich nicht um die Anzahl der Teilnehmer oder den Index Ihres eigenen Charakters in der Liste.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-inparty-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Dieser Client überprüft Party.Leader, nicht nur die Anzahl der nicht leeren Listenzeilen. Wenn die Einladung angenommen wird, ändert sich der Status nach dem Server-Update.

<a name="entry-api-uo-inparty-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-inparty-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.InParty();
UO.Print("InParty: " + Convert.ToString(result));
```

<a name="entry-api-uo-inparty-1-fork-skript-basierend-auf-gruppenpräsenz--direktes-skript"></a>
#### 1. Fork-Skript basierend auf Gruppenpräsenz – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. Die Gruppe des aktuellen Charakters wird überprüft.
- Das Team erstellt keine Gruppe und nimmt die Einladung nicht an.

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-inparty-2-status-einmal-speichern--skriptfunktion"></a>
#### 2. Status einmal speichern – Skriptfunktion

**Parameter und Ablauf:**

- inParty ist numerisch bool, nicht die Anzahl der Teilnehmer.
- Durch die Wiederverwendung einer Variablen wird die geänderte Gruppe nicht erneut gelesen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

<a name="entry-api-uo-inparty-3-warten-sie-auf-ein-update-nicht-mehr-als-ein-paar-überprüfungen--skriptklasse"></a>
#### 3. Warten Sie auf ein Update nicht mehr als ein paar Überprüfungen – Skriptklasse

**Parameter und Ablauf:**

- Nicht mehr als 10 Pausen für 200 ms; Der Zyklus ist auf etwa zwei Sekunden plus Befehlsausführung begrenzt.
- Durch das Warten werden keine Einladungen versendet oder die Mitgliedschaft in der Gruppe garantiert.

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
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-inparty-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-inparty-uoinparty--uoinparty"></a>
#### `UO.InParty()` — `UO.InParty()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-39f3a6828881564b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](DE-Runtime-Helpers-F#helper-f143eb7f3ad9292f): `bridge.InParty()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-inj2euo"></a>

[Українська](UO-Commands-19#entry-api-uo-inj2euo) · [Русский](RU-UO-Commands-19#entry-api-uo-inj2euo) · [English](EN-UO-Commands-15#entry-api-uo-inj2euo) · [Deutsch](DE-UO-Commands-16#entry-api-uo-inj2euo) · [Français](FR-UO-Commands-16#entry-api-uo-inj2euo) · [Italiano](IT-UO-Commands-16#entry-api-uo-inj2euo) · [Español](ES-UO-Commands-16#entry-api-uo-inj2euo) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-inj2euo) · [日本語](JA-UO-Commands-17#entry-api-uo-inj2euo) · [한국어](KO-UO-Commands-16#entry-api-uo-inj2euo)

<a name="entry-api-uo-inj2euo-uoinj2euo"></a>
## UO.Inj2EUO

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-inj2euo-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.Inj2EUO(object? serialValue);
```

Kodiert die 32-Bit-Zahl serial mit den Buchstaben A..Z für EasyUO.

<a name="entry-api-uo-inj2euo-parameter"></a>
### Parameter

- `serialValue` – Zahl bis NumberConversions.ToInt, dann unsigned uint mit erhaltenen Bits. Für einen Alias ​​besorgen Sie sich zunächst GetSerial/Hex2Int.

<a name="entry-api-uo-inj2euo-rückgabewert"></a>
### Rückgabewert

string sind die üblichen Basisziffern 26 mit A=0..Z=25. Null ergibt „A“. Dies ist kein Hexadezimal- oder Objektname.

<a name="entry-api-uo-inj2euo-verhalten"></a>
### Verhalten

- Der Algorithmus fügt links den Buchstaben A + Wert % 26 ein und dividiert uint durch 26 zu Null. Dies ist die eigene Konvertierung des Projekts, nicht die Spaltennummer von Excel A1.
- EUO2Inj führt die umgekehrte Konvertierung in einen Hex-String durch. Durch die Codierung wird kein Objekt erstellt und nicht vom Client angefordert.

<a name="entry-api-uo-inj2euo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-inj2euo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Inj2EUO(0);
UO.Print("Inj2EUO: " + Convert.ToString(result));
```

<a name="entry-api-uo-inj2euo-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Kodiert die 32-Bit-Zahl serial mit den Buchstaben A..Z für EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

<a name="entry-api-uo-inj2euo-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Der Algorithmus fügt links den Buchstaben A + Wert % 26 ein und dividiert uint durch 26 zu Null. Dies ist die eigene Konvertierung des Projekts, nicht die Spaltennummer von Excel A1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

<a name="entry-api-uo-inj2euo-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- EUO2Inj führt die umgekehrte Konvertierung in einen Hex-String durch. Durch die Codierung wird kein Objekt erstellt und nicht vom Client angefordert.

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-inj2euo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-inj2euo-uoinj2euoserialvalue--uoinj2euoany"></a>
#### `UO.Inj2EUO(serialValue)` — `UO.Inj2EUO(Any)`

**Parameter:** `serialValue` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Inj2EUO`](DE-Runtime-Helpers-7#helper-747d9022e3296b9e).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serialValue)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string Inj2EUO(InjectionValue serialValue)

        {

            uint value = unchecked((uint)NumberConversions.ToInt(serialValue));

            if (value == 0)

                return "A";

            var result = new StringBuilder();

            while (value > 0)

            {

                result.Insert(0, (char)('A' + value % 26));

                value /= 26;

            }

            return result.ToString();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-int"></a>

[Українська](UO-Commands-19#entry-api-uo-int) · [Русский](RU-UO-Commands-19#entry-api-uo-int) · [English](EN-UO-Commands-15#entry-api-uo-int) · [Deutsch](DE-UO-Commands-16#entry-api-uo-int) · [Français](FR-UO-Commands-16#entry-api-uo-int) · [Italiano](IT-UO-Commands-16#entry-api-uo-int) · [Español](ES-UO-Commands-16#entry-api-uo-int) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-int) · [日本語](JA-UO-Commands-17#entry-api-uo-int) · [한국어](KO-UO-Commands-17#entry-api-uo-int)

<a name="entry-api-uo-int-uoint"></a>
## UO.Int

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-int-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Int();
```

Liest die aktuelle Intelligenz (Intelligence, INT) des Charakters.

<a name="entry-api-uo-int-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-int-rückgabewert"></a>
### Rückgabewert

int – aktuelle Statistikpunkte, 0..65535 im Client-Modell; nicht Prozentsatz, ID, Fähigkeit, Sperrmodus oder bool. 0 bedeutet auch fehlendes/gelöschtes Zeichen oder unzugängliches Objekt. Vergleichen Sie mit der numerischen Anforderung, nicht == true. Dies ist keine statistische Obergrenze oder ein garantierter Basiswert ohne Modifikatoren.

<a name="entry-api-uo-int-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Liest Player.Intelligence, wenn Player existiert und nicht zerstört wurde; andernfalls 0. Ein vorhandener toter Charakter ist kein entferntes Objekt. Der Wert wird nicht aus HP, Mana oder Ausdauer berechnet.
- GetStr/GetInt/GetDex akzeptieren ObjID. PlayerMobile-Daten sind nur für self verfügbar; für ein weiteres serial - 0, auch für geladenes mobile. Die Eigenschaften einer anderen Person werden nicht ersetzt oder erraten.
- Aufrufen von Lesevorgängen im Spielstream mit der Möglichkeit, das Warten per Skript abzubrechen. Fragt den Status nicht ab, öffnet kein Ziel, sendet kein Paket, ändert die Eigenschaften nicht und fügt keine Verzögerung hinzu.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-int-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-int-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Int();
UO.Print("Int: " + Convert.ToString(result));
```

<a name="entry-api-uo-int-1-punkte-lesen-und-anzeigen---direktes-skript"></a>
#### 1. Punkte lesen und anzeigen - direktes Skript

**Parameter und Ablauf:**

- value speichert das numerische Ergebnis; Convert.ToString formatiert es nur für das Magazin. Es gibt keine Argumente oder Charakteraktionen.

```csharp
var value = UO.Int();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-int-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- vor und nach separaten 1000 ms; UO.Wait zum Beispiel hinzugefügt. change=after-before kann positiv, null oder negativ sein. An sich unterscheidet es nicht zwischen allen Zwischenaktualisierungen und dem Verlassen der Welt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Int();
    await Delay(1000);
    var after = UO.Int();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-int-3-vollständige-anforderungsvalidierungsfunktion--skriptklasse"></a>
#### 3. Vollständige Anforderungsvalidierungsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Minimum=80 ist ein Beispiel für eine Anforderung, kein Client-Limit. AttributeAtLeast(Minimum) lehnt das fehlende Zeichen ab, liest das Merkmal einmal und gibt bool zurück: true oder false, wenn >= Minimum. Die logische Bedeutung ergibt sich aus dem Vergleich, nicht aus dem Merkmal selbst.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Int();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-int-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-int-uoint--uoint"></a>
#### `UO.Int()` — `UO.Int()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-ea8e5b28b58951f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](DE-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "int": return new InjectionValue(bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-int2hex"></a>

[Українська](UO-Commands-19#entry-api-uo-int2hex) · [Русский](RU-UO-Commands-19#entry-api-uo-int2hex) · [English](EN-UO-Commands-15#entry-api-uo-int2hex) · [Deutsch](DE-UO-Commands-16#entry-api-uo-int2hex) · [Français](FR-UO-Commands-17#entry-api-uo-int2hex) · [Italiano](IT-UO-Commands-16#entry-api-uo-int2hex) · [Español](ES-UO-Commands-16#entry-api-uo-int2hex) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-int2hex) · [日本語](JA-UO-Commands-17#entry-api-uo-int2hex) · [한국어](KO-UO-Commands-17#entry-api-uo-int2hex)

<a name="entry-api-uo-int2hex-uoint2hex"></a>
## UO.Int2Hex

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-int2hex-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.Int2Hex(object? value);
```

Formatiert int als hexadezimale serial-Zeichenfolge.

<a name="entry-api-uo-int2hex-parameter"></a>
### Parameter

- `value` - int oder numerischer/hexer Text; double wird mit einer Überlaufprüfung auf Null gekürzt. Der Objektalias kann nicht gefunden werden.

<a name="entry-api-uo-int2hex-rückgabewert"></a>
### Rückgabewert

string „0xXXXXXXXX“: acht Hexadezimalstellen, alle 32 Bits int. Ein negativer Wert wird im Zweierkomplement dargestellt.

<a name="entry-api-uo-int2hex-verhalten"></a>
### Verhalten

- NumberConversions.ToInt führt die Konvertierung durch, dann verwendet ToHex das X8-Format. Beispielsweise ergibt -1 „0xFFFFFFFF“. Ungültiger numerischer Text verursacht einen Fehler; Dies ist kein Test für die Existenz von serial.
- Um eine Zahl darzustellen, reicht die Umrechnung aus; Die Anwesenheit des Objekts wird von UO.Exists separat überprüft.

<a name="entry-api-uo-int2hex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-int2hex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Int2Hex(1073746484);
UO.Print("Int2Hex: " + Convert.ToString(result));
```

<a name="entry-api-uo-int2hex-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Formatiert int als hexadezimale serial-Zeichenfolge.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

<a name="entry-api-uo-int2hex-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- NumberConversions.ToInt führt die Konvertierung durch, dann verwendet ToHex das X8-Format. Beispielsweise ergibt -1 „0xFFFFFFFF“. Ungültiger numerischer Text verursacht einen Fehler; Dies ist kein Test für die Existenz von serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

<a name="entry-api-uo-int2hex-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Um eine Zahl darzustellen, reicht die Umrechnung aus; Die Anwesenheit des Objekts wird von UO.Exists separat überprüft.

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-int2hex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-int2hex-uoint2hexvalue--uoint2hexany"></a>
#### `UO.Int2Hex(value)` — `UO.Int2Hex(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Int2Hex`](DE-Runtime-Helpers-1#helper-19f8a4eace7437b6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](DE-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(NumberConversions.ToInt(value))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-intelligence"></a>

[Українська](UO-Commands-19#entry-api-uo-intelligence) · [Русский](RU-UO-Commands-19#entry-api-uo-intelligence) · [English](EN-UO-Commands-15#entry-api-uo-intelligence) · [Deutsch](DE-UO-Commands-16#entry-api-uo-intelligence) · [Français](FR-UO-Commands-17#entry-api-uo-intelligence) · [Italiano](IT-UO-Commands-16#entry-api-uo-intelligence) · [Español](ES-UO-Commands-16#entry-api-uo-intelligence) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-intelligence) · [日本語](JA-UO-Commands-18#entry-api-uo-intelligence) · [한국어](KO-UO-Commands-17#entry-api-uo-intelligence)

<a name="entry-api-uo-intelligence-uointelligence"></a>
## UO.Intelligence

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-intelligence-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Intelligence();
```

Liest die aktuelle Intelligenz (Intelligence, INT) des Charakters.

<a name="entry-api-uo-intelligence-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-intelligence-rückgabewert"></a>
### Rückgabewert

int – aktuelle Statistikpunkte, 0..65535 im Client-Modell; nicht Prozentsatz, ID, Fähigkeit, Sperrmodus oder bool. 0 bedeutet auch fehlendes/gelöschtes Zeichen oder unzugängliches Objekt. Vergleichen Sie mit der numerischen Anforderung, nicht == true. Dies ist keine statistische Obergrenze oder ein garantierter Basiswert ohne Modifikatoren.

<a name="entry-api-uo-intelligence-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Liest Player.Intelligence, wenn Player existiert und nicht zerstört wurde; andernfalls 0. Ein vorhandener toter Charakter ist kein entferntes Objekt. Der Wert wird nicht aus HP, Mana oder Ausdauer berechnet.
- GetStr/GetInt/GetDex akzeptieren ObjID. PlayerMobile-Daten sind nur für self verfügbar; für ein weiteres serial - 0, auch für geladenes mobile. Die Eigenschaften einer anderen Person werden nicht ersetzt oder erraten.
- Aufrufen von Lesevorgängen im Spielstream mit der Möglichkeit, das Warten per Skript abzubrechen. Fragt den Status nicht ab, öffnet kein Ziel, sendet kein Paket, ändert die Eigenschaften nicht und fügt keine Verzögerung hinzu.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-intelligence-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-intelligence-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(result));
```

<a name="entry-api-uo-intelligence-1-punkte-lesen-und-anzeigen---direktes-skript"></a>
#### 1. Punkte lesen und anzeigen - direktes Skript

**Parameter und Ablauf:**

- value speichert das numerische Ergebnis; Convert.ToString formatiert es nur für das Magazin. Es gibt keine Argumente oder Charakteraktionen.

```csharp
var value = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-intelligence-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- vor und nach separaten 1000 ms; UO.Wait zum Beispiel hinzugefügt. change=after-before kann positiv, null oder negativ sein. An sich unterscheidet es nicht zwischen allen Zwischenaktualisierungen und dem Verlassen der Welt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Intelligence();
    await Delay(1000);
    var after = UO.Intelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-intelligence-3-vollständige-anforderungsvalidierungsfunktion--skriptklasse"></a>
#### 3. Vollständige Anforderungsvalidierungsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Minimum=80 ist ein Beispiel für eine Anforderung, kein Client-Limit. AttributeAtLeast(Minimum) lehnt das fehlende Zeichen ab, liest das Merkmal einmal und gibt bool zurück: true oder false, wenn >= Minimum. Die logische Bedeutung ergibt sich aus dem Vergleich, nicht aus dem Merkmal selbst.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Intelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-intelligence-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-intelligence-uointelligence--uointelligence"></a>
#### `UO.Intelligence()` — `UO.Intelligence()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Intelligence]`](DE-Runtime-Helpers-5#helper-5302cdcf012ea22f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](DE-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-invitetoparty"></a>

[Українська](UO-Commands-19#entry-api-uo-invitetoparty) · [Русский](RU-UO-Commands-20#entry-api-uo-invitetoparty) · [English](EN-UO-Commands-15#entry-api-uo-invitetoparty) · [Deutsch](DE-UO-Commands-16#entry-api-uo-invitetoparty) · [Français](FR-UO-Commands-17#entry-api-uo-invitetoparty) · [Italiano](IT-UO-Commands-16#entry-api-uo-invitetoparty) · [Español](ES-UO-Commands-16#entry-api-uo-invitetoparty) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-invitetoparty) · [日本語](JA-UO-Commands-18#entry-api-uo-invitetoparty) · [한국어](KO-UO-Commands-17#entry-api-uo-invitetoparty)

<a name="entry-api-uo-invitetoparty-uoinvitetoparty"></a>
## UO.InviteToParty

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-invitetoparty-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.InviteToParty(object? objID);
```

Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.

<a name="entry-api-uo-invitetoparty-parameter"></a>
### Parameter

- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="entry-api-uo-invitetoparty-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-invitetoparty-verhalten"></a>
### Verhalten

- PartyInvite leitet serial über _manager.QueueTarget weiter und ruft dann RequestPartyInviteByTarget auf. Zuerst wird die Warteschlange des Ziels vorbereitet, dann wird die Einladungsanfrage gesendet.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="entry-api-uo-invitetoparty-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-invitetoparty-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.InviteToParty");
UO.InviteToParty(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-invitetoparty-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.InviteToParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-invitetoparty-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PartyInvite leitet serial über _manager.QueueTarget weiter und ruft dann RequestPartyInviteByTarget auf. Zuerst wird die Warteschlange des Ziels vorbereitet, dann wird die Einladungsanfrage gesendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.InviteToParty(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-invitetoparty-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
            UO.InviteToParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-invitetoparty-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-invitetoparty-uoinvitetopartyobjid--uoinvitetopartyany"></a>
#### `UO.InviteToParty(objID)` — `UO.InviteToParty(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-5f7c0c873d001ef9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite`](DE-Runtime-Helpers-E#helper-e1e5a090ee2ceb80): `bridge.PartyInvite(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "invitetoparty": bridge.PartyInvite(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isactivespellability"></a>

[Українська](UO-Commands-19#entry-api-uo-isactivespellability) · [Русский](RU-UO-Commands-20#entry-api-uo-isactivespellability) · [English](EN-UO-Commands-15#entry-api-uo-isactivespellability) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isactivespellability) · [Français](FR-UO-Commands-17#entry-api-uo-isactivespellability) · [Italiano](IT-UO-Commands-16#entry-api-uo-isactivespellability) · [Español](ES-UO-Commands-16#entry-api-uo-isactivespellability) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isactivespellability) · [日本語](JA-UO-Commands-18#entry-api-uo-isactivespellability) · [한국어](KO-UO-Commands-17#entry-api-uo-isactivespellability)

<a name="entry-api-uo-isactivespellability-uoisactivespellability"></a>
## UO.IsActiveSpellAbility

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isactivespellability-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.IsActiveSpellAbility(object? spellName);
```

Überprüft, ob der Server den aktiven Status der ausgewählten Fähigkeit/des ausgewählten Zaubers gemeldet hat. Nützlich vor der Reaktivierung einer kanalisierten Fähigkeit. Es schaltet nichts ein, wirkt nicht und wählt kein Ziel aus.

<a name="entry-api-uo-isactivespellability-parameter"></a>
### Parameter

- `spellName` – Der einzige erforderliche Parameter: ein englischer Name aus dem Zauberkatalog oder das ganze ID. „Selbstvertrauen“ und 402 stehen beispielsweise für denselben Bushido-Zauber. Der Fall ist nicht wichtig; Unterstriche im Namen werden durch Leerzeichen ersetzt. Auch der Zahlenstrahl wird erkannt. Übergeben Sie nicht den Charakter ID, die Gegenstands- oder Fertigkeitsnummer type.

<a name="entry-api-uo-isactivespellability-rückgabewert"></a>
### Rückgabewert

int: 1 – der Server hat den aktiven Status dieses ID gemeldet; 0 – es gibt derzeit keinen solchen aktiven Zustand. Überprüfen Sie in C# das numerische Ergebnis: if (UO.IsActiveSpellAbility(402) != 0) { ... }. Dies ist ein logisches Zeichen, nicht die Anzahl, Zeit oder das Ergebnis des letzten Wurfs. Unbekannter Name, ID außerhalb von 1…65535 und kein resultierender Zustand ergeben auch 0.

<a name="entry-api-uo-isactivespellability-verhalten"></a>
### Verhalten

- Die Liste aktualisiert das Serverpaket 0xBF/0x25: Durch Aktivieren wird ID hinzugefügt, durch Deaktivieren wird es entfernt. Funktioniert ohne Grafikfenster und ohne Zaubertaste auf dem Bildschirm. Das Schließen eines Fensters speichert den Zustand; Durch das Unterbrechen der Verbindung wird die Verbindung gelöscht. Die Antwort auf 0 beweist nicht, dass der Charakter nicht in der Lage ist, den Zauber zu wirken. Der Server sollte diesen Status senden; Dies ist keine universelle Prüfung für alle Buffs. Für sofortige Heilung/Rückruf bestätigt ein solches Beispiel keinen erfolgreichen Zauber. Die Dauer des Zaubers, das verbleibende Mana, die Verfügbarkeit und der Erfolg werden durch diesen Befehl nicht bestimmt.

<a name="entry-api-uo-isactivespellability-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isactivespellability-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.IsActiveSpellAbility(402);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-isactivespellability-1-statusprüfung-mit-id--direktskript"></a>
#### 1. Statusprüfung mit ID – Direktskript

**Parameter und Ablauf:**

- 402 - ID Selbstvertrauen. Die aktive Variable enthält entweder 1 oder 0; true entspricht hier 1. Die Nachricht beschreibt den empfangenen Status, nicht das Ergebnis des Umwandlungsversuchs.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isactivespellability-2-aktive-fähigkeit-nicht-wiederholen--skriptfunktion"></a>
#### 2. Aktive Fähigkeit nicht wiederholen – Skriptfunktion

**Parameter und Ablauf:**

- „Selbstvertrauen“ – das gleiche ID 402. Cast akzeptiert nur den Namen. Die Anfrage wird einmal gesendet, wenn kein aktiver Status vorliegt; Es ist keine Garantie für den Erfolg auf dem Server. Führen Sie dieses Snippet nicht in einer schnellen Schleife aus. Die Serverantwort kann verzögert sein.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isactivespellability-3-warten-auf-bestätigung-mit-limit--skriptklasse"></a>
#### 3. Warten auf Bestätigung mit Limit – Skriptklasse

**Parameter und Ablauf:**

- buchstabieren – Name oder ID; erwartet – true zum Aktivieren, false zum Deaktivieren; timeoutMs – Wartelimit in Millisekunden. Main wartet bis 500 ms mit Prüfungen alle 25 ms und führt nichts aus. Die Funktion gibt true zurück, wenn eine Übereinstimmung vorliegt, andernfalls false. Dies ist eine begrenzte Erwartung eines lokalen Staates und kein Beweis für den Grund für seine Änderung. Die tatsächliche Zeit kann sich erhöhen, wenn das Skript angehalten oder unter Last ist.

<a name="entry-api-uo-isactivespellability-zauber--zauber"></a>
### Zauber / Zauber

[Zauber/Zauber](DE-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isactivespellability-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isactivespellability-uoisactivespellabilityspellname--uoisactivespellabilityany"></a>
#### `UO.IsActiveSpellAbility(spellName)` — `UO.IsActiveSpellAbility(Any)`

**Parameter:** `spellName` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a0ef094f08888bdb).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`](DE-Runtime-Helpers-7#helper-7443d91d56d78e93): `ConvertSpellName(Text(0).Replace('_', ' '))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`](DE-Runtime-Helpers-4#helper-44f3cc04fa63cc80): `bridge.IsActiveSpell(spellId.Value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isactivespellability":

                {

                    int? spellId = arguments[0].Kind == InjectionValueKind.String

                        ? ConvertSpellName(Text(0).Replace('_', ' '))

                        : (int?)Arg(0);

                    return new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isalive"></a>

[Українська](UO-Commands-19#entry-api-uo-isalive) · [Русский](RU-UO-Commands-20#entry-api-uo-isalive) · [English](EN-UO-Commands-15#entry-api-uo-isalive) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isalive) · [Français](FR-UO-Commands-17#entry-api-uo-isalive) · [Italiano](IT-UO-Commands-16#entry-api-uo-isalive) · [Español](ES-UO-Commands-16#entry-api-uo-isalive) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isalive) · [日本語](JA-UO-Commands-18#entry-api-uo-isalive) · [한국어](KO-UO-Commands-17#entry-api-uo-isalive)

<a name="entry-api-uo-isalive-uoisalive"></a>
## UO.IsAlive

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isalive-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsAlive();
int UO.IsAlive(object? value);
```

Überprüft das Vorhandensein eines Objekts ohne Todeszeichen.

<a name="entry-api-uo-isalive-parameter"></a>
### Parameter

- `value` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="entry-api-uo-isalive-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 – positiv serial existiert und ist nicht als tot markiert. Der berühmte Artikel gibt auch 1: Dies ist nicht der mobile-Filter. Ein totes/fehlendes Objekt gibt 0.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-isalive-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.

<a name="entry-api-uo-isalive-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isalive-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsAlive();
UO.Print("IsAlive: " + Convert.ToString(result));
```

<a name="entry-api-uo-isalive-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.IsAlive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isalive-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isalive-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
#### 3. Beachten Sie eine Änderung in einer halben Sekunde – Skriptklasse

**Parameter und Ablauf:**

- Zwei Aufrufe ohne Argumente lesen self, UO.Wait(500) setzt 500 Millisekunden. Zwei Bilder werden verglichen; Zwischenübergänge können übersprungen werden. Es gibt kein endloses Warten.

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
        var before = UO.IsAlive();
        await Delay(500);
        var after = UO.IsAlive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isalive-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isalive-uoisalive--uoisalive"></a>
#### `UO.IsAlive()` — `UO.IsAlive()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`](DE-Runtime-Helpers-B#helper-ba55d768f289fa3b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-D#helper-d27c0376e06b53de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](DE-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](DE-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isalive-uoisalivevalue--uoisaliveany"></a>
#### `UO.IsAlive(value)` — `UO.IsAlive(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`](DE-Runtime-Helpers-B#helper-ba55d768f289fa3b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-F#helper-f87b1785b761fc95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](DE-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](DE-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iscontainer"></a>

[Українська](UO-Commands-20#entry-api-uo-iscontainer) · [Русский](RU-UO-Commands-20#entry-api-uo-iscontainer) · [English](EN-UO-Commands-15#entry-api-uo-iscontainer) · [Deutsch](DE-UO-Commands-16#entry-api-uo-iscontainer) · [Français](FR-UO-Commands-17#entry-api-uo-iscontainer) · [Italiano](IT-UO-Commands-16#entry-api-uo-iscontainer) · [Español](ES-UO-Commands-16#entry-api-uo-iscontainer) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iscontainer) · [日本語](JA-UO-Commands-18#entry-api-uo-iscontainer) · [한국어](KO-UO-Commands-17#entry-api-uo-iscontainer)

<a name="entry-api-uo-iscontainer-uoiscontainer"></a>
## UO.IsContainer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-iscontainer-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsContainer(object? objID);
```

Überprüft das Container-Flag in den Kacheldaten des Grafiktyps des geladenen Elements.

<a name="entry-api-uo-iscontainer-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

<a name="entry-api-uo-iscontainer-rückgabewert"></a>
### Rückgabewert

int 1 – ein bekanntes Element hat ein Containerattribut in seinen graphic-Daten. int 0 – es gibt kein solches Zeichen, das Objekt ist mobile, unbekannt oder gelöscht. Dabei handelt es sich nicht um die Anzahl der Dinge im Behälter, nicht um ein Zeichen eines offenen Deckels und nicht um eine Bestätigung des Zugriffs auf den Inhalt.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-iscontainer-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

<a name="entry-api-uo-iscontainer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-iscontainer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsContainer(UO.GetSerial("lastobject"));
UO.Print("IsContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-iscontainer-1-zuletzt-verwendetes-element-prüfen--direktes-skript"></a>
#### 1. Zuletzt verwendetes Element prüfen – direktes Skript

**Parameter und Ablauf:**

- Das Element ist das serial des Objekts lastobject, nicht sein type.
- Der Befehl liest nur das Containerattribut und öffnet es nicht.

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iscontainer-2-container-vor-der-suche-auswählen--skriptfunktion"></a>
#### 2. Container vor der Suche auswählen – Skriptfunktion

**Parameter und Ablauf:**

- Die Tasche muss vorab ausgewählt werden und der Inhalt muss dem Kunden bekannt sein.
- FindType erhält type Gold, alle hue- und serial-Container. Ein leeres Ergebnis beweist nicht, dass der Servercontainer leer ist.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iscontainer-3-überprüfen-sie-separat-die-anwesenheit-und-klassifizierung--szenarioklasse"></a>
#### 3. Überprüfen Sie separat die Anwesenheit und Klassifizierung – Szenarioklasse

**Parameter und Ablauf:**

- Exists und IsContainer beantworten unterschiedliche Fragen zum gleichen serial.
- Wenn Tiledata ungeeignet oder noch nicht verfügbar sind, kann die Klassifizierung von der erwarteten abweichen; Verwenden Sie es nicht zur Überprüfung der Brustrechte.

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
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iscontainer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-iscontainer-uoiscontainerobjid--uoiscontainerany"></a>
#### `UO.IsContainer(objID)` — `UO.IsContainer(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f9cab30a51909ffd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](DE-Runtime-Helpers-8#helper-88b67d2b832dbfba): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isdead"></a>

[Українська](UO-Commands-20#entry-api-uo-isdead) · [Русский](RU-UO-Commands-20#entry-api-uo-isdead) · [English](EN-UO-Commands-15#entry-api-uo-isdead) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isdead) · [Français](FR-UO-Commands-17#entry-api-uo-isdead) · [Italiano](IT-UO-Commands-16#entry-api-uo-isdead) · [Español](ES-UO-Commands-16#entry-api-uo-isdead) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isdead) · [日本語](JA-UO-Commands-18#entry-api-uo-isdead) · [한국어](KO-UO-Commands-17#entry-api-uo-isdead)

<a name="entry-api-uo-isdead-uoisdead"></a>
## UO.IsDead

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isdead-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsDead();
dynamic UO.IsDead(object? objID);
```

Überprüft den Tod eines Charakters.

<a name="entry-api-uo-isdead-parameter"></a>
### Parameter

- `objID` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="entry-api-uo-isdead-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsDead, 0 hat kein Vorzeichen oder mobile fehlt. HP=0 allein bedeutet nicht den Tod.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-isdead-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.

<a name="entry-api-uo-isdead-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isdead-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsDead();
UO.Print("IsDead: " + Convert.ToString(result));
```

<a name="entry-api-uo-isdead-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.IsDead();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isdead-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isdead-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
#### 3. Beachten Sie eine Änderung in einer halben Sekunde – Skriptklasse

**Parameter und Ablauf:**

- Zwei Aufrufe ohne Argumente lesen self, UO.Wait(500) setzt 500 Millisekunden. Zwei Bilder werden verglichen; Zwischenübergänge können übersprungen werden. Es gibt kein endloses Warten.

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
        var before = UO.IsDead();
        await Delay(500);
        var after = UO.IsDead();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isdead-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isdead-uoisdead--uoisdead"></a>
#### `UO.IsDead()` — `UO.IsDead()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsDead]`](DE-Runtime-Helpers-9#helper-96941adfa07041f7).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-D#helper-ded22418210aa33d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isdead-uoisdeadobjid--uoisdeadany"></a>
#### `UO.IsDead(objID)` — `UO.IsDead(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a5b0db07c0e3ce69).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](DE-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](DE-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isdead": return new InjectionValue(arguments.Length > 0 ? bridge.IsDead(Arg(0)) : bridge.Dead());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isfemale"></a>

[Українська](UO-Commands-20#entry-api-uo-isfemale) · [Русский](RU-UO-Commands-20#entry-api-uo-isfemale) · [English](EN-UO-Commands-15#entry-api-uo-isfemale) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isfemale) · [Français](FR-UO-Commands-17#entry-api-uo-isfemale) · [Italiano](IT-UO-Commands-16#entry-api-uo-isfemale) · [Español](ES-UO-Commands-16#entry-api-uo-isfemale) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isfemale) · [日本語](JA-UO-Commands-18#entry-api-uo-isfemale) · [한국어](KO-UO-Commands-17#entry-api-uo-isfemale)

<a name="entry-api-uo-isfemale-uoisfemale"></a>
## UO.IsFemale

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isfemale-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsFemale(object? objID);
```

Überprüft das weibliche Geschlechtsattribut mobile.

<a name="entry-api-uo-isfemale-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.

<a name="entry-api-uo-isfemale-rückgabewert"></a>
### Rückgabewert

int 1 - geladen mobile hat das Attribut IsFemale. int 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Bestimmt nicht die Rasse, den Namen, das Alter oder den Typ des Objektbesitzers.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-isfemale-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Bestimmt nicht die Rasse, den Namen, das Alter oder den Typ des Objektbesitzers.

<a name="entry-api-uo-isfemale-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isfemale-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsFemale("self");
UO.Print("IsFemale: " + Convert.ToString(result));
```

<a name="entry-api-uo-isfemale-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Das Argument self wählt explizit seinen Charakter aus. Zustand – nur 1/0.
- Bestimmt nicht die Rasse, den Namen, das Alter oder den Typ des Objektbesitzers.

```csharp
var state = UO.IsFemale("self");
if (Truth(state))
{
    UO.Print("Female flag is set");
}
else
{
    UO.Print("Female flag is not set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfemale-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- IsNpc schließt Subjekt und unbekanntes Objekt aus. Das Ziel speichert ein einzelnes serial und keinen Live-Verweis auf ein sich änderndes lasttarget.
- Das Ergebnis bezieht sich auf das Feld IsFemale. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFemale(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfemale-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
#### 3. Vergleichen Sie den Zustand vor und nach der Pause – Skriptklasse

**Parameter und Ablauf:**

- UO.Wait(500) – Pause in Millisekunden. Anschließend wird separat geprüft, ob mobile noch vorhanden ist.
- Zwei Fotos werden verglichen. Zwischenänderungen können unter Umständen übersehen werden und es handelt sich hierbei nicht um ein fortlaufendes Abonnement von Serverereignissen.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsFemale(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsFemale(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isfemale-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isfemale-uoisfemaleobjid--uoisfemaleany"></a>
#### `UO.IsFemale(objID)` — `UO.IsFemale(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-1b6cddb396f31ce2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsFemale`](DE-Runtime-Helpers-E#helper-e2579705171399fd): `bridge.IsFemale(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isflying"></a>

[Українська](UO-Commands-20#entry-api-uo-isflying) · [Русский](RU-UO-Commands-20#entry-api-uo-isflying) · [English](EN-UO-Commands-15#entry-api-uo-isflying) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isflying) · [Français](FR-UO-Commands-17#entry-api-uo-isflying) · [Italiano](IT-UO-Commands-16#entry-api-uo-isflying) · [Español](ES-UO-Commands-16#entry-api-uo-isflying) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isflying) · [日本語](JA-UO-Commands-18#entry-api-uo-isflying) · [한국어](KO-UO-Commands-17#entry-api-uo-isflying)

<a name="entry-api-uo-isflying-uoisflying"></a>
## UO.IsFlying

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isflying-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsFlying();
int UO.IsFlying(object? value);
```

Überprüft, ob der Charakter gerade fliegt. Dies wird normalerweise für Gargoyle benötigt: zum Beispiel vor dem Starten einer Route oder vor der Anforderung, einen Flug zu ermöglichen. Beantwortet die Frage „Fliegt mein Charakter jetzt?“ ohne Argument. Der Befehl liest nur den Status: Er ermöglicht weder das Fliegen, Landen noch das Bewegen des Charakters.

<a name="entry-api-uo-isflying-parameter"></a>
### Parameter

- `value` – Optionales serial-Zeichen: Zahl, Hex-Zeichenfolge, self, lasttarget oder über UO.AddObject gespeicherter Name. Ohne Argument wird Ihr Charakter verwendet. Dies ist ID des spezifischen mobile, nicht graphic/type und nicht die Koordinate von Z. Ein unbekannter Name, fehlendes/entferntes mobile oder Element ergibt 0.

<a name="entry-api-uo-isflying-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsFlying, 0 hat keine Flagge oder mobile fehlt. Die Höhe Z allein bedeutet noch keinen Flug.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-isflying-verhalten"></a>
### Verhalten

- Die wichtigste Spielanwendung ist der Flug von Gargoyle. Allerdings überprüft der Getter das Rennen nicht: In diesem Client liest er das 0x04-Bit von mobile mit der Protokollversion 7.0.0.0 und höher. Beim alten Protokoll wird 0 zurückgegeben. Stehen auf einem Dach, hohes Z, Flügelanimationen oder das Gargoyle-Rennen selbst sind kein Flugnachweis möglich.
- Für den Zustandswechsel gibt es einen separaten UO.ToggleFly(): Dieser sendet eine Schaltanforderung statt eines „Einschalt“-Befehls. Wenn Sie bereits fliegen, fordert ein Wiederholungsruf die Landung an. Der Server kann ausfallen; Lesen Sie nach Aufforderung Flying erneut mit begrenzter Wartezeit. false ist auch ohne verfügbare Zeichen/Daten möglich, also prüfen Sie Connected, bevor Sie die Aktion abspielen.
- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.

<a name="entry-api-uo-isflying-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isflying-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsFlying();
UO.Print("IsFlying: " + Convert.ToString(result));
```

<a name="entry-api-uo-isflying-1-überprüfen-sie-den-modus-vor-dem-nächsten-skriptschritt--direktskript"></a>
#### 1. Überprüfen Sie den Modus vor dem nächsten Skriptschritt – Direktskript

**Parameter und Ablauf:**

- Leere Klammern geben self an. true ist gleich 1, false ist gleich 0; wenn UO.Flying() { ... } akzeptabel ist. Dieses Beispiel ändert nichts.

```csharp
var active = UO.IsFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isflying-2-zuvor-ausgewähltes-zeichen-prüfen--skriptfunktion"></a>
#### 2. Zuvor ausgewähltes Zeichen prüfen – Skriptfunktion

**Parameter und Ablauf:**

- ReadState(obj) nimmt serial/alias und gibt den Status zurück. Die vollständige Definition finden Sie unten. Das Fehlen eines Objekts wird vor dem Lesen behandelt. Auch der Charakter einer anderen Person wird anhand der vom Client bereits empfangenen Daten überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.IsFlying(obj);
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isflying-3-einmal-einen-flug-anfordern-und-auf-das-ergebnis-warten--szenarioklasse"></a>
#### 3. Einmal einen Flug anfordern und auf das Ergebnis warten – Szenarioklasse

**Parameter und Ablauf:**

- Das Beispiel gilt für Ihren Gargoyle auf einem flugunterstützenden Server. EnsureFlight(timeoutMs) gibt 1/true zurück, wenn ein Flug beobachtet wird, andernfalls 0/false. 2000 — Wartelimit in Millisekunden; prüft alle 50 ms. Wenn Sie bereits fliegen, wird ToggleFly nicht aufgerufen. Es wird höchstens eine Anfrage gesendet, dann wird der Antwortstatus überprüft. Skriptpausen/Scheduler-Verzögerungen können die Echtzeit verlängern.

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.IsFlying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.IsFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.IsFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isflying-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isflying-uoisflying--uoisflying"></a>
#### `UO.IsFlying()` — `UO.IsFlying()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`](DE-Runtime-Helpers-E#helper-eae99420bc1ba841).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-3#helper-3e35189ea9b694e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](DE-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isflying-uoisflyingvalue--uoisflyingany"></a>
#### `UO.IsFlying(value)` — `UO.IsFlying(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`](DE-Runtime-Helpers-E#helper-eae99420bc1ba841).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-D#helper-d63df6285de649f8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](DE-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isfrozen"></a>

[Українська](UO-Commands-20#entry-api-uo-isfrozen) · [Русский](RU-UO-Commands-20#entry-api-uo-isfrozen) · [English](EN-UO-Commands-15#entry-api-uo-isfrozen) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isfrozen) · [Français](FR-UO-Commands-17#entry-api-uo-isfrozen) · [Italiano](IT-UO-Commands-16#entry-api-uo-isfrozen) · [Español](ES-UO-Commands-16#entry-api-uo-isfrozen) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isfrozen) · [日本語](JA-UO-Commands-18#entry-api-uo-isfrozen) · [한국어](KO-UO-Commands-17#entry-api-uo-isfrozen)

<a name="entry-api-uo-isfrozen-uoisfrozen"></a>
## UO.IsFrozen

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isfrozen-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsFrozen();
int UO.IsFrozen(object? value);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="entry-api-uo-isfrozen-parameter"></a>
### Parameter

- `value` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="entry-api-uo-isfrozen-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="entry-api-uo-isfrozen-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="entry-api-uo-isfrozen-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isfrozen-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsFrozen();
UO.Print("IsFrozen: " + Convert.ToString(result));
```

<a name="entry-api-uo-isfrozen-1-testen-sie-sich-selbst-über-true--direktskript"></a>
#### 1. Testen Sie sich selbst über true – Direktskript

**Parameter und Ablauf:**

- Leere Klammern wählen self. Der Staat speichert einen Schnappschuss der Flagge. true ist die numerische Konstante 1.
- Ein Ergebnis von false schließt eine Wand, mangelnde Ausdauer oder einen anderen Grund für das Anhalten nicht aus.

```csharp
var state = UO.IsFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfrozen-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- target speichert die Hex-Zeichenfolge serial des letzten Ziels. IsNpc prüft, ob es sich um den geladenen mobile handelt, einschließlich der Spieler.
- Der Befehl mit dem Argument lautet Ziel. Sie wählt keinen neuen Charakter und ändert auch nicht lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfrozen-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
#### 3. Begrenzte Wartezeit bis zur Beseitigung der Lähmung – Szenarioklasse

**Parameter und Ablauf:**

- Nicht mehr als 10 Pausen für 100 ms. Jeder Aufruf ohne Argument liest self erneut.
- Nach der Schleife wird die Anwesenheit von self separat überprüft. Dies ist eine Beobachtung für etwa eine Sekunde plus die Ausführung von Befehlen und keine garantierte Beseitigung der Lähmung.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isfrozen-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isfrozen-uoisfrozen--uoisfrozen"></a>
#### `UO.IsFrozen()` — `UO.IsFrozen()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`](DE-Runtime-Helpers-5#helper-53f9b1237827b20e).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-D#helper-d7ddb55b1954e5a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isfrozen-uoisfrozenvalue--uoisfrozenany"></a>
#### `UO.IsFrozen(value)` — `UO.IsFrozen(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`](DE-Runtime-Helpers-5#helper-53f9b1237827b20e).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-2#helper-20411d1e34bf6bde).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isgump"></a>

[Українська](UO-Commands-20#entry-api-uo-isgump) · [Русский](RU-UO-Commands-20#entry-api-uo-isgump) · [English](EN-UO-Commands-15#entry-api-uo-isgump) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isgump) · [Français](FR-UO-Commands-17#entry-api-uo-isgump) · [Italiano](IT-UO-Commands-16#entry-api-uo-isgump) · [Español](ES-UO-Commands-16#entry-api-uo-isgump) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isgump) · [日本語](JA-UO-Commands-18#entry-api-uo-isgump) · [한국어](KO-UO-Commands-17#entry-api-uo-isgump)

<a name="entry-api-uo-isgump-uoisgump"></a>
## UO.IsGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isgump-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsGump();
```

Überprüft, ob mindestens ein aktiver Server-Gump vorhanden ist.

<a name="entry-api-uo-isgump-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-isgump-rückgabewert"></a>
### Rückgabewert

int — 1, wenn die Liste nicht leer ist; 0 wenn leer. Dies ist ein Zeichen der Verfügbarkeit, nicht der Anzahl der Fenster.

<a name="entry-api-uo-isgump-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.

<a name="entry-api-uo-isgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsGump();
UO.Print("IsGump: " + Convert.ToString(result));
```

<a name="entry-api-uo-isgump-1-bedingtes-lesen--direktes-skript"></a>
#### 1. Bedingtes Lesen – Direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. GetGumpInfo(0) liest das erste Element und gibt möglicherweise ein leeres Array zurück, wenn das Fenster bereits geschlossen wurde.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgump-2-quantität-und-präsenz-unterscheiden--skriptfunktion"></a>
#### 2. Quantität und Präsenz unterscheiden – Skriptfunktion

**Parameter und Ablauf:**

- Wenn drei stabile Fenster vorhanden sind=1, Anzahl=3.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

<a name="entry-api-uo-isgump-3-begrenztes-warten--skriptklasse"></a>
#### 3. Begrenztes Warten – Skriptklasse

**Parameter und Ablauf:**

- Warten Sie nicht länger als ca. 3000 ms, prüfen Sie alle 50 ms. Das letzte Geschenk zeigt den Zustand nach dem Warten.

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isgump-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isgump-uoisgump--uoisgump"></a>
#### `UO.IsGump()` — `UO.IsGump()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-1cbb65a27becb975).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](DE-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isgumpcanbeclosed"></a>

[Українська](UO-Commands-20#entry-api-uo-isgumpcanbeclosed) · [Русский](RU-UO-Commands-20#entry-api-uo-isgumpcanbeclosed) · [English](EN-UO-Commands-15#entry-api-uo-isgumpcanbeclosed) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [Français](FR-UO-Commands-17#entry-api-uo-isgumpcanbeclosed) · [Italiano](IT-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [Español](ES-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isgumpcanbeclosed) · [日本語](JA-UO-Commands-18#entry-api-uo-isgumpcanbeclosed) · [한국어](KO-UO-Commands-17#entry-api-uo-isgumpcanbeclosed)

<a name="entry-api-uo-isgumpcanbeclosed-uoisgumpcanbeclosed"></a>
## UO.IsGumpCanBeClosed

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isgumpcanbeclosed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsGumpCanBeClosed(object? gumpIndex);
```

Überprüft, ob das lokale Schließen des Server-Gumps mit der rechten Maustaste zulässig ist.

<a name="entry-api-uo-isgumpcanbeclosed-parameter"></a>
### Parameter

- `gumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="entry-api-uo-isgumpcanbeclosed-rückgabewert"></a>
### Rückgabewert

int — 1, wenn das Fenster existiert und CanCloseWithRightClick aktiviert ist; andernfalls 0. Dies ist nicht auf das Schließen oder das Vorhandensein einer Schaltfläche „Abbrechen“ zurückzuführen.

<a name="entry-api-uo-isgumpcanbeclosed-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- NoClose verbietet CloseSimpleGump; Die Möglichkeit, ButtonID an den Server zu senden, ist eine separate Aktion.

<a name="entry-api-uo-isgumpcanbeclosed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isgumpcanbeclosed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsGumpCanBeClosed(0);
UO.Print("IsGumpCanBeClosed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isgumpcanbeclosed-1-bedingtes-schließen--direktes-skript"></a>
#### 1. Bedingtes Schließen – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex. Verifizierung und Abschluss sind unterschiedliche Herausforderungen; Der Index kann sich zwischen ihnen ändern.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgumpcanbeclosed-2-show-close-disable--skriptfunktion"></a>
#### 2. Show Close Disable – Skriptfunktion

**Parameter und Ablauf:**

- closable=0 für ein vorhandenes Fenster bedeutet, dass das Fenster nicht geschlossen werden kann, nicht das Fehlen des Fensters.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgumpcanbeclosed-3-ungültiger-index--skriptklasse"></a>
#### 3. Ungültiger Index – Skriptklasse

**Parameter und Ablauf:**

- -1 ist für diesen Indexbefehl nicht gültig und ergibt 0; Dies ist nicht die letzte Fensterauswahl.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isgumpcanbeclosed-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isgumpcanbeclosed-uoisgumpcanbeclosedgumpindex--uoisgumpcanbeclosedany"></a>
#### `UO.IsGumpCanBeClosed(gumpIndex)` — `UO.IsGumpCanBeClosed(Any)`

**Parameter:** `gumpIndex` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-0852acc1d32907ac).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`](DE-Runtime-Helpers-0#helper-0593190361cf805b): `bridge.IsGumpCanBeClosed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ishidden"></a>

[Українська](UO-Commands-20#entry-api-uo-ishidden) · [Русский](RU-UO-Commands-20#entry-api-uo-ishidden) · [English](EN-UO-Commands-15#entry-api-uo-ishidden) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ishidden) · [Français](FR-UO-Commands-17#entry-api-uo-ishidden) · [Italiano](IT-UO-Commands-16#entry-api-uo-ishidden) · [Español](ES-UO-Commands-16#entry-api-uo-ishidden) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ishidden) · [日本語](JA-UO-Commands-18#entry-api-uo-ishidden) · [한국어](KO-UO-Commands-17#entry-api-uo-ishidden)

<a name="entry-api-uo-ishidden-uoishidden"></a>
## UO.IsHidden

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-ishidden-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsHidden();
dynamic UO.IsHidden(object? objID);
```

Testet die Tarnung des Charakters.

<a name="entry-api-uo-ishidden-parameter"></a>
### Parameter

- `objID` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="entry-api-uo-ishidden-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsHidden, 0 hat keine Flagge oder mobile fehlt. Dies ist eine Serverflagge, keine Sichtbarkeit hinter einer Wand.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-ishidden-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.

<a name="entry-api-uo-ishidden-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-ishidden-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsHidden();
UO.Print("IsHidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-ishidden-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.IsHidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishidden-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishidden-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
#### 3. Beachten Sie eine Änderung in einer halben Sekunde – Skriptklasse

**Parameter und Ablauf:**

- Zwei Aufrufe ohne Argumente lesen self, UO.Wait(500) setzt 500 Millisekunden. Zwei Bilder werden verglichen; Zwischenübergänge können übersprungen werden. Es gibt kein endloses Warten.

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
        var before = UO.IsHidden();
        await Delay(500);
        var after = UO.IsHidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ishidden-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-ishidden-uoishidden--uoishidden"></a>
#### `UO.IsHidden()` — `UO.IsHidden()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsHidden]`](DE-Runtime-Helpers-4#helper-4469d9c3922925cf).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-7#helper-7cd04e3477019c82).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](DE-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-ishidden-uoishiddenobjid--uoishiddenany"></a>
#### `UO.IsHidden(objID)` — `UO.IsHidden(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e5c948ce33aa8324).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](DE-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "ishidden": return new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


