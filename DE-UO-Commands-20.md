# UO-Befehle 20

<a name="entry-api-uo-numgumpcheckbox"></a>

[Українська](UO-Commands-23#entry-api-uo-numgumpcheckbox) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpcheckbox) · [English](EN-UO-Commands-18#entry-api-uo-numgumpcheckbox) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumpcheckbox) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpcheckbox) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpcheckbox) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpcheckbox) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumpcheckbox) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpcheckbox) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpcheckbox)

<a name="entry-api-uo-numgumpcheckbox-uonumgumpcheckbox"></a>
## UO.NumGumpCheckBox

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-numgumpcheckbox-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.NumGumpCheckBox(object? gumpIndex, object? cbid, object? value);
```

Legt den Status des Flags im Server anhand des Index fest.

<a name="entry-api-uo-numgumpcheckbox-parameter"></a>
### Parameter

- `gumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.
- `cbid` – int – das genaue ID-Element aus der Gump-Beschreibung. Dies ist nicht die Seriennummer des Elements; das fehlende ID wird nicht durch einen Index ersetzt.
- `value` - int - 1 aktivieren/auswählen, 0 deaktivieren. Numerische Werte ungleich Null, true und geprüft werden ebenfalls erkannt. 0 und 1 werden empfohlen.

<a name="entry-api-uo-numgumpcheckbox-rückgabewert"></a>
### Rückgabewert

int (bool) — 1, wenn das erforderliche Element gefunden wird und sein Endwert mit dem angegebenen übereinstimmt; 0, wenn der Index ungültig ist, der ID/Elementtyp fehlt oder wenn das Feld keinen genauen Wert angenommen hat. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-numgumpcheckbox-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ändert den lokalen Status. Die Felder und aktivierten Optionsfelder werden gesendet, gefolgt von der Schaltflächenantwort.
- Durch die Auswahl eines Optionsfelds wird die Auswahl des benachbarten Optionsfelds derselben Gruppe aufgehoben. Normale Kontrollkästchen sind unabhängig.

<a name="entry-api-uo-numgumpcheckbox-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-numgumpcheckbox-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.NumGumpCheckBox(0, 33, 1);
UO.Print("NumGumpCheckBox: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpcheckbox-1-stellen-sie-den-wert-ein-und-überprüfen-sie-das-ergebnis--direktes-skript"></a>
#### 1. Stellen Sie den Wert ein und überprüfen Sie das Ergebnis – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex; 33 – exaktes CBID; 1 – neuer Wert. Ersetzen Sie 33 durch ID aus Ihrem Gump.

```csharp
var ok = UO.NumGumpCheckBox(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpcheckbox-2-wert-löschen--skriptfunktion"></a>
#### 2. Wert löschen – Skriptfunktion

**Parameter und Ablauf:**

- 0 löscht das Feld oder deaktiviert es. Es wird der Erfolg der Änderung zurückgegeben, nicht der neue Wert des Feldes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpCheckBox(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumpcheckbox-3-vor-der-antwort-ausfüllen--skriptklasse"></a>
#### 3. Vor der Antwort ausfüllen – Skriptklasse

**Parameter und Ablauf:**

- 100 – Beispiel einer Server-ButtonID-Bestätigung; Es muss ID Ihres Fensters ersetzt werden. 0 bis SendGumpSelect(0,100) ist der Fensterindex.
- Die Antwort kann den Gump schließen und die Indizes ändern. Gesendet bedeutet lokales Senden, das Ergebnis einer vom Server nicht bestätigten Operation.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpcheckbox-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-numgumpcheckbox-uonumgumpcheckboxgumpindex-cbid-value--uonumgumpcheckboxanyanyany"></a>
#### `UO.NumGumpCheckBox(gumpIndex, cbid, value)` — `UO.NumGumpCheckBox(Any,Any,Any)`

**Parameter:** `gumpIndex` (Any), `cbid` (Any), `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7784e001c8ba1ba0).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](DE-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpradiobutton"></a>

[Українська](UO-Commands-24#entry-api-uo-numgumpradiobutton) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpradiobutton) · [English](EN-UO-Commands-18#entry-api-uo-numgumpradiobutton) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumpradiobutton) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpradiobutton) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpradiobutton) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpradiobutton) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumpradiobutton) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpradiobutton) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpradiobutton)

<a name="entry-api-uo-numgumpradiobutton-uonumgumpradiobutton"></a>
## UO.NumGumpRadiobutton

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-numgumpradiobutton-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.NumGumpRadiobutton(object? gumpIndex, object? radiobuttonID, object? value);
```

Legt den Status eines Optionsfelds in einem Server anhand des Index fest.

<a name="entry-api-uo-numgumpradiobutton-parameter"></a>
### Parameter

- `gumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.
- `radiobuttonID` – int – das genaue ID-Element aus der Gump-Beschreibung. Dies ist nicht die Seriennummer des Elements; das fehlende ID wird nicht durch einen Index ersetzt.
- `value` - int - 1 aktivieren/auswählen, 0 deaktivieren. Numerische Werte ungleich Null, true und geprüft werden ebenfalls erkannt. 0 und 1 werden empfohlen.

<a name="entry-api-uo-numgumpradiobutton-rückgabewert"></a>
### Rückgabewert

int (bool) — 1, wenn das erforderliche Element gefunden wird und sein Endwert mit dem angegebenen übereinstimmt; 0, wenn der Index ungültig ist, der ID/Elementtyp fehlt oder wenn das Feld keinen genauen Wert angenommen hat. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-numgumpradiobutton-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ändert den lokalen Status. Die Felder und aktivierten Optionsfelder werden gesendet, gefolgt von der Schaltflächenantwort.
- Durch die Auswahl eines Optionsfelds wird die Auswahl des benachbarten Optionsfelds derselben Gruppe aufgehoben. Normale Kontrollkästchen sind unabhängig.

<a name="entry-api-uo-numgumpradiobutton-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-numgumpradiobutton-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.NumGumpRadiobutton(0, 33, 1);
UO.Print("NumGumpRadiobutton: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpradiobutton-1-stellen-sie-den-wert-ein-und-überprüfen-sie-das-ergebnis--direktes-skript"></a>
#### 1. Stellen Sie den Wert ein und überprüfen Sie das Ergebnis – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex; 33 – genaue RadiobuttonID; 1 – neuer Wert. Ersetzen Sie 33 durch ID aus Ihrem Gump.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpradiobutton-2-wert-löschen--skriptfunktion"></a>
#### 2. Wert löschen – Skriptfunktion

**Parameter und Ablauf:**

- 0 löscht das Feld oder deaktiviert es. Es wird der Erfolg der Änderung zurückgegeben, nicht der neue Wert des Feldes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumpradiobutton-3-vor-der-antwort-ausfüllen--skriptklasse"></a>
#### 3. Vor der Antwort ausfüllen – Skriptklasse

**Parameter und Ablauf:**

- 100 – Beispiel einer Server-ButtonID-Bestätigung; Es muss ID Ihres Fensters ersetzt werden. 0 bis SendGumpSelect(0,100) ist der Fensterindex.
- Die Antwort kann den Gump schließen und die Indizes ändern. Gesendet bedeutet lokales Senden, das Ergebnis einer vom Server nicht bestätigten Operation.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpradiobutton-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-numgumpradiobutton-uonumgumpradiobuttongumpindex-radiobuttonid-value--uonumgumpradiobuttonanyanyany"></a>
#### `UO.NumGumpRadiobutton(gumpIndex, radiobuttonID, value)` — `UO.NumGumpRadiobutton(Any,Any,Any)`

**Parameter:** `gumpIndex` (Any), `radiobuttonID` (Any), `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f7b8d2ff632f4086).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](DE-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumptextentry"></a>

[Українська](UO-Commands-24#entry-api-uo-numgumptextentry) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumptextentry) · [English](EN-UO-Commands-18#entry-api-uo-numgumptextentry) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumptextentry) · [Français](FR-UO-Commands-20#entry-api-uo-numgumptextentry) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumptextentry) · [Español](ES-UO-Commands-19#entry-api-uo-numgumptextentry) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumptextentry) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumptextentry) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumptextentry)

<a name="entry-api-uo-numgumptextentry-uonumgumptextentry"></a>
## UO.NumGumpTextEntry

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-numgumptextentry-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.NumGumpTextEntry(object? gumpIndex, object? textEntryID, object? value);
```

Legt den Text des Eingabefelds im Server nach Index fest.

<a name="entry-api-uo-numgumptextentry-parameter"></a>
### Parameter

- `gumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.
- `textEntryID` – int – das genaue ID-Element aus der Gump-Beschreibung. Dies ist nicht die Seriennummer des Elements; das fehlende ID wird nicht durch einen Index ersetzt.
- `value` - string – neuer Text. Eine leere Zeichenfolge löscht das Feld; Längen-/Zeichenbeschränkungen für das Feld selbst bleiben erhalten.

<a name="entry-api-uo-numgumptextentry-rückgabewert"></a>
### Rückgabewert

int (bool) — 1, wenn das erforderliche Element gefunden wird und sein Endwert mit dem angegebenen übereinstimmt; 0, wenn der Index ungültig ist, der ID/Elementtyp fehlt oder wenn das Feld keinen genauen Wert angenommen hat. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-numgumptextentry-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ändert den lokalen Status. Die Felder und aktivierten Optionsfelder werden gesendet, gefolgt von der Schaltflächenantwort.
- Durch die Auswahl eines Optionsfelds wird die Auswahl des benachbarten Optionsfelds derselben Gruppe aufgehoben. Normale Kontrollkästchen sind unabhängig.

<a name="entry-api-uo-numgumptextentry-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-numgumptextentry-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.NumGumpTextEntry(0, 33, "500");
UO.Print("NumGumpTextEntry: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumptextentry-1-stellen-sie-den-wert-ein-und-überprüfen-sie-das-ergebnis--direktes-skript"></a>
#### 1. Stellen Sie den Wert ein und überprüfen Sie das Ergebnis – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex; 33 – exaktes TextEntryID; „500“ ist der neue Wert. Ersetzen Sie 33 durch ID aus Ihrem Gump.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumptextentry-2-wert-löschen--skriptfunktion"></a>
#### 2. Wert löschen – Skriptfunktion

**Parameter und Ablauf:**

- '' löscht das Feld oder deaktiviert es. Es wird der Erfolg der Änderung zurückgegeben, nicht der neue Wert des Feldes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumptextentry-3-vor-der-antwort-ausfüllen--skriptklasse"></a>
#### 3. Vor der Antwort ausfüllen – Skriptklasse

**Parameter und Ablauf:**

- 100 – Beispiel einer Server-ButtonID-Bestätigung; Es muss ID Ihres Fensters ersetzt werden. 0 bis SendGumpSelect(0,100) ist der Fensterindex.
- Die Antwort kann den Gump schließen und die Indizes ändern. Gesendet bedeutet lokales Senden, das Ergebnis einer vom Server nicht bestätigten Operation.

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
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumptextentry-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-numgumptextentry-uonumgumptextentrygumpindex-textentryid-value--uonumgumptextentryanyanyany"></a>
#### `UO.NumGumpTextEntry(gumpIndex, textEntryID, value)` — `UO.NumGumpTextEntry(Any,Any,Any)`

**Parameter:** `gumpIndex` (Any), `textEntryID` (Any), `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-52edb019b57501d2).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](DE-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-objatlayer"></a>

[Українська](UO-Commands-24#entry-api-uo-objatlayer) · [Русский](RU-UO-Commands-24#entry-api-uo-objatlayer) · [English](EN-UO-Commands-18#entry-api-uo-objatlayer) · [Deutsch](DE-UO-Commands-20#entry-api-uo-objatlayer) · [Français](FR-UO-Commands-20#entry-api-uo-objatlayer) · [Italiano](IT-UO-Commands-19#entry-api-uo-objatlayer) · [Español](ES-UO-Commands-19#entry-api-uo-objatlayer) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-objatlayer) · [日本語](JA-UO-Commands-21#entry-api-uo-objatlayer) · [한국어](KO-UO-Commands-20#entry-api-uo-objatlayer)

<a name="entry-api-uo-objatlayer-uoobjatlayer"></a>
## UO.ObjAtLayer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-objatlayer-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ObjAtLayer(object? layer);
```

Findet einen Gegenstand auf der angegebenen Ebene der Ausrüstung Ihres eigenen Charakters.

<a name="entry-api-uo-objatlayer-parameter"></a>
### Parameter

- `layer` – Ein erforderliches Argument: Layer-Nummer 1..29 oder ein Zeichenfolgenname aus der Liste unten. Die Zahl 0 und der Name Invalid ergeben 0. Groß-/Kleinschreibung und nachgestellte Leerzeichen des Namens werden ignoriert. Ein unbekannter Zeichenfolgenname verursacht einen Skriptfehler; Die Zahlenfolge „1“ ersetzt nicht die Zahl 1.

<a name="entry-api-uo-objatlayer-rückgabewert"></a>
### Rückgabewert

Die numerische Form gibt int - serial für das Element oder 0 für eine leere/ungültige Ebene zurück. Die Zeichenfolgenform gibt string der Form „0x40001001“ zurück, wenn das Element gefunden wird, andernfalls int 0. Dies ist der ID des Artikels, nicht die Schichtnummer, graphic/type oder die Menge. Metadaten object? Die Zeichenfolgenform spiegelt zwei mögliche Ergebnistypen wider.

<a name="entry-api-uo-objatlayer-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Gerätedaten self werden geprüft. Das Team öffnet die Tasche nicht, legt den Artikel nicht an und sendet auch keine Inspektionsanfrage.
- Zahlen außerhalb von 1..29 ergeben 0 ohne Modulo-Konvertierung 256; Beispielsweise kann 257 nicht die rechte Hand auswählen.
- Alle unterstützten numerischen Ebenen und Zeichenfolgennamen:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

<a name="entry-api-uo-objatlayer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-objatlayer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial) UO.Print("Equipped serial: " + serial);
else UO.Print("The layer is empty");
```

<a name="entry-api-uo-objatlayer-1-element-in-der-rechten-hand-nach-ebenenname--direktes-skript"></a>
#### 1. Element in der rechten Hand nach Ebenenname – direktes Skript

**Parameter und Ablauf:**

- Rhand wählt die Ebene 1 aus. Bei Erfolg ist hand eine Hex-Zeichenfolge; falls nicht vorhanden, die Nummer 0.
- Mit Convert.ToString können Sie beide möglichen Typen ausgeben. Das Ergebnis kann nicht als graphic der Waffe angesehen werden.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayer-2-zahlenebene-und-artikeleigenschaften--skriptfunktion"></a>
#### 2. Zahlenebene und Artikeleigenschaften – Skriptfunktion

**Parameter und Ablauf:**

- Die Zahl 2 wählt TwoHanded. Dieses Formular gibt immer int zurück.
- Exists prüft, ob das Element zum Lesen seiner Eigenschaften verfügbar ist. GetGraphic gibt ein separates type zurück.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayer-3-holen-sie-sich-den-rucksack-und-suchen-sie-nach-einer-ungültigen-ebene--skriptklasse"></a>
#### 3. Holen Sie sich den Rucksack und suchen Sie nach einer ungültigen Ebene – Skriptklasse

**Parameter und Ablauf:**

- 21 – Schicht Backpack; Ergebnis 0 ist vor dem Laden der Ausrüstung möglich.
- 257 liegt außerhalb der Liste und ergibt immer 0. Dies ist keine alternative Bezeichnung für die 1-Schicht.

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-objatlayer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-objatlayer-uoobjatlayerlayer--uoobjatlayerany"></a>
#### `UO.ObjAtLayer(layer)` — `UO.ObjAtLayer(Any)`

**Parameter:** `layer` (Any/String)

**Ergebnis:** `dynamic` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-28339a76fe87e261).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(ObjAtLayer(Text(0)))`.
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](DE-Runtime-Helpers-E#helper-e3833f35f4752c8a): `ObjAtLayer(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](DE-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "objatlayer":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String

                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

<a name="entry-api-uo-objatlayer-uoobjatlayerlayer--uoobjatlayerstring"></a>
#### `UO.ObjAtLayer(layer)` — `UO.ObjAtLayer(String)`

**Parameter:** `layer` (Any/String)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](DE-Runtime-Helpers-E#helper-e3833f35f4752c8a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](DE-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](DE-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue ObjAtLayer(string layer)

        {

            var id = bridge.ObjAtLayer(ConvertLayer(layer));

            if (id == 0)

                return InjectionValue.Zero;



            return new InjectionValue("0x" + id.ToString("X8"));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-objatlayerex"></a>

[Українська](UO-Commands-24#entry-api-uo-objatlayerex) · [Русский](RU-UO-Commands-24#entry-api-uo-objatlayerex) · [English](EN-UO-Commands-18#entry-api-uo-objatlayerex) · [Deutsch](DE-UO-Commands-20#entry-api-uo-objatlayerex) · [Français](FR-UO-Commands-20#entry-api-uo-objatlayerex) · [Italiano](IT-UO-Commands-19#entry-api-uo-objatlayerex) · [Español](ES-UO-Commands-20#entry-api-uo-objatlayerex) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex) · [日本語](JA-UO-Commands-21#entry-api-uo-objatlayerex) · [한국어](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-objatlayerex-uoobjatlayerex"></a>
## UO.ObjAtLayerEx

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-objatlayerex-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ObjAtLayerEx(object? layerType, object? playerID);
```

Liest ein Element/Container in der angegebenen Ebene für das angegebene geladene Zeichen.

<a name="entry-api-uo-objatlayerex-parameter"></a>
### Parameter

- `layerType` – Numerische Nummer der Ebene 1..29. Akzeptiert eine Ganzzahl oder eine numerische Zeichenfolge, z. B. 26 oder „0x1A“. String-Namen Rhand/ShopBuyRestock und Bare-Layer-Konstanten werden hier nicht in Zahlen umgewandelt. Verwenden Sie eine Zahl.
- `playerID` – Zeichenserie/mobile, eine Zahl, eine Hexadezimalzeichenfolge oder ein auflösbarer Objektname, z. B. „self“/„lasttarget“. Grafik/type des Artikels oder ID des Behälters selbst sind nicht geeignet.

<a name="entry-api-uo-objatlayerex-rückgabewert"></a>
### Rückgabewert

int: serial des Artikels/Behälters auf der Ebene oder 0, wenn die Ebene leer/unbekannt ist, die Nummer ungültig ist oder kein Mobiltelefon geladen ist. Dies ist nicht bool oder eine Layer-Nummer.

<a name="entry-api-uo-objatlayerex-verhalten"></a>
### Verhalten

- Das Lesen erfolgt lokal, ohne Ziel, Kauf, Containeröffnung und Netzwerkanfrage.
- Der Bereich 1..29 wird überprüft. Das Konvertieren eines ungeeigneten Zeichenfolgenparameters kann zu einem Fehler führen. Anstelle einer Nummer sollte kein beliebiger Layername übergeben werden.
- Für ein benutzerdefiniertes Zeichen mit einem String-Layer-Namen ist ein separates UO.ObjAtLayer verfügbar. Verwechseln Sie die Ebene nicht mit world Z, dem statischen Index oder der Gump-Koordinate.

<a name="entry-api-uo-objatlayerex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-objatlayerex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ObjAtLayerEx(26, UO.GetSerial("lasttarget"));
UO.Print("ObjAtLayerEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-objatlayerex-1-erhalten-sie-einen-lagercontainer-und-listen-sie-produkte-auf--direktes-skript"></a>
#### 1. Erhalten Sie einen Lagercontainer und listen Sie Produkte auf – direktes Skript

**Parameter und Ablauf:**

- LayerType=26; PlayerID=Anbieter; shop – serial Container. Bei GetContent wird der Shop übergeben, nicht die Layernummer.
- Das Array wird von 0 bis zur Länge minus 1 indiziert. Jedes Element ist serial. Ein leeres Array bedeutet, dass keine unmittelbaren Elemente geladen sind; Der Kauf wird nicht erfüllt.

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayerex-2-wählen-sie-die-ware-des-gewünschten-graphic-aus-und-zählen-sie-die-einheiten--skriptfunktion"></a>
#### 2. Wählen Sie die Ware des gewünschten graphic aus und zählen Sie die Einheiten – Skriptfunktion

**Parameter und Ablauf:**

- wantedType ist graphic und Artikel ist ID eines einzelnen Artikels. stacks zählt Datensätze/Stacks; Einheiten addiert die darin enthaltene Zahl.
- Hierbei handelt es sich um die bereits erhaltene Menge und nicht um den durch einen zukünftigen Kauf garantierten Restbetrag. Hier ist kein Preis angegeben.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayerex-3-vergleichen-sie-drei-speicherebenen-durch-die-vollständige-prozedur--skriptklasse"></a>
#### 3. Vergleichen Sie drei Speicherebenen durch die vollständige Prozedur – Skriptklasse

**Parameter und Ablauf:**

- ShowVendorLayer wird vollständig deklariert. Anbieter – ID NPC, layerNumber – 26/27/28, Bildunterschrift – nur Unterschrift.
- Die Container sind dem Kunden möglicherweise unbekannt. 0 wird vor GetContent geprüft: Ein explizites GetContent(0) würde bedeuten, dass nach Gegenständen am Boden gefragt wird, was hier nicht erforderlich ist.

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-objatlayerex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-objatlayerex-uoobjatlayerexlayertype-playerid--uoobjatlayerexanyany"></a>
#### `UO.ObjAtLayerEx(layerType, playerID)` — `UO.ObjAtLayerEx(Any,Any)`

**Parameter:** `layerType` (Any), `playerID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7a35ccd56cf11be0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](DE-Runtime-Helpers-4#helper-4c0cced5e4e97076): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "objatlayerex": return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-obstaclelookahead"></a>

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead"></a>
<a name="entry-api-uo-obstaclelookahead-uoobstaclelookahead"></a>
## UO.ObstacleLookAhead

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-obstaclelookahead)

[Українська](UO-Topic-gameplay-settings#uo-obstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead)

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-signatures"></a>
<a name="entry-api-uo-obstaclelookahead-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-purpose"></a>
<a name="entry-api-uo-obstaclelookahead-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Vorausschau auf dem Weg.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-parameters"></a>
<a name="entry-api-uo-obstaclelookahead-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Vorausschau auf dem Weg. Weltkacheln. Der Wert wird auf 0…5 begrenzt. |

Keine Parameter. → getter.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-returns"></a>
<a name="entry-api-uo-obstaclelookahead-rückgabewert"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `3`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-ownership"></a>
<a name="entry-api-uo-obstaclelookahead-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-behavior"></a>
<a name="entry-api-uo-obstaclelookahead-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Step-Befehle verwenden den lokalen begrenzten Umgehungsplaner. Die Suche arbeitet in kleinen Abschnitten; Budget 0 deaktiviert Umwege. Auch bei Vorausschau 0 wird die nächste Kachel geprüft. MoveTo-Routen besitzen eigene explizite Parameter.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-examples"></a>
<a name="entry-api-uo-obstaclelookahead-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-chat"></a>
<a name="entry-api-uo-obstaclelookahead-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-related"></a>
<a name="entry-api-uo-obstaclelookahead-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleScanDistance](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance)


<a name="entry-api-uo-obstaclescandistance"></a>

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance"></a>
<a name="entry-api-uo-obstaclescandistance-uoobstaclescandistance"></a>
## UO.ObstacleScanDistance

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-obstaclescandistance)

[Українська](UO-Topic-gameplay-settings#uo-obstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance)

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-signatures"></a>
<a name="entry-api-uo-obstaclescandistance-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-purpose"></a>
<a name="entry-api-uo-obstaclescandistance-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — seitliches Umgehungsbudget.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-parameters"></a>
<a name="entry-api-uo-obstaclescandistance-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | seitliches Umgehungsbudget. Weltkacheln. Der Wert wird auf 0…5 begrenzt. |

Keine Parameter. → getter.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-returns"></a>
<a name="entry-api-uo-obstaclescandistance-rückgabewert"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `2`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-ownership"></a>
<a name="entry-api-uo-obstaclescandistance-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-behavior"></a>
<a name="entry-api-uo-obstaclescandistance-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Step-Befehle verwenden den lokalen begrenzten Umgehungsplaner. Die Suche arbeitet in kleinen Abschnitten; Budget 0 deaktiviert Umwege. Auch bei Vorausschau 0 wird die nächste Kachel geprüft. MoveTo-Routen besitzen eigene explizite Parameter.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-examples"></a>
<a name="entry-api-uo-obstaclescandistance-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-chat"></a>
<a name="entry-api-uo-obstaclescandistance-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-related"></a>
<a name="entry-api-uo-obstaclescandistance-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleLookAhead](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead)


<a name="entry-api-uo-online"></a>

[Українська](UO-Commands-24#entry-api-uo-online) · [Русский](RU-UO-Commands-24#entry-api-uo-online) · [English](EN-UO-Commands-18#entry-api-uo-online) · [Deutsch](DE-UO-Commands-20#entry-api-uo-online) · [Français](FR-UO-Commands-20#entry-api-uo-online) · [Italiano](IT-UO-Commands-20#entry-api-uo-online) · [Español](ES-UO-Commands-20#entry-api-uo-online) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-online) · [日本語](JA-UO-Commands-22#entry-api-uo-online) · [한국어](KO-UO-Commands-20#entry-api-uo-online)

<a name="entry-api-uo-online-uoonline"></a>
## UO.Online

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-online-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Online();
```

Überprüft, ob sich die aktuelle Sitzung in der Spielwelt befindet und ob ihre Spielverbindung geöffnet ist. Verwenden Sie es vor einer Charakteraktion oder während Sie auf den Eintritt warten.

<a name="entry-api-uo-online-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-online-rückgabewert"></a>
### Rückgabewert

int. 1 - es gibt gleichzeitig einen Spieler, eine geladene Karte und einen aktiven Spielsockel; sonst 0. Ein geöffnetes Client-Fenster, eine Zeichenliste oder eine TCP-Verbindung in der Anmeldephase bedeuten nicht 1. Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Ergebnis prüfen != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-online-verhalten"></a>
### Verhalten

- Es gibt keine Parameter: serial, type, Charaktername und IP können nicht übertragen werden. UO.Online(), UO.Connected() und UO.IsOnline() überprüfen dasselbe. Dies ist der Status des jeweiligen Sitzungseigentümers, nicht eines anderen Managerprofils.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

<a name="entry-api-uo-online-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-online-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="entry-api-uo-online-1-führe-die-spielfertigkeit-nicht-offline-aus--direktes-skript"></a>
#### 1. Führe die Spielfertigkeit nicht offline aus – direktes Skript

**Parameter und Ablauf:**

- false entspricht 0. Return beendet Main zu UseSkill. Verstecken ist der einzige Parameter von UseSkill, dem Namen der Fertigkeit. Bei 1 fordert das Skript nur zur Nutzung des Skills auf; Das Ergebnis hängt vom Status des Charakters und des Servers ab.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
if (Truth(Truth(UO.Online()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-online-2-verbindung-anfordern-wenn-keine-verbindung-besteht--skriptfunktion"></a>
#### 2. Verbindung anfordern, wenn keine Verbindung besteht – Skriptfunktion

**Parameter und Ablauf:**

- Beim Vergleich mit 0 wird die aktuelle Verbindung überprüft, nicht die Einstellung für die automatische Wiederverbindung. Connect ohne Argumente verwendet die gespeicherten Einstellungen und wartet nicht, bis die Anmeldung abgeschlossen ist. Das Wiederholen eines Befehls während einer bereits gestarteten Anmeldung sollte keine zweite Sitzung erzeugen.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Online() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-online-3-warten-sie-bis-die-welt-mit-zeitlimit-bereit-ist--szenarioklasse"></a>
#### 3. Warten Sie, bis die Welt mit Zeitlimit bereit ist – Szenarioklasse

**Parameter und Ablauf:**

- WaitForWorld(timeoutMs) ist eine vollständig angezeigte benutzerdefinierte Funktion, kein integrierter Befehl. 5000 – Budget in ms, UO.Wait(50) – Prüfintervall. Ein negativer Wert ergibt false; 0 erlaubt nur eine vorgefertigte Welt. Timer misst Sekunden, daher wird die Differenz mit 1000 multipliziert. Autopause muss vorher ausgeschaltet werden, andernfalls wird Main beendet. Die Funktion ruft Connect nicht auf und bricht die gestartete Eingabe nicht ab, wenn die Zeit abgelaufen ist.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Online())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-online-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](DE-Runtime-Helpers-C#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-opendoor"></a>

<a name="entry-api-uo-opendoor-uoopendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement-Part-2#uo-opendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-opendoor) · [English](EN-UO-Topic-movement-Part-2#uo-opendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-opendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-opendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-opendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-opendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-opendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-opendoor)

<a name="entry-api-uo-opendoor-uo-opendoor-c-signaturen"></a>
<a name="entry-api-uo-opendoor-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.OpenDoor();
```

Fordert an, dass die Tür für den Charakter geöffnet wird.

<a name="entry-api-uo-opendoor-uo-opendoor-parameter"></a>
<a name="entry-api-uo-opendoor-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-opendoor-uo-opendoor-rückgabewert"></a>
<a name="entry-api-uo-opendoor-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-opendoor-uo-opendoor-verhalten"></a>
<a name="entry-api-uo-opendoor-verhalten"></a>
### Verhalten

- OpenDoor ruft GameActions.OpenDoor über Invoke auf. Serientüren werden nicht akzeptiert; Die Such- und Erkennungsregeln gehören zu GameActions/server.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="entry-api-uo-opendoor-uo-opendoor-eigenständige-c-skripte"></a>
<a name="entry-api-uo-opendoor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-opendoor-uo-opendoor-einfaches-beispiel"></a>
<a name="entry-api-uo-opendoor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="entry-api-uo-opendoor-uo-opendoor-1-direkter-aufruf--direktes-skript"></a>
<a name="entry-api-uo-opendoor-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert an, dass die Tür für den Charakter geöffnet wird.

```csharp
UO.OpenDoor();
```

<a name="entry-api-uo-opendoor-uo-opendoor-2-explizite-option--skriptfunktion"></a>
<a name="entry-api-uo-opendoor-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- OpenDoor ruft GameActions.OpenDoor über Invoke auf. Serientüren werden nicht akzeptiert; Die Such- und Erkennungsregeln gehören zu GameActions/server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-opendoor-uo-opendoor-3-vollständige-hilfsfunktion--skriptklasse"></a>
<a name="entry-api-uo-opendoor-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-opendoor-uo-opendoor-implementierung-des-befehls"></a>
<a name="entry-api-uo-opendoor-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-opendoor-uo-opendoor-uoopendoor--uoopendoor"></a>
<a name="entry-api-uo-opendoor-uoopendoor--uoopendoor"></a>
#### `UO.OpenDoor()` — `UO.OpenDoor()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-C#helper-c0d3da23d94e3998).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](DE-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---


<a name="entry-api-uo-paralyzed"></a>

[Українська](UO-Commands-24#entry-api-uo-paralyzed) · [Русский](RU-UO-Commands-24#entry-api-uo-paralyzed) · [English](EN-UO-Commands-19#entry-api-uo-paralyzed) · [Deutsch](DE-UO-Commands-20#entry-api-uo-paralyzed) · [Français](FR-UO-Commands-20#entry-api-uo-paralyzed) · [Italiano](IT-UO-Commands-20#entry-api-uo-paralyzed) · [Español](ES-UO-Commands-20#entry-api-uo-paralyzed) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-paralyzed) · [日本語](JA-UO-Commands-22#entry-api-uo-paralyzed) · [한국어](KO-UO-Commands-20#entry-api-uo-paralyzed)

<a name="entry-api-uo-paralyzed-uoparalyzed"></a>
## UO.Paralyzed

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-paralyzed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Paralyzed();
int UO.Paralyzed(object? value);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="entry-api-uo-paralyzed-parameter"></a>
### Parameter

- `value` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="entry-api-uo-paralyzed-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="entry-api-uo-paralyzed-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="entry-api-uo-paralyzed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-paralyzed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Paralyzed();
UO.Print("Paralyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-paralyzed-1-testen-sie-sich-selbst-über-true--direktskript"></a>
#### 1. Testen Sie sich selbst über true – Direktskript

**Parameter und Ablauf:**

- Leere Klammern wählen self. Der Staat speichert einen Schnappschuss der Flagge. true ist die numerische Konstante 1.
- Ein Ergebnis von false schließt eine Wand, mangelnde Ausdauer oder einen anderen Grund für das Anhalten nicht aus.

```csharp
var state = UO.Paralyzed();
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

<a name="entry-api-uo-paralyzed-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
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
        var state = UO.Paralyzed(target);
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

<a name="entry-api-uo-paralyzed-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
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
        while (Truth(Truth(UO.Paralyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Paralyzed()) == false))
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
<a name="entry-api-uo-paralyzed-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-paralyzed-uoparalyzed--uoparalyzed"></a>
#### `UO.Paralyzed()` — `UO.Paralyzed()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-54eaf71af84ac0d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "paralyzed": return new InjectionValue(bridge.GetLocked(bridge.Self));
```

<a name="entry-api-uo-paralyzed-uoparalyzedvalue--uoparalyzedany"></a>
#### `UO.Paralyzed(value)` — `UO.Paralyzed(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Paralyzed]`](DE-Runtime-Helpers-A#helper-ae0a936722d56b88).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-3#helper-3af2b32770c25baa).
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


<a name="entry-api-uo-partyacceptinvite"></a>

[Українська](UO-Commands-24#entry-api-uo-partyacceptinvite) · [Русский](RU-UO-Commands-24#entry-api-uo-partyacceptinvite) · [English](EN-UO-Commands-19#entry-api-uo-partyacceptinvite) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Français](FR-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Español](ES-UO-Commands-20#entry-api-uo-partyacceptinvite) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyacceptinvite) · [日本語](JA-UO-Commands-22#entry-api-uo-partyacceptinvite) · [한국어](KO-UO-Commands-20#entry-api-uo-partyacceptinvite)

<a name="entry-api-uo-partyacceptinvite-uopartyacceptinvite"></a>
## UO.PartyAcceptInvite

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-partyacceptinvite-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.PartyAcceptInvite();
```

Akzeptiert die gespeicherte Einladung zur Gruppe.

<a name="entry-api-uo-partyacceptinvite-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-partyacceptinvite-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-partyacceptinvite-verhalten"></a>
### Verhalten

- PartyAcceptInvite, wenn Party.Inviter ungleich Null ist, sendet RequestPartyAccept, weist lokal Leader=Inviter zu und löscht Inviter. Ohne Einladung gibt es keine Aktion.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="entry-api-uo-partyacceptinvite-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-partyacceptinvite-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.PartyAcceptInvite");
UO.PartyAcceptInvite();
```

<a name="entry-api-uo-partyacceptinvite-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Akzeptiert die gespeicherte Einladung zur Gruppe.

```csharp
UO.PartyAcceptInvite();
```

<a name="entry-api-uo-partyacceptinvite-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PartyAcceptInvite, wenn Party.Inviter ungleich Null ist, sendet RequestPartyAccept, weist lokal Leader=Inviter zu und löscht Inviter. Ohne Einladung gibt es keine Aktion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="entry-api-uo-partyacceptinvite-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyacceptinvite-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-partyacceptinvite-uopartyacceptinvite--uopartyacceptinvite"></a>
#### `UO.PartyAcceptInvite()` — `UO.PartyAcceptInvite()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7e84cbf9516be394).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](DE-Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partycanlootme"></a>

[Українська](UO-Commands-24#entry-api-uo-partycanlootme) · [Русский](RU-UO-Commands-24#entry-api-uo-partycanlootme) · [English](EN-UO-Commands-19#entry-api-uo-partycanlootme) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partycanlootme) · [Français](FR-UO-Commands-20#entry-api-uo-partycanlootme) · [Italiano](IT-UO-Commands-20#entry-api-uo-partycanlootme) · [Español](ES-UO-Commands-20#entry-api-uo-partycanlootme) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partycanlootme) · [日本語](JA-UO-Commands-22#entry-api-uo-partycanlootme) · [한국어](KO-UO-Commands-20#entry-api-uo-partycanlootme)

<a name="entry-api-uo-partycanlootme-uopartycanlootme"></a>
## UO.PartyCanLootMe

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-partycanlootme-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.PartyCanLootMe(object? value);
```

Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.

<a name="entry-api-uo-partycanlootme-parameter"></a>
### Parameter

- `value` - 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

<a name="entry-api-uo-partycanlootme-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-partycanlootme-verhalten"></a>
### Verhalten

- PartyCanLoot stellt Party.CanLoot lokal ein und ruft RequestPartyLootState auf (aktiviert). Ein Wert ungleich Null schaltet sich ein, 0 schaltet sich aus. Der Server überprüft weiterhin die Regeln.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="entry-api-uo-partycanlootme-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-partycanlootme-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.PartyCanLootMe");
UO.PartyCanLootMe(1);
```

<a name="entry-api-uo-partycanlootme-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.

```csharp
UO.PartyCanLootMe(1);
```

<a name="entry-api-uo-partycanlootme-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PartyCanLoot stellt Party.CanLoot lokal ein und ruft RequestPartyLootState auf (aktiviert). Ein Wert ungleich Null schaltet sich ein, 0 schaltet sich aus. Der Server überprüft weiterhin die Regeln.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

<a name="entry-api-uo-partycanlootme-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partycanlootme-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-partycanlootme-uopartycanlootmevalue--uopartycanlootmeany"></a>
#### `UO.PartyCanLootMe(value)` — `UO.PartyCanLootMe(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-8e3b20d44576e177).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`](DE-Runtime-Helpers-1#helper-1f2ec060ab360d7d): `bridge.PartyCanLoot(Arg(0) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "partycanlootme": bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partydeclineinvite"></a>

[Українська](UO-Commands-24#entry-api-uo-partydeclineinvite) · [Русский](RU-UO-Commands-24#entry-api-uo-partydeclineinvite) · [English](EN-UO-Commands-19#entry-api-uo-partydeclineinvite) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Français](FR-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Italiano](IT-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Español](ES-UO-Commands-20#entry-api-uo-partydeclineinvite) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partydeclineinvite) · [日本語](JA-UO-Commands-22#entry-api-uo-partydeclineinvite) · [한국어](KO-UO-Commands-20#entry-api-uo-partydeclineinvite)

<a name="entry-api-uo-partydeclineinvite-uopartydeclineinvite"></a>
## UO.PartyDeclineInvite

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-partydeclineinvite-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.PartyDeclineInvite();
```

Lehnt eine gespeicherte Gruppeneinladung ab.

<a name="entry-api-uo-partydeclineinvite-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-partydeclineinvite-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-partydeclineinvite-verhalten"></a>
### Verhalten

- PartyDeclineInvite Wenn Party.Inviter ungleich Null ist, wird Send_PartyDecline gesendet und Inviter gelöscht. Ohne Einladung gibt es keine Aktion.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="entry-api-uo-partydeclineinvite-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-partydeclineinvite-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.PartyDeclineInvite");
UO.PartyDeclineInvite();
```

<a name="entry-api-uo-partydeclineinvite-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Lehnt eine gespeicherte Gruppeneinladung ab.

```csharp
UO.PartyDeclineInvite();
```

<a name="entry-api-uo-partydeclineinvite-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PartyDeclineInvite Wenn Party.Inviter ungleich Null ist, wird Send_PartyDecline gesendet und Inviter gelöscht. Ohne Einladung gibt es keine Aktion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="entry-api-uo-partydeclineinvite-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partydeclineinvite-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-partydeclineinvite-uopartydeclineinvite--uopartydeclineinvite"></a>
#### `UO.PartyDeclineInvite()` — `UO.PartyDeclineInvite()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7ce7397bff30c9c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](DE-Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyleave"></a>

[Українська](UO-Commands-24#entry-api-uo-partyleave) · [Русский](RU-UO-Commands-24#entry-api-uo-partyleave) · [English](EN-UO-Commands-19#entry-api-uo-partyleave) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyleave) · [Français](FR-UO-Commands-20#entry-api-uo-partyleave) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyleave) · [Español](ES-UO-Commands-20#entry-api-uo-partyleave) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyleave) · [日本語](JA-UO-Commands-22#entry-api-uo-partyleave) · [한국어](KO-UO-Commands-20#entry-api-uo-partyleave)

<a name="entry-api-uo-partyleave-uopartyleave"></a>
## UO.PartyLeave

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-partyleave-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.PartyLeave();
```

Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.

<a name="entry-api-uo-partyleave-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-partyleave-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-partyleave-verhalten"></a>
### Verhalten

- PartyLeave wenn es einen Player gibt, ruft GameActions auf.RequestPartyQuit(_world.Player); Ohne Player wird nichts gesendet.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="entry-api-uo-partyleave-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-partyleave-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.PartyLeave");
UO.PartyLeave();
```

<a name="entry-api-uo-partyleave-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.

```csharp
UO.PartyLeave();
```

<a name="entry-api-uo-partyleave-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PartyLeave wenn es einen Player gibt, ruft GameActions auf.RequestPartyQuit(_world.Player); Ohne Player wird nichts gesendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InParty()))
    {
        UO.PartyLeave();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partyleave-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.PartyLeave();
        UO.Wait(500);
        UO.Print(UO.InParty());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyleave-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-partyleave-uopartyleave--uopartyleave"></a>
#### `UO.PartyLeave()` — `UO.PartyLeave()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7753cf59007b65e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](DE-Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partymemberslist"></a>

[Українська](UO-Commands-24#entry-api-uo-partymemberslist) · [Русский](RU-UO-Commands-24#entry-api-uo-partymemberslist) · [English](EN-UO-Commands-19#entry-api-uo-partymemberslist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partymemberslist) · [Français](FR-UO-Commands-20#entry-api-uo-partymemberslist) · [Italiano](IT-UO-Commands-20#entry-api-uo-partymemberslist) · [Español](ES-UO-Commands-20#entry-api-uo-partymemberslist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partymemberslist) · [日本語](JA-UO-Commands-22#entry-api-uo-partymemberslist) · [한국어](KO-UO-Commands-20#entry-api-uo-partymemberslist)

<a name="entry-api-uo-partymemberslist-uopartymemberslist"></a>
## UO.PartyMembersList

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-partymemberslist-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.PartyMembersList();
```

Bridge filtert nicht leere Party.Members-Einträge heraus und speichert sie serial in Listenreihenfolge.

<a name="entry-api-uo-partymemberslist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-partymemberslist-rückgabewert"></a>
### Rückgabewert

Array int serial Mitglieder aus lokalen Party.Members. Leere Einträge/Serial=0 sind ausgeschlossen. Das Array ist möglicherweise leer.

<a name="entry-api-uo-partymemberslist-verhalten"></a>
### Verhalten

- Bridge filtert nicht leere Party.Members-Einträge heraus und speichert sie serial in Listenreihenfolge. Der Anruf aktualisiert die Gruppe nicht vom Server und lädt keine Mitglieder ein.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="entry-api-uo-partymemberslist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-partymemberslist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.PartyMembersList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-partymemberslist-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Bridge filtert nicht leere Party.Members-Einträge heraus und speichert sie serial in Listenreihenfolge.

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

<a name="entry-api-uo-partymemberslist-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge filtert nicht leere Party.Members-Einträge heraus und speichert sie serial in Listenreihenfolge. Der Anruf aktualisiert die Gruppe nicht vom Server und lädt keine Mitglieder ein.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var members = UO.PartyMembersList();
    if (Truth(UO.GetArrayLength(members) > 0))
    {
        UO.Print(Hex(members[0]));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partymemberslist-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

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
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partymemberslist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-partymemberslist-uopartymemberslist--uopartymemberslist"></a>
#### `UO.PartyMembersList()` — `UO.PartyMembersList()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f57d4a0c8a2f4e9d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`](DE-Runtime-Helpers-E#helper-e7392d5628e42c16): `bridge.PartyMembersList()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "partymemberslist":

                    return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyprivatemessageto"></a>

[Українська](UO-Commands-24#entry-api-uo-partyprivatemessageto) · [Русский](RU-UO-Commands-24#entry-api-uo-partyprivatemessageto) · [English](EN-UO-Commands-19#entry-api-uo-partyprivatemessageto) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Français](FR-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Español](ES-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyprivatemessageto) · [日本語](JA-UO-Commands-22#entry-api-uo-partyprivatemessageto) · [한국어](KO-UO-Commands-21#entry-api-uo-partyprivatemessageto)

<a name="entry-api-uo-partyprivatemessageto-uopartyprivatemessageto"></a>
## UO.PartyPrivateMessageTo

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-partyprivatemessageto-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.PartyPrivateMessageTo(object? objID, object? msg);
```

Sendet eine private Nachricht an ein Gruppenmitglied.

<a name="entry-api-uo-partyprivatemessageto-parameter"></a>
### Parameter

- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `msg` – Text bis ToString; als übermittelt gespeichert.

<a name="entry-api-uo-partyprivatemessageto-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-partyprivatemessageto-verhalten"></a>
### Verhalten

- PartySay erhält Text(1) und Arg(0); GameActions.SayParty(Text, serial) adressiert die Nachricht an den übermittelten serial. Die Reihenfolge lautet zuerst ObjID, dann Msg.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="entry-api-uo-partyprivatemessageto-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-partyprivatemessageto-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.PartyPrivateMessageTo");
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="entry-api-uo-partyprivatemessageto-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Sendet eine private Nachricht an ein Gruppenmitglied.

```csharp
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="entry-api-uo-partyprivatemessageto-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PartySay erhält Text(1) und Arg(0); GameActions.SayParty(Text, serial) adressiert die Nachricht an den übermittelten serial. Die Reihenfolge lautet zuerst ObjID, dann Msg.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        UO.PartyPrivateMessageTo(id, "Ready");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partyprivatemessageto-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        SendPartyMessage(UO.GetSerial("lasttarget"), "Ready");
        return null;
    }

    void SendPartyMessage(dynamic id, dynamic message)
    {
        if (Truth(id != "0x00000000") && Truth(Len(message) > 0))
        {
            UO.PartyPrivateMessageTo(id, message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyprivatemessageto-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-partyprivatemessageto-uopartyprivatemessagetoobjid-msg--uopartyprivatemessagetoanyany"></a>
#### `UO.PartyPrivateMessageTo(objID, msg)` — `UO.PartyPrivateMessageTo(Any,Any)`

**Parameter:** `objID` (Any), `msg` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-8773db800170fd7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](DE-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(1), Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "partyprivatemessageto": bridge.PartySay(Text(1), Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partysay"></a>

[Українська](UO-Commands-24#entry-api-uo-partysay) · [Русский](RU-UO-Commands-24#entry-api-uo-partysay) · [English](EN-UO-Commands-19#entry-api-uo-partysay) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partysay) · [Français](FR-UO-Commands-20#entry-api-uo-partysay) · [Italiano](IT-UO-Commands-20#entry-api-uo-partysay) · [Español](ES-UO-Commands-20#entry-api-uo-partysay) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partysay) · [日本語](JA-UO-Commands-22#entry-api-uo-partysay) · [한국어](KO-UO-Commands-21#entry-api-uo-partysay)

<a name="entry-api-uo-partysay-uopartysay"></a>
## UO.PartySay

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-partysay-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.PartySay(object? msg);
```

Sendet eine Nachricht an die gesamte Gruppe.

<a name="entry-api-uo-partysay-parameter"></a>
### Parameter

- `msg` – Text bis ToString; als übermittelt gespeichert.

<a name="entry-api-uo-partysay-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-partysay-verhalten"></a>
### Verhalten

- Ruft GameActions.SayParty(Text, 0) auf. Null serial bedeutet Gruppennachricht; Gruppenzusammensetzung und Zustellung werden vom Server bestimmt.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="entry-api-uo-partysay-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-partysay-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.PartySay");
UO.PartySay("Ready");
```

<a name="entry-api-uo-partysay-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Sendet eine Nachricht an die gesamte Gruppe.

```csharp
UO.PartySay("Ready");
```

<a name="entry-api-uo-partysay-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ruft GameActions.SayParty(Text, 0) auf. Null serial bedeutet Gruppennachricht; Gruppenzusammensetzung und Zustellung werden vom Server bestimmt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Ready";
    if (Truth(UO.IsOnline()))
    {
        UO.PartySay(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partysay-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        SendText("Ready");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.PartySay(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partysay-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-partysay-uopartysaymsg--uopartysayany"></a>
#### `UO.PartySay(msg)` — `UO.PartySay(Any)`

**Parameter:** `msg` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-1e4971317e7327c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](DE-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(0), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "partysay": bridge.PartySay(Text(0), 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-petscurrent"></a>

[Українська](UO-Commands-24#entry-api-uo-petscurrent) · [Русский](RU-UO-Commands-24#entry-api-uo-petscurrent) · [English](EN-UO-Commands-19#entry-api-uo-petscurrent) · [Deutsch](DE-UO-Commands-20#entry-api-uo-petscurrent) · [Français](FR-UO-Commands-21#entry-api-uo-petscurrent) · [Italiano](IT-UO-Commands-20#entry-api-uo-petscurrent) · [Español](ES-UO-Commands-20#entry-api-uo-petscurrent) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-petscurrent) · [日本語](JA-UO-Commands-22#entry-api-uo-petscurrent) · [한국어](KO-UO-Commands-21#entry-api-uo-petscurrent)

<a name="entry-api-uo-petscurrent-uopetscurrent"></a>
## UO.PetsCurrent

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-petscurrent-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PetsCurrent();
```

Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat. Followers zeigt die belegten Kontrollplätze, FollowersMax ist deren Gesamtlimit. Hierbei handelt es sich nicht um die Anzahl der Tiere in der Nähe oder um den Bewegungsbefehl Follow.
Liest den Statuszähler deines Charakters: belegte Haustierkontrollplätze.

<a name="entry-api-uo-petscurrent-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-petscurrent-rückgabewert"></a>
### Rückgabewert

int – besetzte Haustierkontrollslots, 0..255 im Client-Modell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

<a name="entry-api-uo-petscurrent-verhalten"></a>
### Verhalten

- Beispielsweise ist 3 von 5 belegt – Steckplatz 2 ist frei. Der Wert 4 kann vier Kreaturen für einen Slot, eine für vier oder eine andere Kombination bedeuten. Für eine Kreatur bei 2 reicht der Check-Slot „Beschäftigt < Maximum“ nicht aus: Sie benötigen Maximum – Aktuell >= 2. Die Kosten einer bestimmten Kreatur und das Limit werden vom Server bestimmt; Ersetzen Sie FollowersMax nicht durch die Konstante 5.
- 0 beweist nicht, dass das Haustier verloren gegangen ist, gestorben ist oder freigelassen wurde: Es kann leer sein oder der Status wurde noch nicht aktualisiert. Ein Anstieg des Zählers ist nur ein zusätzliches Zeichen für einen Kontrollwechsel; Es bestimmt nicht, welche Kreatur gezähmt wird. Überprüfen Sie auch die Nachrichten vom Server und vom Haustier selbst. Diese Plätze sind nicht gleichbedeutend mit Plätzen im Stall.
- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.Followers, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PetsCurrent/Followers meldet belegte Steuerplätze aus seinem Status type >= 3. Ein Haustier kann mehrere Plätze belegen; Die Regeln für beschworene und gezähmte Kreaturen werden vom Server festgelegt. Dies ist nicht die Anzahl der sichtbaren mobile, nicht die Liste der ID Haustiere und nicht die Anzahl der Tiere in der Nähe.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="entry-api-uo-petscurrent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-petscurrent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PetsCurrent();
UO.Print("PetsCurrent: " + Convert.ToString(result));
```

<a name="entry-api-uo-petscurrent-1-berechnen-sie-die-verfügbaren-slots-vor-dem-beenden--direktes-skript"></a>
#### 1. Berechnen Sie die verfügbaren Slots vor dem Beenden – direktes Skript

**Parameter und Ablauf:**

- Strom – Besetzt, Maximum – Grenze, freeSlots – Differenz. Bei einem unbekannten/Null-Limit oder inkonsistenten Daten wird das Beispiel beendet, ohne zu bestätigen, dass der Speicherplatz frei ist. Der Befehl liest nur den neuesten Status, fordert kein neues Update an.

```csharp
var current = UO.PetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petscurrent-2-überprüfen-sie-die-kapazität-vor-der-tierzähmung--skriptfunktion"></a>
#### 2. Überprüfen Sie die Kapazität vor der Tierzähmung – Skriptfunktion

**Parameter und Ablauf:**

- Wählen Sie zunächst das gewünschte Tier aus, sodass dessen ID in lasttarget liegt. requiredSlots=2 – Beispieleinstellung, ersetzen Sie sie durch die tatsächlichen Kosten dieser Kreatur auf Ihrem Server. Wenn nicht genügend Platz vorhanden ist, wird das Ziel nicht festgelegt und die Fertigkeit nicht aufgerufen. Andernfalls wird die Warteschlange des Ziels VOR dem einzelnen Argument UseSkill(„Animal Taming“) vorbereitet. Das Starten eines Versuchs garantiert keinen Erfolg: Geschicklichkeit, Reichweite, Zähmbarkeit und Serverreaktion sind wichtig.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.PetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petscurrent-3-wiederverwendungsprüfung-für-kreaturen-mit-unterschiedlichen-kosten--szenarioklasse"></a>
#### 3. Wiederverwendungsprüfung für Kreaturen mit unterschiedlichen Kosten – Szenarioklasse

**Parameter und Ablauf:**

- CanAddFollower ist ein vollständig deklarierter Benutzerhelfer, kein neuer UO-Befehl. Es gibt 1/true zurück, wenn ein ausreichendes Cache-Limit vorhanden ist, andernfalls 0/false. Der extraSlots-Parameter sind die Kosten der Kreatur, die HINZUGEFÜGT wird, nicht ihr type/ID. 2 – Beispiel; Die Funktion zähmt oder beschwört nicht. Die Prüfung sollte unmittelbar vor der Maßnahme wiederholt werden.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-petscurrent-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-petscurrent-uopetscurrent--uopetscurrent"></a>
#### `UO.PetsCurrent()` — `UO.PetsCurrent()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-eca220c08b7a2a78).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](DE-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "petscurrent": return new InjectionValue(bridge.Followers);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-petsmax"></a>

[Українська](UO-Commands-24#entry-api-uo-petsmax) · [Русский](RU-UO-Commands-24#entry-api-uo-petsmax) · [English](EN-UO-Commands-19#entry-api-uo-petsmax) · [Deutsch](DE-UO-Commands-20#entry-api-uo-petsmax) · [Français](FR-UO-Commands-21#entry-api-uo-petsmax) · [Italiano](IT-UO-Commands-20#entry-api-uo-petsmax) · [Español](ES-UO-Commands-20#entry-api-uo-petsmax) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-petsmax) · [日本語](JA-UO-Commands-22#entry-api-uo-petsmax) · [한국어](KO-UO-Commands-21#entry-api-uo-petsmax)

<a name="entry-api-uo-petsmax-uopetsmax"></a>
## UO.PetsMax

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-petsmax-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PetsMax();
```

Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat. Followers zeigt die belegten Kontrollplätze, FollowersMax ist deren Gesamtlimit. Hierbei handelt es sich nicht um die Anzahl der Tiere in der Nähe oder um den Bewegungsbefehl Follow.
Liest den Statuszähler deines Charakters: maximale Anzahl an Haustierkontrollslots.

<a name="entry-api-uo-petsmax-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-petsmax-rückgabewert"></a>
### Rückgabewert

int – maximale Haustierkontrollslots, 0..255 im Client-Modell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

<a name="entry-api-uo-petsmax-verhalten"></a>
### Verhalten

- Beispielsweise ist 3 von 5 belegt – Steckplatz 2 ist frei. Der Wert 4 kann vier Kreaturen für einen Slot, eine für vier oder eine andere Kombination bedeuten. Für eine Kreatur bei 2 reicht der Check-Slot „Beschäftigt < Maximum“ nicht aus: Sie benötigen Maximum – Aktuell >= 2. Die Kosten einer bestimmten Kreatur und das Limit werden vom Server bestimmt; Ersetzen Sie FollowersMax nicht durch die Konstante 5.
- 0 beweist nicht, dass das Haustier verloren gegangen ist, gestorben ist oder freigelassen wurde: Es kann leer sein oder der Status wurde noch nicht aktualisiert. Ein Anstieg des Zählers ist nur ein zusätzliches Zeichen für einen Kontrollwechsel; Es bestimmt nicht, welche Kreatur gezähmt wird. Überprüfen Sie auch die Nachrichten vom Server und vom Haustier selbst. Diese Plätze sind nicht gleichbedeutend mit Plätzen im Stall.
- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.FollowersMax, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PetsMax/FollowersMax meldet das gesamte Slot-Limit, das der Server ab dem Status type >= 3 zulässt, nicht freie Slots. Möglicherweise sind mehr Slots als das Limit belegt. Betrachten Sie die freie Kapazität als Maximum – Strom, und ersetzen Sie das negative Ergebnis durch 0. Das Team gibt nichts frei, zähmt nichts und ruft nichts auf.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="entry-api-uo-petsmax-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-petsmax-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PetsMax();
UO.Print("PetsMax: " + Convert.ToString(result));
```

<a name="entry-api-uo-petsmax-1-berechnen-sie-die-verfügbaren-slots-vor-dem-beenden--direktes-skript"></a>
#### 1. Berechnen Sie die verfügbaren Slots vor dem Beenden – direktes Skript

**Parameter und Ablauf:**

- Strom – Besetzt, Maximum – Grenze, freeSlots – Differenz. Bei einem unbekannten/Null-Limit oder inkonsistenten Daten wird das Beispiel beendet, ohne zu bestätigen, dass der Speicherplatz frei ist. Der Befehl liest nur den neuesten Status, fordert kein neues Update an.

```csharp
var current = UO.Followers();
var maximum = UO.PetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petsmax-2-überprüfen-sie-die-kapazität-vor-der-tierzähmung--skriptfunktion"></a>
#### 2. Überprüfen Sie die Kapazität vor der Tierzähmung – Skriptfunktion

**Parameter und Ablauf:**

- Wählen Sie zunächst das gewünschte Tier aus, sodass dessen ID in lasttarget liegt. requiredSlots=2 – Beispieleinstellung, ersetzen Sie sie durch die tatsächlichen Kosten dieser Kreatur auf Ihrem Server. Wenn nicht genügend Platz vorhanden ist, wird das Ziel nicht festgelegt und die Fertigkeit nicht aufgerufen. Andernfalls wird die Warteschlange des Ziels VOR dem einzelnen Argument UseSkill(„Animal Taming“) vorbereitet. Das Starten eines Versuchs garantiert keinen Erfolg: Geschicklichkeit, Reichweite, Zähmbarkeit und Serverreaktion sind wichtig.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.PetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petsmax-3-wiederverwendungsprüfung-für-kreaturen-mit-unterschiedlichen-kosten--szenarioklasse"></a>
#### 3. Wiederverwendungsprüfung für Kreaturen mit unterschiedlichen Kosten – Szenarioklasse

**Parameter und Ablauf:**

- CanAddFollower ist ein vollständig deklarierter Benutzerhelfer, kein neuer UO-Befehl. Es gibt 1/true zurück, wenn ein ausreichendes Cache-Limit vorhanden ist, andernfalls 0/false. Der extraSlots-Parameter sind die Kosten der Kreatur, die HINZUGEFÜGT wird, nicht ihr type/ID. 2 – Beispiel; Die Funktion zähmt oder beschwört nicht. Die Prüfung sollte unmittelbar vor der Maßnahme wiederholt werden.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-petsmax-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-petsmax-uopetsmax--uopetsmax"></a>
#### `UO.PetsMax()` — `UO.PetsMax()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f40b6fb3331204e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](DE-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "petsmax": return new InjectionValue(bridge.FollowersMax);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-physicalresist"></a>

[Українська](UO-Commands-24#entry-api-uo-physicalresist) · [Русский](RU-UO-Commands-24#entry-api-uo-physicalresist) · [English](EN-UO-Commands-19#entry-api-uo-physicalresist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-physicalresist) · [Français](FR-UO-Commands-21#entry-api-uo-physicalresist) · [Italiano](IT-UO-Commands-20#entry-api-uo-physicalresist) · [Español](ES-UO-Commands-20#entry-api-uo-physicalresist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-physicalresist) · [日本語](JA-UO-Commands-22#entry-api-uo-physicalresist) · [한국어](KO-UO-Commands-21#entry-api-uo-physicalresist)

<a name="entry-api-uo-physicalresist-uophysicalresist"></a>
## UO.PhysicalResist

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-physicalresist-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PhysicalResist();
```

Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.

<a name="entry-api-uo-physicalresist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-physicalresist-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-physicalresist-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.PhysicalResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PhysicalResistance – Server-Rüstungs-/Statusfeld: Der klassische Server kann die Rüstungsbewertung übertragen, und Regeln mit Widerständen können physischen Widerstand übertragen. API konvertiert nicht von einem zum anderen und berechnet nicht den Prozentsatz der Schadensreduzierung. Armor und physische Aliase lesen dasselbe Feld.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-physicalresist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-physicalresist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PhysicalResist();
UO.Print("PhysicalResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-physicalresist-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.PhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-physicalresist-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PhysicalResist();
    await Delay(500);
    var after = UO.PhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-physicalresist-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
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

        var value = UO.PhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-physicalresist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-physicalresist-uophysicalresist--uophysicalresist"></a>
#### `UO.PhysicalResist()` — `UO.PhysicalResist()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [PhysicalResist]`](DE-Runtime-Helpers-9#helper-9e236093848d6ce5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](DE-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-picking"></a>

[Українська](UO-Commands-24#entry-api-uo-picking) · [Русский](RU-UO-Commands-24#entry-api-uo-picking) · [English](EN-UO-Commands-19#entry-api-uo-picking) · [Deutsch](DE-UO-Commands-20#entry-api-uo-picking) · [Français](FR-UO-Commands-21#entry-api-uo-picking) · [Italiano](IT-UO-Commands-20#entry-api-uo-picking) · [Español](ES-UO-Commands-20#entry-api-uo-picking) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-picking) · [日本語](JA-UO-Commands-22#entry-api-uo-picking) · [한국어](KO-UO-Commands-21#entry-api-uo-picking)

<a name="entry-api-uo-picking-uopicking"></a>
## UO.Picking

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-picking-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Picking();
```

Überprüft, ob der Cursor des Kunden mit einem abgeholten Artikel belegt ist.

<a name="entry-api-uo-picking-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-picking-rückgabewert"></a>
### Rückgabewert

int 1 - ItemHold.Enabled set; 0 – nicht installiert. Dies ist ein Client-Status, kein ID oder eine Serverzustellungsbestätigung. Ein mit der Maus oder einem anderen Skript aufgenommenes Objekt wird berücksichtigt.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-picking-verhalten"></a>
### Verhalten

- Beim Lesen wird kein Gegenstand hochgehoben oder fallen gelassen.
- Überprüfen Sie für Ihre eigene Übertragung auch das Ergebnis von Drag/DragItem; Der beschäftigte Cursor einer anderen Person bedeutet nicht, dass das gewünschte Element erfolgreich übernommen wurde.

<a name="entry-api-uo-picking-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-picking-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Picking();
UO.Print("Picking: " + Convert.ToString(result));
```

<a name="entry-api-uo-picking-1-status-anzeigen--direktes-skript"></a>
#### 1. Status anzeigen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- 1 oder 0 wird angezeigt.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

<a name="entry-api-uo-picking-2-besetzte-hände-vor-dem-greifen-prüfen--script-funktion"></a>
#### 2. Besetzte Hände vor dem Greifen prüfen – Script-Funktion

**Parameter und Ablauf:**

- Ein Drag-Argument bedeutet den gesamten Stapel und Timeout=0.
- Picking prüft den freigegebenen Cursor des Clients. Führen Sie nicht zwei unabhängige Migrationen gleichzeitig durch.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-picking-3-warten-auf-freien-cursor-mit-limit--skriptklasse"></a>
#### 3. Warten auf freien Cursor mit Limit – Skriptklasse

**Parameter und Ablauf:**

- Die Prüfung wird bis zu zwanzig Mal mit Pausen von 50 ms wiederholt.
- Der Befehl lässt den Cursor nicht los und bricht die Bewegung einer anderen Person nicht ab.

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-picking-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-picking-uopicking--uopicking"></a>
#### `UO.Picking()` — `UO.Picking()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Picking`](DE-Runtime-Helpers-7#helper-7252ce62bf60c66b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](DE-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-playwav"></a>

[Українська](UO-Commands-24#entry-api-uo-playwav) · [Русский](RU-UO-Commands-24#entry-api-uo-playwav) · [English](EN-UO-Commands-19#entry-api-uo-playwav) · [Deutsch](DE-UO-Commands-20#entry-api-uo-playwav) · [Français](FR-UO-Commands-21#entry-api-uo-playwav) · [Italiano](IT-UO-Commands-20#entry-api-uo-playwav) · [Español](ES-UO-Commands-20#entry-api-uo-playwav) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-playwav) · [日本語](JA-UO-Commands-22#entry-api-uo-playwav) · [한국어](KO-UO-Commands-21#entry-api-uo-playwav)

<a name="entry-api-uo-playwav-uoplaywav"></a>
## UO.PlayWav

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-playwav-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PlayWav(object? file);
```

Spielt eine lokale Audiodatei ab.

<a name="entry-api-uo-playwav-parameter"></a>
### Parameter

- `file` – Pfad zur Audiodatei. Der absolute Pfad bleibt erhalten, der relative Pfad wird aus CUOEnviroment.ExecutablePath aufgelöst. Die Erweiterung selbst wird nicht überprüft: Die Datei lautet SoundEffect.FromStream.

<a name="entry-api-uo-playwav-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – sound.Play() akzeptiert, 0 – keine Datei, Wiedergabe fehlgeschlagen oder Fehler abgefangen. Dies ist nicht das Ende der Wiedergabe.

<a name="entry-api-uo-playwav-verhalten"></a>
### Verhalten

- Bridge öffnet die Datei zum Lesen, dekodiert SoundEffect.FromStream, speichert empfangene Sounds in einer begrenzten _sounds-Liste und löscht/entsorgt alte, wenn das Limit erreicht ist.
- Wenn eine Datei/ein Fehler nicht existiert, wird eine Meldung angezeigt, das Ergebnis ist 0. Der Befehl wartet nicht auf das Ende des Tons und überträgt die Datei nicht auf den Server.

<a name="entry-api-uo-playwav-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-playwav-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PlayWav("alert.wav");
UO.Print("PlayWav: " + Convert.ToString(result));
```

<a name="entry-api-uo-playwav-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Spielt eine lokale Audiodatei ab.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

<a name="entry-api-uo-playwav-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge öffnet die Datei zum Lesen, dekodiert SoundEffect.FromStream, speichert empfangene Sounds in einer begrenzten _sounds-Liste und löscht/entsorgt alte, wenn das Limit erreicht ist.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

<a name="entry-api-uo-playwav-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Wenn eine Datei/ein Fehler nicht existiert, wird eine Meldung angezeigt, das Ergebnis ist 0. Der Befehl wartet nicht auf das Ende des Tons und überträgt die Datei nicht auf den Server.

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-playwav-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-playwav-uoplaywavfile--uoplaywavany"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(Any)`

**Parameter:** `file` (Any/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-8747d5e23e05a90a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](DE-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "playwav": return new InjectionValue(bridge.PlayWav(Text(0)));
```

<a name="entry-api-uo-playwav-uoplaywavfile--uoplaywavstring"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(String)`

**Parameter:** `file` (Any/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.PlayWav`](DE-Runtime-Helpers-0#helper-0c56c2e0e2c64b21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](DE-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(file)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file) => bridge.PlayWav(file);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-poison"></a>

[Українська](UO-Commands-24#entry-api-uo-poison) · [Русский](RU-UO-Commands-24#entry-api-uo-poison) · [English](EN-UO-Commands-19#entry-api-uo-poison) · [Deutsch](DE-UO-Commands-20#entry-api-uo-poison) · [Français](FR-UO-Commands-21#entry-api-uo-poison) · [Italiano](IT-UO-Commands-20#entry-api-uo-poison) · [Español](ES-UO-Commands-20#entry-api-uo-poison) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-poison) · [日本語](JA-UO-Commands-22#entry-api-uo-poison) · [한국어](KO-UO-Commands-21#entry-api-uo-poison)

<a name="entry-api-uo-poison-uopoison"></a>
## UO.Poison

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-poison-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Poison();
void UO.Poison(object? target);
```

Verwendet bei Bedarf die Fertigkeit „Vergiftung“ auf ein bestimmtes Ziel.

<a name="entry-api-uo-poison-parameter"></a>
### Parameter

- `target` – Optionaler serial/Ziel-Alias. Keine Argumente – nur UseSkill("Poisoning"). Mit Argument - UseSkillAtTarget("Vergiftung", Ziel).

<a name="entry-api-uo-poison-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-poison-verhalten"></a>
### Verhalten

- Der registrierte Legacy-Befehl ist kein Getter für Giftresistenz oder Giftstatus. Der Zweig beschwört die Fertigkeit und wirft sie ab 1/0.
- In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn die Fertigkeit nicht akzeptiert wird, wird das Ziel abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

<a name="entry-api-uo-poison-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-poison-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Poison");
UO.Poison();
```

<a name="entry-api-uo-poison-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Verwendet bei Bedarf die Fertigkeit „Vergiftung“ auf ein bestimmtes Ziel.

```csharp
UO.Poison();
```

<a name="entry-api-uo-poison-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Der registrierte Legacy-Befehl ist kein Getter für Giftresistenz oder Giftstatus. Der Zweig beschwört die Fertigkeit und wirft sie ab 1/0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-poison-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn die Fertigkeit nicht akzeptiert wird, wird das Ziel abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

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
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-poison-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-poison-uopoison--uopoison"></a>
#### `UO.Poison()` — `UO.Poison()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-F#helper-f777f9c0ed1a103c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](DE-Runtime-Helpers-4#helper-488264956963e523): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](DE-Runtime-Helpers-3#helper-3ebd18055033b48c): `UseSkill("Poisoning")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "poison":

                    if (arguments.Length > 0) UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0]);

                    else UseSkill("Poisoning");

                    break;
```

<a name="entry-api-uo-poison-uopoisontarget--uopoisonany"></a>
#### `UO.Poison(target)` — `UO.Poison(Any)`

**Parameter:** `target` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-F#helper-f777f9c0ed1a103c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](DE-Runtime-Helpers-4#helper-488264956963e523): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](DE-Runtime-Helpers-3#helper-3ebd18055033b48c): `UseSkill("Poisoning")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "poison":

                    if (arguments.Length > 0) UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0]);

                    else UseSkill("Poisoning");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-poisonresist"></a>

[Українська](UO-Commands-24#entry-api-uo-poisonresist) · [Русский](RU-UO-Commands-25#entry-api-uo-poisonresist) · [English](EN-UO-Commands-19#entry-api-uo-poisonresist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-poisonresist) · [Français](FR-UO-Commands-21#entry-api-uo-poisonresist) · [Italiano](IT-UO-Commands-20#entry-api-uo-poisonresist) · [Español](ES-UO-Commands-20#entry-api-uo-poisonresist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-poisonresist) · [日本語](JA-UO-Commands-22#entry-api-uo-poisonresist) · [한국어](KO-UO-Commands-21#entry-api-uo-poisonresist)

<a name="entry-api-uo-poisonresist-uopoisonresist"></a>
## UO.PoisonResist

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-poisonresist-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PoisonResist();
```

Liest das Widerstandsfeld des aktuellen Charakters: Gift.

<a name="entry-api-uo-poisonresist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-poisonresist-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-poisonresist-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.PoisonResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-poisonresist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-poisonresist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PoisonResist();
UO.Print("PoisonResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-poisonresist-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.PoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-poisonresist-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PoisonResist();
    await Delay(500);
    var after = UO.PoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-poisonresist-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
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

        var value = UO.PoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-poisonresist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-poisonresist-uopoisonresist--uopoisonresist"></a>
#### `UO.PoisonResist()` — `UO.PoisonResist()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a6a1e8c278b5c4b6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](DE-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "poisonresist": return new InjectionValue(bridge.PoisonResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-poisoned"></a>

[Українська](UO-Commands-24#entry-api-uo-poisoned) · [Русский](RU-UO-Commands-25#entry-api-uo-poisoned) · [English](EN-UO-Commands-19#entry-api-uo-poisoned) · [Deutsch](DE-UO-Commands-20#entry-api-uo-poisoned) · [Français](FR-UO-Commands-21#entry-api-uo-poisoned) · [Italiano](IT-UO-Commands-20#entry-api-uo-poisoned) · [Español](ES-UO-Commands-20#entry-api-uo-poisoned) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-poisoned) · [日本語](JA-UO-Commands-22#entry-api-uo-poisoned) · [한국어](KO-UO-Commands-21#entry-api-uo-poisoned)

<a name="entry-api-uo-poisoned-uopoisoned"></a>
## UO.Poisoned

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-poisoned-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Poisoned();
int UO.Poisoned(object? id);
```

Überprüft die Vergiftung des Charakters.

<a name="entry-api-uo-poisoned-parameter"></a>
### Parameter

- `id` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="entry-api-uo-poisoned-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsPoisoned, 0 hat keine Flagge oder mobile fehlt. Der Giftgrad und die verbleibende Zeit werden nicht zurückgegeben.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-poisoned-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Für Poisoned/Flying wird die Protokollversion berücksichtigt: bis 7.0.0.0 Bit 0x04 bedeutet Poison; beginnend mit 7.0.0.0 bedeutet es Flucht und das Gift wird separat gelagert. Der Flug wird nicht von Z aus berechnet.

<a name="entry-api-uo-poisoned-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-poisoned-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Poisoned();
UO.Print("Poisoned: " + Convert.ToString(result));
```

<a name="entry-api-uo-poisoned-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.Poisoned();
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

<a name="entry-api-uo-poisoned-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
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
    return UO.Poisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-poisoned-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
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
        var before = UO.Poisoned();
        await Delay(500);
        var after = UO.Poisoned();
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
<a name="entry-api-uo-poisoned-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-poisoned-uopoisoned--uopoisoned"></a>
#### `UO.Poisoned()` — `UO.Poisoned()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Poisoned`](DE-Runtime-Helpers-A#helper-aebaaef72362cdc2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](DE-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Poisoned() => bridge.Poisoned(bridge.Self);
```

<a name="entry-api-uo-poisoned-uopoisonedid--uopoisonedany"></a>
#### `UO.Poisoned(id)` — `UO.Poisoned(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Poisoned`](DE-Runtime-Helpers-0#helper-0feaad28418eed56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](DE-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Poisoned(InjectionValue id) => bridge.Poisoned(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-predicteddirection"></a>

<a name="entry-api-uo-predicteddirection-uopredicteddirection"></a>
## UO.PredictedDirection

[Українська](UO-Topic-movement-Part-2#uo-predicteddirection) · [Русский](RU-UO-Topic-movement-Part-2#uo-predicteddirection) · [English](EN-UO-Topic-movement-Part-2#uo-predicteddirection) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predicteddirection) · [Français](FR-UO-Topic-movement-Part-2#uo-predicteddirection) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predicteddirection) · [Español](ES-UO-Topic-movement-Part-2#uo-predicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predicteddirection) · [日本語](JA-UO-Topic-movement-Part-2#uo-predicteddirection) · [한국어](KO-UO-Topic-movement-Part-2#uo-predicteddirection)

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-c-signaturen"></a>
<a name="entry-api-uo-predicteddirection-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PredictedDirection();
```

Liest die vorhergesagte Richtungsseite nach den bereits in der Warteschlange befindlichen Schritten des Charakters.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-parameter"></a>
<a name="entry-api-uo-predicteddirection-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-rückgabewert"></a>
<a name="entry-api-uo-predicteddirection-rückgabewert"></a>
### Rückgabewert

int Richtung 0..7, ohne Laufbit. 0 – Norden oder Fehlen von Zeichen.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-verhalten"></a>
<a name="entry-api-uo-predicteddirection-verhalten"></a>
### Verhalten

- Nur die in der Syntax dargestellte Funktion ist UO ohne Argumente. Es gibt keine Ziel-, serial-, type-, Ziel-, Distanz- oder Timeout-Parameter. Die Zahl nicht bool, ID oder die Kachelnotation: 1 bedeutet nicht das Erreichen des Ziels.
- GetEndPosition liest die X/Y/Z/Richtung des letzten bereits hinzugefügten Mobile.Step. Wenn die Warteschlange leer ist, wird die aktuelle Position/Richtung des Charakters gelesen. Dies ist ein O(1)-Lesevorgang: Der Schritt wird nicht abgerufen, die Bewegung und das Paket werden nicht gesendet, die Route wird nicht berechnet, der Befehl wartet nicht auf einen Erfolg.
- Weltrichtungen: 0 Norden, 1 Nordosten, 2 Osten, 3 Südosten, 4 Süden, 5 Südwesten, 6 Westen, 7 Nordwesten. Der Bildschirm ist isometrisch. Direction.Mask entfernt die Laufflagge; Geschwindigkeit kehrt nicht zurück.
- Dies ist eine lokale Vorhersage, keine bestätigte Ankunft. Neue/abgeschlossene Schritte, Serverausfall, Löschen der Warteschlange oder Teleport können es ändern. Einzelne Komponentenaufrufe sind nicht atomar; Eine X-Übereinstimmung ist kein Beweis für eine Y/Z-Übereinstimmung oder Serverbestätigung.
- Invoke führt einen Lesevorgang im Spielthread durch; Der Arbeitsthread wartet darauf, dass der Manager die Anfrage verarbeitet. Durch Abbrechen des Skripts wird die Wartezeit unterbrochen. Pausen und zusätzliche Netzwerkanfragen werden nicht hinzugefügt.
- Externe Implementierungen von IApiBridge ohne IPredictedMovementBridge behalten einen Fallback-Wert der aktuellen Koordinaten/Richtung bei. Classic UO implementiert eine warteschlangenfähige Schnittstelle.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-eigenständige-c-skripte"></a>
<a name="entry-api-uo-predicteddirection-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-einfaches-beispiel"></a>
<a name="entry-api-uo-predicteddirection-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
<a name="entry-api-uo-predicteddirection-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
#### 1. Lesen Sie eine Komponente – das direkte Skript

**Parameter und Ablauf:**

- vorhergesagt speichert einen Aufruf ohne Argumente; Convert.ToString formatiert die Zahl für das Protokoll.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-2-prognoseänderung-beobachten--skriptfunktion"></a>
<a name="entry-api-uo-predicteddirection-2-prognoseänderung-beobachten--skriptfunktion"></a>
#### 2. Prognoseänderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(100) pausiert das Beispiel für 100 ms. Vorher und Nachher können sogar mit einer Zwischenbewegung zusammenfallen; Diese Lesungen lösen keine Bewegung aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-3-vollständige-vergleichsfunktion--skriptklasse"></a>
<a name="entry-api-uo-predicteddirection-3-vollständige-vergleichsfunktion--skriptklasse"></a>
#### 3. Vollständige Vergleichsfunktion – Skriptklasse

**Parameter und Ablauf:**

- erwartet – ein Beispiel für Koordinaten/Höhe/Richtung, kein Argument für den nativen Befehl. PredictionEquals prüft UO.Self(), liest den Wert einmal und gibt bei Gleichheit 1 (Bedingung erfüllt) zurück, andernfalls 0 (Bedingung nicht erfüllt). Der gesamte Funktionscode wird unter „Main“ angezeigt. Das Zusammentreffen einer Komponente bedeutet nicht das Eintreffen.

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
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predicteddirection-uo-predicteddirection-implementierung-des-befehls"></a>
<a name="entry-api-uo-predicteddirection-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
<a name="entry-api-uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
#### `UO.PredictedDirection()` — `UO.PredictedDirection()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-770d91d53b0686e0).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](DE-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(3)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predicteddirection-uo-predictedx"></a>


<a name="entry-api-uo-predictedx"></a>

<a name="entry-api-uo-predictedx-uopredictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement-Part-2#uo-predictedx) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedx) · [English](EN-UO-Topic-movement-Part-2#uo-predictedx) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedx) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedx) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedx) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedx) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedx) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedx) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedx)

<a name="entry-api-uo-predictedx-uo-predictedx-c-signaturen"></a>
<a name="entry-api-uo-predictedx-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PredictedX();
```

Liest die vorhergesagte X-Koordinate nach den bereits in der Warteschlange befindlichen Schritten des Charakters.

<a name="entry-api-uo-predictedx-uo-predictedx-parameter"></a>
<a name="entry-api-uo-predictedx-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-predictedx-uo-predictedx-rückgabewert"></a>
<a name="entry-api-uo-predictedx-rückgabewert"></a>
### Rückgabewert

int X in Kartenzellen. 0 – gültige Koordinate oder Fehlen eines Zeichens.

<a name="entry-api-uo-predictedx-uo-predictedx-verhalten"></a>
<a name="entry-api-uo-predictedx-verhalten"></a>
### Verhalten

- Nur die in der Syntax dargestellte Funktion ist UO ohne Argumente. Es gibt keine Ziel-, serial-, type-, Ziel-, Distanz- oder Timeout-Parameter. Die Zahl nicht bool, ID oder die Kachelnotation: 1 bedeutet nicht das Erreichen des Ziels.
- GetEndPosition liest die X/Y/Z/Richtung des letzten bereits hinzugefügten Mobile.Step. Wenn die Warteschlange leer ist, wird die aktuelle Position/Richtung des Charakters gelesen. Dies ist ein O(1)-Lesevorgang: Der Schritt wird nicht abgerufen, die Bewegung und das Paket werden nicht gesendet, die Route wird nicht berechnet, der Befehl wartet nicht auf einen Erfolg.
- X und Y sind Welt-/Kartenkoordinaten, keine Container-Gump-Pixel. Z ist die Höhe, nicht die Stockwerksnummer. Es wird eine einzelne Komponente zurückgegeben, kein Array oder das endgültige Ziel der gesamten Route.
- Dies ist eine lokale Vorhersage, keine bestätigte Ankunft. Neue/abgeschlossene Schritte, Serverausfall, Löschen der Warteschlange oder Teleport können es ändern. Einzelne Komponentenaufrufe sind nicht atomar; Eine X-Übereinstimmung ist kein Beweis für eine Y/Z-Übereinstimmung oder Serverbestätigung.
- Invoke führt einen Lesevorgang im Spielthread durch; Der Arbeitsthread wartet darauf, dass der Manager die Anfrage verarbeitet. Durch Abbrechen des Skripts wird die Wartezeit unterbrochen. Pausen und zusätzliche Netzwerkanfragen werden nicht hinzugefügt.
- Externe Implementierungen von IApiBridge ohne IPredictedMovementBridge behalten einen Fallback-Wert der aktuellen Koordinaten/Richtung bei. Classic UO implementiert eine warteschlangenfähige Schnittstelle.

<a name="entry-api-uo-predictedx-uo-predictedx-eigenständige-c-skripte"></a>
<a name="entry-api-uo-predictedx-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-predictedx-uo-predictedx-einfaches-beispiel"></a>
<a name="entry-api-uo-predictedx-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="entry-api-uo-predictedx-uo-predictedx-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
<a name="entry-api-uo-predictedx-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
#### 1. Lesen Sie eine Komponente – das direkte Skript

**Parameter und Ablauf:**

- vorhergesagt speichert einen Aufruf ohne Argumente; Convert.ToString formatiert die Zahl für das Protokoll.

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predictedx-uo-predictedx-2-prognoseänderung-beobachten--skriptfunktion"></a>
<a name="entry-api-uo-predictedx-2-prognoseänderung-beobachten--skriptfunktion"></a>
#### 2. Prognoseänderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(100) pausiert das Beispiel für 100 ms. Vorher und Nachher können sogar mit einer Zwischenbewegung zusammenfallen; Diese Lesungen lösen keine Bewegung aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedX();
    await Delay(100);
    var after = UO.PredictedX();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predictedx-uo-predictedx-3-vollständige-vergleichsfunktion--skriptklasse"></a>
<a name="entry-api-uo-predictedx-3-vollständige-vergleichsfunktion--skriptklasse"></a>
#### 3. Vollständige Vergleichsfunktion – Skriptklasse

**Parameter und Ablauf:**

- erwartet – ein Beispiel für Koordinaten/Höhe/Richtung, kein Argument für den nativen Befehl. PredictionEquals prüft UO.Self(), liest den Wert einmal und gibt bei Gleichheit 1 (Bedingung erfüllt) zurück, andernfalls 0 (Bedingung nicht erfüllt). Der gesamte Funktionscode wird unter „Main“ angezeigt. Das Zusammentreffen einer Komponente bedeutet nicht das Eintreffen.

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
        if (Truth(Truth(PredictionEquals(1445)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedX();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predictedx-uo-predictedx-implementierung-des-befehls"></a>
<a name="entry-api-uo-predictedx-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-predictedx-uo-predictedx-uopredictedx--uopredictedx"></a>
<a name="entry-api-uo-predictedx-uopredictedx--uopredictedx"></a>
#### `UO.PredictedX()` — `UO.PredictedX()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-cdc90c06e994f906).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](DE-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "predictedx": return new InjectionValue(ReadPredictedCoordinate(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predictedx-uo-predictedy"></a>


<a name="entry-api-uo-predictedy"></a>

<a name="entry-api-uo-predictedy-uopredictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement-Part-2#uo-predictedy) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedy) · [English](EN-UO-Topic-movement-Part-2#uo-predictedy) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedy) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedy) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedy) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedy) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedy) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedy)

<a name="entry-api-uo-predictedy-uo-predictedy-c-signaturen"></a>
<a name="entry-api-uo-predictedy-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PredictedY();
```

Liest die vorhergesagte Y-Koordinate nach den bereits in der Warteschlange befindlichen Schritten des Charakters.

<a name="entry-api-uo-predictedy-uo-predictedy-parameter"></a>
<a name="entry-api-uo-predictedy-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-predictedy-uo-predictedy-rückgabewert"></a>
<a name="entry-api-uo-predictedy-rückgabewert"></a>
### Rückgabewert

int Y in Kartenzellen. 0 – gültige Koordinate oder Fehlen eines Zeichens.

<a name="entry-api-uo-predictedy-uo-predictedy-verhalten"></a>
<a name="entry-api-uo-predictedy-verhalten"></a>
### Verhalten

- Nur die in der Syntax dargestellte Funktion ist UO ohne Argumente. Es gibt keine Ziel-, serial-, type-, Ziel-, Distanz- oder Timeout-Parameter. Die Zahl nicht bool, ID oder die Kachelnotation: 1 bedeutet nicht das Erreichen des Ziels.
- GetEndPosition liest die X/Y/Z/Richtung des letzten bereits hinzugefügten Mobile.Step. Wenn die Warteschlange leer ist, wird die aktuelle Position/Richtung des Charakters gelesen. Dies ist ein O(1)-Lesevorgang: Der Schritt wird nicht abgerufen, die Bewegung und das Paket werden nicht gesendet, die Route wird nicht berechnet, der Befehl wartet nicht auf einen Erfolg.
- X und Y sind Welt-/Kartenkoordinaten, keine Container-Gump-Pixel. Z ist die Höhe, nicht die Stockwerksnummer. Es wird eine einzelne Komponente zurückgegeben, kein Array oder das endgültige Ziel der gesamten Route.
- Dies ist eine lokale Vorhersage, keine bestätigte Ankunft. Neue/abgeschlossene Schritte, Serverausfall, Löschen der Warteschlange oder Teleport können es ändern. Einzelne Komponentenaufrufe sind nicht atomar; Eine X-Übereinstimmung ist kein Beweis für eine Y/Z-Übereinstimmung oder Serverbestätigung.
- Invoke führt einen Lesevorgang im Spielthread durch; Der Arbeitsthread wartet darauf, dass der Manager die Anfrage verarbeitet. Durch Abbrechen des Skripts wird die Wartezeit unterbrochen. Pausen und zusätzliche Netzwerkanfragen werden nicht hinzugefügt.
- Externe Implementierungen von IApiBridge ohne IPredictedMovementBridge behalten einen Fallback-Wert der aktuellen Koordinaten/Richtung bei. Classic UO implementiert eine warteschlangenfähige Schnittstelle.

<a name="entry-api-uo-predictedy-uo-predictedy-eigenständige-c-skripte"></a>
<a name="entry-api-uo-predictedy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-predictedy-uo-predictedy-einfaches-beispiel"></a>
<a name="entry-api-uo-predictedy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="entry-api-uo-predictedy-uo-predictedy-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
<a name="entry-api-uo-predictedy-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
#### 1. Lesen Sie eine Komponente – das direkte Skript

**Parameter und Ablauf:**

- vorhergesagt speichert einen Aufruf ohne Argumente; Convert.ToString formatiert die Zahl für das Protokoll.

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predictedy-uo-predictedy-2-prognoseänderung-beobachten--skriptfunktion"></a>
<a name="entry-api-uo-predictedy-2-prognoseänderung-beobachten--skriptfunktion"></a>
#### 2. Prognoseänderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(100) pausiert das Beispiel für 100 ms. Vorher und Nachher können sogar mit einer Zwischenbewegung zusammenfallen; Diese Lesungen lösen keine Bewegung aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedY();
    await Delay(100);
    var after = UO.PredictedY();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predictedy-uo-predictedy-3-vollständige-vergleichsfunktion--skriptklasse"></a>
<a name="entry-api-uo-predictedy-3-vollständige-vergleichsfunktion--skriptklasse"></a>
#### 3. Vollständige Vergleichsfunktion – Skriptklasse

**Parameter und Ablauf:**

- erwartet – ein Beispiel für Koordinaten/Höhe/Richtung, kein Argument für den nativen Befehl. PredictionEquals prüft UO.Self(), liest den Wert einmal und gibt bei Gleichheit 1 (Bedingung erfüllt) zurück, andernfalls 0 (Bedingung nicht erfüllt). Der gesamte Funktionscode wird unter „Main“ angezeigt. Das Zusammentreffen einer Komponente bedeutet nicht das Eintreffen.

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
        if (Truth(Truth(PredictionEquals(1690)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedY();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predictedy-uo-predictedy-implementierung-des-befehls"></a>
<a name="entry-api-uo-predictedy-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-predictedy-uo-predictedy-uopredictedy--uopredictedy"></a>
<a name="entry-api-uo-predictedy-uopredictedy--uopredictedy"></a>
#### `UO.PredictedY()` — `UO.PredictedY()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-66a58ac13d344457).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](DE-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "predictedy": return new InjectionValue(ReadPredictedCoordinate(1));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predictedy-uo-predictedz"></a>


<a name="entry-api-uo-predictedz"></a>

<a name="entry-api-uo-predictedz-uopredictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement-Part-2#uo-predictedz) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedz) · [English](EN-UO-Topic-movement-Part-2#uo-predictedz) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedz) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedz) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedz) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedz) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedz) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedz) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedz)

<a name="entry-api-uo-predictedz-uo-predictedz-c-signaturen"></a>
<a name="entry-api-uo-predictedz-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PredictedZ();
```

Liest die vorhergesagte Z-Höhe nach den bereits in der Warteschlange befindlichen Schritten des Charakters.

<a name="entry-api-uo-predictedz-uo-predictedz-parameter"></a>
<a name="entry-api-uo-predictedz-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-predictedz-uo-predictedz-rückgabewert"></a>
<a name="entry-api-uo-predictedz-rückgabewert"></a>
### Rückgabewert

int Z, vorzeichenbehaftete Höhe -128..127; ein negativer Wert bleibt erhalten. 0 – akzeptable Größe oder Fehlen des Zeichens.

<a name="entry-api-uo-predictedz-uo-predictedz-verhalten"></a>
<a name="entry-api-uo-predictedz-verhalten"></a>
### Verhalten

- Nur die in der Syntax dargestellte Funktion ist UO ohne Argumente. Es gibt keine Ziel-, serial-, type-, Ziel-, Distanz- oder Timeout-Parameter. Die Zahl nicht bool, ID oder die Kachelnotation: 1 bedeutet nicht das Erreichen des Ziels.
- GetEndPosition liest die X/Y/Z/Richtung des letzten bereits hinzugefügten Mobile.Step. Wenn die Warteschlange leer ist, wird die aktuelle Position/Richtung des Charakters gelesen. Dies ist ein O(1)-Lesevorgang: Der Schritt wird nicht abgerufen, die Bewegung und das Paket werden nicht gesendet, die Route wird nicht berechnet, der Befehl wartet nicht auf einen Erfolg.
- X und Y sind Welt-/Kartenkoordinaten, keine Container-Gump-Pixel. Z ist die Höhe, nicht die Stockwerksnummer. Es wird eine einzelne Komponente zurückgegeben, kein Array oder das endgültige Ziel der gesamten Route.
- Dies ist eine lokale Vorhersage, keine bestätigte Ankunft. Neue/abgeschlossene Schritte, Serverausfall, Löschen der Warteschlange oder Teleport können es ändern. Einzelne Komponentenaufrufe sind nicht atomar; Eine X-Übereinstimmung ist kein Beweis für eine Y/Z-Übereinstimmung oder Serverbestätigung.
- Invoke führt einen Lesevorgang im Spielthread durch; Der Arbeitsthread wartet darauf, dass der Manager die Anfrage verarbeitet. Durch Abbrechen des Skripts wird die Wartezeit unterbrochen. Pausen und zusätzliche Netzwerkanfragen werden nicht hinzugefügt.
- Externe Implementierungen von IApiBridge ohne IPredictedMovementBridge behalten einen Fallback-Wert der aktuellen Koordinaten/Richtung bei. Classic UO implementiert eine warteschlangenfähige Schnittstelle.

<a name="entry-api-uo-predictedz-uo-predictedz-eigenständige-c-skripte"></a>
<a name="entry-api-uo-predictedz-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-predictedz-uo-predictedz-einfaches-beispiel"></a>
<a name="entry-api-uo-predictedz-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="entry-api-uo-predictedz-uo-predictedz-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
<a name="entry-api-uo-predictedz-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
#### 1. Lesen Sie eine Komponente – das direkte Skript

**Parameter und Ablauf:**

- vorhergesagt speichert einen Aufruf ohne Argumente; Convert.ToString formatiert die Zahl für das Protokoll.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predictedz-uo-predictedz-2-prognoseänderung-beobachten--skriptfunktion"></a>
<a name="entry-api-uo-predictedz-2-prognoseänderung-beobachten--skriptfunktion"></a>
#### 2. Prognoseänderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(100) pausiert das Beispiel für 100 ms. Vorher und Nachher können sogar mit einer Zwischenbewegung zusammenfallen; Diese Lesungen lösen keine Bewegung aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predictedz-uo-predictedz-3-vollständige-vergleichsfunktion--skriptklasse"></a>
<a name="entry-api-uo-predictedz-3-vollständige-vergleichsfunktion--skriptklasse"></a>
#### 3. Vollständige Vergleichsfunktion – Skriptklasse

**Parameter und Ablauf:**

- erwartet – ein Beispiel für Koordinaten/Höhe/Richtung, kein Argument für den nativen Befehl. PredictionEquals prüft UO.Self(), liest den Wert einmal und gibt bei Gleichheit 1 (Bedingung erfüllt) zurück, andernfalls 0 (Bedingung nicht erfüllt). Der gesamte Funktionscode wird unter „Main“ angezeigt. Das Zusammentreffen einer Komponente bedeutet nicht das Eintreffen.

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
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predictedz-uo-predictedz-implementierung-des-befehls"></a>
<a name="entry-api-uo-predictedz-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-predictedz-uo-predictedz-uopredictedz--uopredictedz"></a>
<a name="entry-api-uo-predictedz-uopredictedz--uopredictedz"></a>
#### `UO.PredictedZ()` — `UO.PredictedZ()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-02edaf3c1614fe51).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](DE-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predictedz-uo-setrunmounttimer"></a>


<a name="entry-api-uo-press"></a>

[Українська](UO-Commands-25#entry-api-uo-press) · [Русский](RU-UO-Commands-25#entry-api-uo-press) · [English](EN-UO-Commands-19#entry-api-uo-press) · [Deutsch](DE-UO-Commands-20#entry-api-uo-press) · [Français](FR-UO-Commands-21#entry-api-uo-press) · [Italiano](IT-UO-Commands-20#entry-api-uo-press) · [Español](ES-UO-Commands-20#entry-api-uo-press) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-press) · [日本語](JA-UO-Commands-22#entry-api-uo-press) · [한국어](KO-UO-Commands-21#entry-api-uo-press)

<a name="entry-api-uo-press-uopress"></a>
## UO.Press

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-press-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Press(object? key);
void UO.Press(object? key, object? count);
void UO.Press(object? key, object? count, object? delay);
```

Synthetisiert einen oder mehrere virtuelle Tastendrücke.

<a name="entry-api-uo-press-parameter"></a>
### Parameter

- `key` – int virtuelle Windows-Taste, reduziert auf byte. Es handelt sich weder um eine Zeichenfolge noch um ein ID-Ziel.
- `count` – Optionale Anzahl von Wiederholungen, Standard 1. 0/negativ – kein Drücken oder Warten.
- `delay` – Optionale Pause von Millisekunden nach jedem Drücken, einschließlich des letzten; Der Standardwert ist 105. Übertragen durch Bridge.Wait ohne weitere Einschränkung durch diese Funktion.

<a name="entry-api-uo-press-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-press-verhalten"></a>
### Verhalten

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt eine Schleife aus count>0: Brücke.KeyPress(Taste), Brücke.Wait(Verzögerung), Anzahl--. Bridge sendet user32 keybd_event nach unten/oben.
- Erfordert offenes Graphics ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

<a name="entry-api-uo-press-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-press-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Press");
UO.Press(0x70);
```

<a name="entry-api-uo-press-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen oder mehrere virtuelle Tastendrücke.

```csharp
UO.Press(0x70);
```

<a name="entry-api-uo-press-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt eine Schleife aus count>0: Brücke.KeyPress(Taste), Brücke.Wait(Verzögerung), Anzahl--. Bridge sendet user32 keybd_event nach unten/oben.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Press(0x70, 2, 250);
    return null;
}
```

<a name="entry-api-uo-press-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Erfordert offenes Graphics ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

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
        UO.Press(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-press-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-press-uopresskey--uopressinteger"></a>
#### `UO.Press(key)` — `UO.Press(Integer)`

**Parameter:** `key` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](DE-Runtime-Helpers-8#helper-86c1ba7c248bd5b3).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-B#helper-bf13ca12b8aed727): `KeyPress(key)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Press(int key) => KeyPress(key);
```

<a name="entry-api-uo-press-uopresskey-count--uopressintegerinteger"></a>
#### `UO.Press(key, count)` — `UO.Press(Integer,Integer)`

**Parameter:** `key` (Integer), `count` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](DE-Runtime-Helpers-4#helper-49017d38d65f4f75).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, count)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```

<a name="entry-api-uo-press-uopresskey-count-delay--uopressintegerintegerinteger"></a>
#### `UO.Press(key, count, delay)` — `UO.Press(Integer,Integer,Integer)`

**Parameter:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](DE-Runtime-Helpers-A#helper-a21a08da92d099ca).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, delay)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count, int delay) => KeyPress(key, count, delay);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


