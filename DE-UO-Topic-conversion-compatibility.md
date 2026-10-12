[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Konvertierung und Kompatibilität

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Konvertiert Zahlen, serial und ältere Skriptformate. Ein kompatibler Name kann Einschränkungen oder einen ausdrücklich verbotenen Vorgang aufweisen – dies ist auf der Karte angegeben.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Hex / int | [UO.Hex2Int](DE-UO-Topic-conversion-compatibility#uo-hex2int) · [UO.Int2Hex](DE-UO-Topic-conversion-compatibility#uo-int2hex) |
| EUO ↔ Injection | [UO.EUO2ID](DE-UO-Topic-conversion-compatibility#uo-euo2id) · [UO.EUO2Type](DE-UO-Topic-conversion-compatibility#uo-euo2type) · [UO.EUO2Inj](DE-UO-Topic-conversion-compatibility#uo-euo2inj) · [UO.Inj2EUO](DE-UO-Topic-conversion-compatibility#uo-inj2euo) |
| EasyUO | [UO.GetEasyUO](DE-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](DE-UO-Topic-profiles-configuration#uo-seteasyuo) |
| Typkonvertierung | [C# und Standardbibliothek](DE-CSharp-Language-Manual) [C# und Standardbibliothek](DE-CSharp-Language-Manual) [C# und Standardbibliothek](DE-CSharp-Language-Manual) [C# und Standardbibliothek](DE-CSharp-Language-Manual) [C# und Standardbibliothek](DE-CSharp-Language-Manual) · [C# und Standardbibliothek](DE-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Konvertierung

[UO.Hex2Int](DE-UO-Topic-conversion-compatibility#uo-hex2int) · [UO.Int2Hex](DE-UO-Topic-conversion-compatibility#uo-int2hex) · [UO.ScanInt](DE-UO-Topic-conversion-compatibility#uo-scanint) · [UO.EUO2ID](DE-UO-Topic-conversion-compatibility#uo-euo2id) · [UO.EUO2Inj](DE-UO-Topic-conversion-compatibility#uo-euo2inj) · [UO.EUO2Type](DE-UO-Topic-conversion-compatibility#uo-euo2type) · [UO.Inj2EUO](DE-UO-Topic-conversion-compatibility#uo-inj2euo)

### Kompatibilitätsgrenzen

[UO.BoxHack](DE-UO-Topic-conversion-compatibility#uo-boxhack) · [UO.ShutdownWindows](DE-UO-Topic-conversion-compatibility#uo-shutdownwindows)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Int2Hex

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-conversion-compatibility#uo-int2hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-conversion-compatibility#uo-euo2id)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

## Vollständige Befehlsreferenz

---

<a name="uo-boxhack"></a>
## UO.BoxHack

[Українська](UO-Topic-conversion-compatibility#uo-boxhack) · [Русский](RU-UO-Topic-conversion-compatibility#uo-boxhack) · [English](EN-UO-Topic-conversion-compatibility#uo-boxhack) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-boxhack) · [Français](FR-UO-Topic-conversion-compatibility#uo-boxhack) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-boxhack) · [Español](ES-UO-Topic-conversion-compatibility#uo-boxhack) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-boxhack) · [日本語](JA-UO-Topic-conversion-compatibility#uo-boxhack) · [한국어](KO-UO-Topic-conversion-compatibility#uo-boxhack)

<a name="uo-boxhack-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.BoxHack();
```

Gibt einen Hinweis aus, dass der ältere native Client-Patch BoxHack von ClassicUO nicht benötigt wird.

<a name="uo-boxhack-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-boxhack-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-boxhack-verhalten"></a>
### Verhalten

- Der Zweig ExecuteLegacyManualAlias ruft nur SystemMessage auf. Bewegung, Sprache, Container oder Netzwerkprotokoll werden nicht korrigiert.

<a name="uo-boxhack-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-boxhack-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.BoxHack");
UO.BoxHack();
```

<a name="uo-boxhack-1-kompatibilitätshinweis--direct-script"></a>
#### 1. Kompatibilitätshinweis – Direct Script

**Parameter und Ablauf:**

- Die Meldung beschreibt, dass der alte Patch nicht benötigt wird.

```csharp
UO.BoxHack();
```

<a name="uo-boxhack-2-prozedur-aufrufen--skriptfunktion"></a>
#### 2. Prozedur aufrufen – Skriptfunktion

**Parameter und Ablauf:**

- Das Kompatibilitätsverfahren verändert die Spielwelt nicht.

```csharp
return  RunScenario();
 object? RunScenario()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.BoxHack();
}
```

<a name="uo-boxhack-3-skriptfortsetzung--skriptklasse"></a>
#### 3. Skriptfortsetzung – Skriptklasse

**Parameter und Ablauf:**

- Nach der Diagnosemeldung wird die Ausführung fortgesetzt.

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
        UO.BoxHack();
        UO.Print("continued");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-boxhack-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-boxhack-uoboxhack--uoboxhack"></a>
#### `UO.BoxHack()` — `UO.BoxHack()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-4#helper-42d052e9ec1072e3).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2id"></a>
## UO.EUO2ID

[Українська](UO-Topic-conversion-compatibility#uo-euo2id) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2id) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2id) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2id) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2id) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2id) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2id) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2id) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2id) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2id)

<a name="uo-euo2id-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.EUO2ID(object? euo);
```

Dekodiert die EasyUO-Literalnotation in Basis 26 mit A=0.

<a name="uo-euo2id-parameter"></a>
### Parameter

- `euo` – EasyUO-Zeichenfolge/Wert. Buchstaben werden in Großbuchstaben umgewandelt; Nicht-Buchstabenzeichen werden übersprungen.

<a name="uo-euo2id-rückgabewert"></a>
### Rückgabewert

int – der resultierende numerische 32-Bit-Wert; Dies ist keine Hex-Zeichenfolge.

<a name="uo-euo2id-verhalten"></a>
### Verhalten

- Berechnet nacheinander Wert=Wert*26+(Buchstabe-A). Der uint-Akkumulator läuft ungeprüft, sodass der Überlauf die 32-Bits umschließt. Der leere String und der String ohne Buchstaben ergeben 0. Sucht nicht nach irgendwelchen Objekten auf der Welt.

<a name="uo-euo2id-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-euo2id-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.EUO2ID("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-euo2id-1-einzelbuchstabenwert--direktes-skript"></a>
#### 1. Einzelbuchstabenwert – direktes Skript

**Parameter und Ablauf:**

- B kodiert die Zahl 1.

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2id-2-nicht-buchstabenzeichen--skriptfunktion"></a>
#### 2. Nicht-Buchstabenzeichen – Skriptfunktion

**Parameter und Ablauf:**

- Der Fall ist nicht wichtig; Der Bindestrich und das Ausrufezeichen werden übersprungen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2ID("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2id-3-nulleintrag--skriptklasse"></a>
#### 3. Nulleintrag – Skriptklasse

**Parameter und Ablauf:**

- A kodiert Null; Das Ergebnis gibt keinen Hinweis auf das gefundene Objekt.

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
        var value = UO.EUO2ID("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2id-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-euo2id-uoeuo2ideuo--uoeuo2idany"></a>
#### `UO.EUO2ID(euo)` — `UO.EUO2ID(Any)`

**Parameter:** `euo` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#helper-b32bf6513d81c2d9).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](DE-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2inj"></a>
## UO.EUO2Inj

[Українська](UO-Topic-conversion-compatibility#uo-euo2inj) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2inj) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2inj) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2inj) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2inj) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2inj) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2inj) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2inj) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2inj) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2inj)

<a name="uo-euo2inj-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.EUO2Inj(object? easyValue);
```

Dekodiert die EasyUO-Literalnotation in Basis 26 mit A=0.

<a name="uo-euo2inj-parameter"></a>
### Parameter

- `easyValue` – EasyUO-Zeichenfolge/Wert. Buchstaben werden in Großbuchstaben umgewandelt; Nicht-Buchstabenzeichen werden übersprungen.

<a name="uo-euo2inj-rückgabewert"></a>
### Rückgabewert

string ist die Hex-Zeichenfolge der Injektion des resultierenden serial.

<a name="uo-euo2inj-verhalten"></a>
### Verhalten

- Berechnet nacheinander Wert=Wert*26+(Buchstabe-A). Der uint-Akkumulator läuft ungeprüft, sodass der Überlauf die 32-Bits umschließt. Der leere String und der String ohne Buchstaben ergeben 0. Sucht nicht nach irgendwelchen Objekten auf der Welt.

<a name="uo-euo2inj-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-euo2inj-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.EUO2Inj("B");
UO.Print("EUO2Inj: " + Convert.ToString(result));
```

<a name="uo-euo2inj-1-einzelbuchstabenwert--direktes-skript"></a>
#### 1. Einzelbuchstabenwert – direktes Skript

**Parameter und Ablauf:**

- B kodiert die Zahl 1.

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2inj-2-nicht-buchstabenzeichen--skriptfunktion"></a>
#### 2. Nicht-Buchstabenzeichen – Skriptfunktion

**Parameter und Ablauf:**

- Der Fall ist nicht wichtig; Der Bindestrich und das Ausrufezeichen werden übersprungen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2inj-3-nulleintrag--skriptklasse"></a>
#### 3. Nulleintrag – Skriptklasse

**Parameter und Ablauf:**

- A kodiert Null; Das Ergebnis gibt keinen Hinweis auf das gefundene Objekt.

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2inj-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-euo2inj-uoeuo2injeasyvalue--uoeuo2injany"></a>
#### `UO.EUO2Inj(easyValue)` — `UO.EUO2Inj(Any)`

**Parameter:** `easyValue` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.EUO2Inj`](DE-Runtime-Helpers-7#helper-799f5b754d15a611).
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](DE-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string EUO2Inj(InjectionValue easyValue)

        {

            uint value = 0;

            foreach (char c in easyValue.ToString().ToUpperInvariant())

            {

                if (c < 'A' || c > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(c - 'A'));

            }

            return NumberConversions.ToHex(unchecked((int)value));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2type"></a>
## UO.EUO2Type

[Українська](UO-Topic-conversion-compatibility#uo-euo2type) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2type) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2type) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2type) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2type) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2type) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2type) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2type) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2type) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2type)

<a name="uo-euo2type-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.EUO2Type(object? euo);
```

Dekodiert die EasyUO-Literalnotation in Basis 26 mit A=0.

<a name="uo-euo2type-parameter"></a>
### Parameter

- `euo` – EasyUO-Zeichenfolge/Wert. Buchstaben werden in Großbuchstaben umgewandelt; Nicht-Buchstabenzeichen werden übersprungen.

<a name="uo-euo2type-rückgabewert"></a>
### Rückgabewert

int – der resultierende numerische 32-Bit-Wert; Dies ist keine Hex-Zeichenfolge.

<a name="uo-euo2type-verhalten"></a>
### Verhalten

- Berechnet nacheinander Wert=Wert*26+(Buchstabe-A). Der uint-Akkumulator läuft ungeprüft, sodass der Überlauf die 32-Bits umschließt. Der leere String und der String ohne Buchstaben ergeben 0. Sucht nicht nach irgendwelchen Objekten auf der Welt.

<a name="uo-euo2type-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-euo2type-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-euo2type-1-einzelbuchstabenwert--direktes-skript"></a>
#### 1. Einzelbuchstabenwert – direktes Skript

**Parameter und Ablauf:**

- B kodiert die Zahl 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2type-2-nicht-buchstabenzeichen--skriptfunktion"></a>
#### 2. Nicht-Buchstabenzeichen – Skriptfunktion

**Parameter und Ablauf:**

- Der Fall ist nicht wichtig; Der Bindestrich und das Ausrufezeichen werden übersprungen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2type-3-nulleintrag--skriptklasse"></a>
#### 3. Nulleintrag – Skriptklasse

**Parameter und Ablauf:**

- A kodiert Null; Das Ergebnis gibt keinen Hinweis auf das gefundene Objekt.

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2type-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-euo2type-uoeuo2typeeuo--uoeuo2typeany"></a>
#### `UO.EUO2Type(euo)` — `UO.EUO2Type(Any)`

**Parameter:** `euo` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-ce33b78a55472106).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](DE-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hex2int"></a>
## UO.Hex2Int

[Українська](UO-Topic-conversion-compatibility#uo-hex2int) · [Русский](RU-UO-Topic-conversion-compatibility#uo-hex2int) · [English](EN-UO-Topic-conversion-compatibility#uo-hex2int) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-hex2int) · [Français](FR-UO-Topic-conversion-compatibility#uo-hex2int) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-hex2int) · [Español](ES-UO-Topic-conversion-compatibility#uo-hex2int) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-hex2int) · [日本語](JA-UO-Topic-conversion-compatibility#uo-hex2int) · [한국어](KO-UO-Topic-conversion-compatibility#uo-hex2int)

<a name="uo-hex2int-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Hex2Int(object? value);
```

Konvertiert einen numerischen Wert oder numerischen Text in int.

<a name="uo-hex2int-parameter"></a>
### Parameter

- `value` — int, double, double-Text oder Hex-Text mit 0x. Leerzeichen an den Rändern und am Schild sind erlaubt. Alias-Strings „self“/“lasttarget“ sind hier nicht erlaubt.

<a name="uo-hex2int-rückgabewert"></a>
### Rückgabewert

int mit 32 Bits; hex 0xFFFFFFFF ergibt -1. double wird mit einer Bereichsprüfung auf Null gekürzt. Array und null in NumberConversions.ToInt ergibt 0.

<a name="uo-hex2int-verhalten"></a>
### Verhalten

- Trotz des Namens wird Dezimaltext akzeptiert. Ungültiger Text ergibt FormatException, nicht unterstützter Typ ergibt InvalidCastException; Überlauf double – Konvertierungsfehler.
- Die umgekehrte Formatierung ist UO.Int2Hex. Eine Transformation beweist nicht die Existenz eines Objekts.

<a name="uo-hex2int-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-hex2int-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Hex2Int("0x40001234");
UO.Print("Hex2Int: " + Convert.ToString(result));
```

<a name="uo-hex2int-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Konvertiert einen numerischen Wert oder numerischen Text in int.

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

<a name="uo-hex2int-2-explizite-option--skriptfunktion"></a>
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

<a name="uo-hex2int-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="uo-hex2int-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-hex2int-uohex2intvalue--uohex2intany"></a>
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

---

<a name="uo-inj2euo"></a>
## UO.Inj2EUO

[Українська](UO-Topic-conversion-compatibility#uo-inj2euo) · [Русский](RU-UO-Topic-conversion-compatibility#uo-inj2euo) · [English](EN-UO-Topic-conversion-compatibility#uo-inj2euo) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-inj2euo) · [Français](FR-UO-Topic-conversion-compatibility#uo-inj2euo) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-inj2euo) · [Español](ES-UO-Topic-conversion-compatibility#uo-inj2euo) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-inj2euo) · [日本語](JA-UO-Topic-conversion-compatibility#uo-inj2euo) · [한국어](KO-UO-Topic-conversion-compatibility#uo-inj2euo)

<a name="uo-inj2euo-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.Inj2EUO(object? serialValue);
```

Kodiert die 32-Bit-Zahl serial mit den Buchstaben A..Z für EasyUO.

<a name="uo-inj2euo-parameter"></a>
### Parameter

- `serialValue` – Zahl bis NumberConversions.ToInt, dann unsigned uint mit erhaltenen Bits. Für einen Alias ​​besorgen Sie sich zunächst GetSerial/Hex2Int.

<a name="uo-inj2euo-rückgabewert"></a>
### Rückgabewert

string sind die üblichen Basisziffern 26 mit A=0..Z=25. Null ergibt „A“. Dies ist kein Hexadezimal- oder Objektname.

<a name="uo-inj2euo-verhalten"></a>
### Verhalten

- Der Algorithmus fügt links den Buchstaben A + Wert % 26 ein und dividiert uint durch 26 zu Null. Dies ist die eigene Konvertierung des Projekts, nicht die Spaltennummer von Excel A1.
- EUO2Inj führt die umgekehrte Konvertierung in einen Hex-String durch. Durch die Codierung wird kein Objekt erstellt und nicht vom Client angefordert.

<a name="uo-inj2euo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-inj2euo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Inj2EUO(0);
UO.Print("Inj2EUO: " + Convert.ToString(result));
```

<a name="uo-inj2euo-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Kodiert die 32-Bit-Zahl serial mit den Buchstaben A..Z für EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

<a name="uo-inj2euo-2-explizite-option--skriptfunktion"></a>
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

<a name="uo-inj2euo-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="uo-inj2euo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-inj2euo-uoinj2euoserialvalue--uoinj2euoany"></a>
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

---

<a name="uo-int2hex"></a>
## UO.Int2Hex

[Українська](UO-Topic-conversion-compatibility#uo-int2hex) · [Русский](RU-UO-Topic-conversion-compatibility#uo-int2hex) · [English](EN-UO-Topic-conversion-compatibility#uo-int2hex) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-int2hex) · [Français](FR-UO-Topic-conversion-compatibility#uo-int2hex) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-int2hex) · [Español](ES-UO-Topic-conversion-compatibility#uo-int2hex) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-int2hex) · [日本語](JA-UO-Topic-conversion-compatibility#uo-int2hex) · [한국어](KO-UO-Topic-conversion-compatibility#uo-int2hex)

<a name="uo-int2hex-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.Int2Hex(object? value);
```

Formatiert int als hexadezimale serial-Zeichenfolge.

<a name="uo-int2hex-parameter"></a>
### Parameter

- `value` - int oder numerischer/hexer Text; double wird mit einer Überlaufprüfung auf Null gekürzt. Der Objektalias kann nicht gefunden werden.

<a name="uo-int2hex-rückgabewert"></a>
### Rückgabewert

string „0xXXXXXXXX“: acht Hexadezimalstellen, alle 32 Bits int. Ein negativer Wert wird im Zweierkomplement dargestellt.

<a name="uo-int2hex-verhalten"></a>
### Verhalten

- NumberConversions.ToInt führt die Konvertierung durch, dann verwendet ToHex das X8-Format. Beispielsweise ergibt -1 „0xFFFFFFFF“. Ungültiger numerischer Text verursacht einen Fehler; Dies ist kein Test für die Existenz von serial.
- Um eine Zahl darzustellen, reicht die Umrechnung aus; Die Anwesenheit des Objekts wird von UO.Exists separat überprüft.

<a name="uo-int2hex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-int2hex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Int2Hex(1073746484);
UO.Print("Int2Hex: " + Convert.ToString(result));
```

<a name="uo-int2hex-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Formatiert int als hexadezimale serial-Zeichenfolge.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

<a name="uo-int2hex-2-explizite-option--skriptfunktion"></a>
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

<a name="uo-int2hex-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="uo-int2hex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-int2hex-uoint2hexvalue--uoint2hexany"></a>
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

---

<a name="uo-scanint"></a>
## UO.ScanInt

[Українська](UO-Topic-conversion-compatibility#uo-scanint) · [Русский](RU-UO-Topic-conversion-compatibility#uo-scanint) · [English](EN-UO-Topic-conversion-compatibility#uo-scanint) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-scanint) · [Français](FR-UO-Topic-conversion-compatibility#uo-scanint) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-scanint) · [Español](ES-UO-Topic-conversion-compatibility#uo-scanint) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-scanint) · [日本語](JA-UO-Topic-conversion-compatibility#uo-scanint) · [한국어](KO-UO-Topic-conversion-compatibility#uo-scanint)

<a name="uo-scanint-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ScanInt(object? textValue, object? startValue);
```

Sucht die erste vorzeichenbehaftete double/Hex-Zahl in der Zeichenfolge, beginnend an der Position.

<a name="uo-scanint-parameter"></a>
### Parameter

- `textValue` – Text über ToString. Sucht nach der ersten Übereinstimmung des regulären Ausdrucks [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` – int, Nullposition UTF-16. Begrenzt auf 0..text.Length; nicht indexiert von 1.

<a name="uo-scanint-rückgabewert"></a>
### Rückgabewert

int ist die erste erkannte 32-Bit-Nummer. Es gibt keine Übereinstimmung oder die Nummer passt nicht - 0; eine echte Null ergibt ebenfalls 0.

<a name="uo-scanint-verhalten"></a>
### Verhalten

- Regex.Match wird auf Substring(start) angewendet. Wenn beim ersten Treffer TryStr2Int nicht konvertiert werden kann, werden die nächsten Zahlen nicht durchsucht. Der Bruchteil, wie z. B. .5, ist nicht im numerischen Token enthalten.
- Ein negativer Anfang wird zu 0, ein Anfang über das Ende der Zeile hinaus wird zu text.Length und das Ergebnis ist 0. Die ursprüngliche Zeile ändert sich nicht.

<a name="uo-scanint-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-scanint-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ScanInt("gold=123", 0);
UO.Print("ScanInt: " + Convert.ToString(result));
```

<a name="uo-scanint-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Sucht die erste vorzeichenbehaftete double/Hex-Zahl in der Zeichenfolge, beginnend an der Position.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

<a name="uo-scanint-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Regex.Match wird auf Substring(start) angewendet. Wenn beim ersten Treffer TryStr2Int nicht konvertiert werden kann, werden die nächsten Zahlen nicht durchsucht. Der Bruchteil, wie z. B. .5, ist nicht im numerischen Token enthalten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

<a name="uo-scanint-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ein negativer Anfang wird zu 0, ein Anfang über das Ende der Zeile hinaus wird zu text.Length und das Ergebnis ist 0. Die ursprüngliche Zeile ändert sich nicht.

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-scanint-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-scanint-uoscaninttextvalue-startvalue--uoscanintanyany"></a>
#### `UO.ScanInt(textValue, startValue)` — `UO.ScanInt(Any,Any)`

**Parameter:** `textValue` (Any), `startValue` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ScanInt`](DE-Runtime-Helpers-9#helper-93aa1a3abe2b81ca).
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `textValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(startValue)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(match.Value, out int value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ScanInt(InjectionValue textValue, InjectionValue startValue)

        {

            string text = textValue.ToString() ?? string.Empty;

            int start = Math.Max(0, Math.Min(text.Length, NumberConversions.ToInt(startValue)));

            Match match = Regex.Match(text.Substring(start), @"[-+]?(?:0[xX][0-9A-Fa-f]+|\d+)", RegexOptions.CultureInvariant);

            return match.Success && NumberConversions.TryStr2Int(match.Value, out int value) ? value : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shutdownwindows"></a>
## UO.ShutdownWindows

[Українська](UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Русский](RU-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [English](EN-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Français](FR-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Español](ES-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [日本語](JA-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [한국어](KO-UO-Topic-conversion-compatibility#uo-shutdownwindows)

<a name="uo-shutdownwindows-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ShutdownWindows(object? state);
```

Lehnt immer den Versuch ab, Windows über ein Skript herunterzufahren.

<a name="uo-shutdownwindows-parameter"></a>
### Parameter

- `state` – Legacy-Argument wird in der Signatur gespeichert, aber nicht verwendet: Jeder Anruf wird blockiert.

<a name="uo-shutdownwindows-rückgabewert"></a>
### Rückgabewert

Es gibt kein normales Ergebnis: NativeSubrutineException mit der Meldung „shutdownwindows ist absichtlich blockiert: Skripte fahren Windows möglicherweise nicht herunter.“

<a name="uo-shutdownwindows-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias löst sofort eine Ausnahme aus. Es erfolgt kein Herunterfahren, Neustarten oder Starten eines externen Prozesses.
- Alle drei Beispiele zeigen absichtlich verbotene Aufrufe und schlagen bei der Ausführung fehl. Sie können nicht als Bedingung für ein erfolgreiches Herunterfahren verwendet werden.

<a name="uo-shutdownwindows-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-shutdownwindows-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
try { UO.ShutdownWindows(0); }
catch (Exception error) { UO.Print(error.Message); }
```

<a name="uo-shutdownwindows-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Lehnt immer den Versuch ab, Windows über ein Skript herunterzufahren.

```csharp
UO.ShutdownWindows(0);
```

<a name="uo-shutdownwindows-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias löst sofort eine Ausnahme aus. Es erfolgt kein Herunterfahren, Neustarten oder Starten eines externen Prozesses.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ShutdownWindows(1);
    return null;
}
```

<a name="uo-shutdownwindows-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Alle drei Beispiele zeigen absichtlich verbotene Aufrufe und schlagen bei der Ausführung fehl. Sie können nicht als Bedingung für ein erfolgreiches Herunterfahren verwendet werden.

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
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shutdownwindows-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-shutdownwindows-uoshutdownwindowsstate--uoshutdownwindowsany"></a>
#### `UO.ShutdownWindows(state)` — `UO.ShutdownWindows(Any)`

**Parameter:** `state` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-1#helper-1a75130fcbd459ed).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "shutdownwindows":

                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
