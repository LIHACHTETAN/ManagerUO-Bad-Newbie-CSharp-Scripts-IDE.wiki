[Українська](UO-Topic-mouse-keyboard) · [Русский](RU-UO-Topic-mouse-keyboard) · [English](EN-UO-Topic-mouse-keyboard) · [Deutsch](DE-UO-Topic-mouse-keyboard) · [Français](FR-UO-Topic-mouse-keyboard) · [Italiano](IT-UO-Topic-mouse-keyboard) · [Español](ES-UO-Topic-mouse-keyboard) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard) · [日本語](JA-UO-Topic-mouse-keyboard) · [한국어](KO-UO-Topic-mouse-keyboard)

# Maus und Tastatur

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Maus- und Tastatureingabe. Bildschirmkoordinaten, Weltzellen und Koordinaten innerhalb eines Gumps haben unterschiedliche Bedeutungen.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Click | [UO.Click](DE-UO-Topic-mouse-keyboard#uo-click) |
| LClick | [UO.LClick](DE-UO-Topic-mouse-keyboard#uo-lclick) |
| RClick | [UO.RClick](DE-UO-Topic-mouse-keyboard#uo-rclick) |
| DoubleClick | [UO.LDblClick](DE-UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](DE-UO-Topic-mouse-keyboard#uo-rdblclick) |
| KeyPress | [UO.KeyPress](DE-UO-Topic-mouse-keyboard#uo-keypress) |
| Press | [UO.Press](DE-UO-Topic-mouse-keyboard#uo-press) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Eingang

[UO.Click](DE-UO-Topic-mouse-keyboard#uo-click) · [UO.LClick](DE-UO-Topic-mouse-keyboard#uo-lclick) · [UO.RClick](DE-UO-Topic-mouse-keyboard#uo-rclick) · [UO.LDblClick](DE-UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](DE-UO-Topic-mouse-keyboard#uo-rdblclick) · [UO.KeyPress](DE-UO-Topic-mouse-keyboard#uo-keypress) · [UO.Press](DE-UO-Topic-mouse-keyboard#uo-press)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.LClick

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-mouse-keyboard#uo-lclick)

```csharp
UO.LClick(100, 100);
```

### UO.KeyPress

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-mouse-keyboard#uo-keypress)

```csharp
UO.KeyPress(0x70);
```

## Vollständige Befehlsreferenz

---

<a name="uo-click"></a>
## UO.Click

[Українська](UO-Topic-mouse-keyboard#uo-click) · [Русский](RU-UO-Topic-mouse-keyboard#uo-click) · [English](EN-UO-Topic-mouse-keyboard#uo-click) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-click) · [Français](FR-UO-Topic-mouse-keyboard#uo-click) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-click) · [Español](ES-UO-Topic-mouse-keyboard#uo-click) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-click) · [日本語](JA-UO-Topic-mouse-keyboard#uo-click) · [한국어](KO-UO-Topic-mouse-keyboard#uo-click)

<a name="uo-click-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Click(object? name);
```

Sendet einen einzelnen Klick auf ein Objekt über GameActions.SingleClick.

<a name="uo-click-parameter"></a>
### Parameter

- `name` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="uo-click-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-click-verhalten"></a>
### Verhalten

- Click löst die Verbindung durch ObjectChecked auf. ClickOnObject verwendet zunächst Arg für serial und ruft Click(int) auf. Hierbei handelt es sich um eine Bitte um die Unterschrift/Informationen des Artikels, nicht um DoubleClick oder die Verwendung des Artikels. Die Serverantwort kommt asynchron.

<a name="uo-click-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-click-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="uo-click-1-klicken-sie-auf-zeichen--direktes-skript"></a>
#### 1. Klicken Sie auf Zeichen – direktes Skript

**Parameter und Ablauf:**

- Ein einzelner Klick wird an self gesendet.

```csharp
UO.Click("self");
```

<a name="uo-click-2-klicken-sie-auf-das-letzte-ziel--skriptfunktion"></a>
#### 2. Klicken Sie auf das letzte Ziel – Skriptfunktion

**Parameter und Ablauf:**

- Vor dem Senden wird die lokale Existenz des Ziels überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-click-3-sie-klicken-auf-den-rucksack--skriptklasse"></a>
#### 3. Sie klicken auf den Rucksack – Skriptklasse

**Parameter und Ablauf:**

- Ein einzelner Klick auf einen Rucksack öffnet ihn nicht wie ein Doppelklick.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-click-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-click-uoclickname--uoclickany"></a>
#### `UO.Click(name)` — `UO.Click(Any)`

**Parameter:** `name` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](DE-Runtime-Helpers-4#helper-49dc839cfccb5dba).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](DE-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](DE-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-keypress"></a>
## UO.KeyPress

[Українська](UO-Topic-mouse-keyboard#uo-keypress) · [Русский](RU-UO-Topic-mouse-keyboard#uo-keypress) · [English](EN-UO-Topic-mouse-keyboard#uo-keypress) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-keypress) · [Français](FR-UO-Topic-mouse-keyboard#uo-keypress) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-keypress) · [Español](ES-UO-Topic-mouse-keyboard#uo-keypress) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress) · [日本語](JA-UO-Topic-mouse-keyboard#uo-keypress) · [한국어](KO-UO-Topic-mouse-keyboard#uo-keypress)

<a name="uo-keypress-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.KeyPress(object? key);
void UO.KeyPress(object? key, object? count);
void UO.KeyPress(object? key, object? count, object? delay);
```

Synthetisiert einen oder mehrere virtuelle Tastendrücke.

<a name="uo-keypress-parameter"></a>
### Parameter

- `key` – int virtuelle Windows-Taste, reduziert auf byte. Es handelt sich weder um eine Zeichenfolge noch um ein ID-Ziel.
- `count` – Optionale Anzahl von Wiederholungen, Standard 1. 0/negativ – kein Drücken oder Warten.
- `delay` – Optionale Pause von Millisekunden nach jedem Drücken, einschließlich des letzten; Der Standardwert ist 105. Übertragen durch Bridge.Wait ohne weitere Einschränkung durch diese Funktion.

<a name="uo-keypress-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-keypress-verhalten"></a>
### Verhalten

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt eine Schleife aus count>0: Brücke.KeyPress(Taste), Brücke.Wait(Verzögerung), Anzahl--. Bridge sendet user32 keybd_event nach unten/oben.
- Erfordert offenes Graphics ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

<a name="uo-keypress-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-keypress-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="uo-keypress-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen oder mehrere virtuelle Tastendrücke.

```csharp
UO.KeyPress(0x70);
```

<a name="uo-keypress-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt eine Schleife aus count>0: Brücke.KeyPress(Taste), Brücke.Wait(Verzögerung), Anzahl--. Bridge sendet user32 keybd_event nach unten/oben.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="uo-keypress-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-keypress-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-keypress-uokeypresskey--uokeypressinteger"></a>
#### `UO.KeyPress(key)` — `UO.KeyPress(Integer)`

**Parameter:** `key` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-B#helper-bf13ca12b8aed727).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, 1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```

<a name="uo-keypress-uokeypresskey-count--uokeypressintegerinteger"></a>
#### `UO.KeyPress(key, count)` — `UO.KeyPress(Integer,Integer)`

**Parameter:** `key` (Integer), `count` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-E#helper-e08ad21e0d20a63d).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a name="uo-keypress-uokeypresskey-count-delay--uokeypressintegerintegerinteger"></a>
#### `UO.KeyPress(key, count, delay)` — `UO.KeyPress(Integer,Integer,Integer)`

**Parameter:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-4#helper-40017d6d528c3ba6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](DE-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](DE-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lclick"></a>
## UO.LClick

[Українська](UO-Topic-mouse-keyboard#uo-lclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-lclick) · [English](EN-UO-Topic-mouse-keyboard#uo-lclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-lclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-lclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-lclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-lclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-lclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-lclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-lclick)

<a name="uo-lclick-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.LClick(object? x, object? y);
```

Synthetisiert einen einzelnen Mausklick: linke Taste.

<a name="uo-lclick-parameter"></a>
### Parameter

- `x` – int X in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.
- `y` – int Y in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.

<a name="uo-lclick-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-lclick-verhalten"></a>
### Verhalten

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow und dann MouseButton einmal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.
- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

<a name="uo-lclick-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-lclick-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="uo-lclick-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen einzelnen Mausklick: linke Taste.

```csharp
UO.LClick(100, 100);
```

<a name="uo-lclick-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow und dann MouseButton einmal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="uo-lclick-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.LClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lclick-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-lclick-uolclickx-y--uolclickintegerinteger"></a>
#### `UO.LClick(x, y)` — `UO.LClick(Integer,Integer)`

**Parameter:** `x` (Integer), `y` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LClick`](DE-Runtime-Helpers-B#helper-b2a0be5ea5699171).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`](DE-Runtime-Helpers-E#helper-ee3bc2e231659a50): `bridge.LClick(x, y)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ldblclick"></a>
## UO.LDblClick

[Українська](UO-Topic-mouse-keyboard#uo-ldblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-ldblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-ldblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-ldblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-ldblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-ldblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-ldblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-ldblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-ldblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-ldblclick)

<a name="uo-ldblclick-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.LDblClick(object? x, object? y);
```

Synthetisiert einen doppelten Mausklick: linke Taste.

<a name="uo-ldblclick-parameter"></a>
### Parameter

- `x` – int X in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.
- `y` – int Y in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.

<a name="uo-ldblclick-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-ldblclick-verhalten"></a>
### Verhalten

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton zweimal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.
- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

<a name="uo-ldblclick-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ldblclick-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen doppelten Mausklick: linke Taste.

```csharp
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton zweimal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="uo-ldblclick-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.LDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ldblclick-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-ldblclick-uoldblclickx-y--uoldblclickintegerinteger"></a>
#### `UO.LDblClick(x, y)` — `UO.LDblClick(Integer,Integer)`

**Parameter:** `x` (Integer), `y` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LDblClick`](DE-Runtime-Helpers-B#helper-bf2a627e05e1d679).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`](DE-Runtime-Helpers-5#helper-5e8a900043d0a164): `bridge.LDblClick(x, y)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-press"></a>
## UO.Press

[Українська](UO-Topic-mouse-keyboard#uo-press) · [Русский](RU-UO-Topic-mouse-keyboard#uo-press) · [English](EN-UO-Topic-mouse-keyboard#uo-press) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-press) · [Français](FR-UO-Topic-mouse-keyboard#uo-press) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-press) · [Español](ES-UO-Topic-mouse-keyboard#uo-press) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-press) · [日本語](JA-UO-Topic-mouse-keyboard#uo-press) · [한국어](KO-UO-Topic-mouse-keyboard#uo-press)

<a name="uo-press-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Press(object? key);
void UO.Press(object? key, object? count);
void UO.Press(object? key, object? count, object? delay);
```

Synthetisiert einen oder mehrere virtuelle Tastendrücke.

<a name="uo-press-parameter"></a>
### Parameter

- `key` – int virtuelle Windows-Taste, reduziert auf byte. Es handelt sich weder um eine Zeichenfolge noch um ein ID-Ziel.
- `count` – Optionale Anzahl von Wiederholungen, Standard 1. 0/negativ – kein Drücken oder Warten.
- `delay` – Optionale Pause von Millisekunden nach jedem Drücken, einschließlich des letzten; Der Standardwert ist 105. Übertragen durch Bridge.Wait ohne weitere Einschränkung durch diese Funktion.

<a name="uo-press-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-press-verhalten"></a>
### Verhalten

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt eine Schleife aus count>0: Brücke.KeyPress(Taste), Brücke.Wait(Verzögerung), Anzahl--. Bridge sendet user32 keybd_event nach unten/oben.
- Erfordert offenes Graphics ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

<a name="uo-press-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-press-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Press");
UO.Press(0x70);
```

<a name="uo-press-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen oder mehrere virtuelle Tastendrücke.

```csharp
UO.Press(0x70);
```

<a name="uo-press-2-explizite-option--skriptfunktion"></a>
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

<a name="uo-press-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="uo-press-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-press-uopresskey--uopressinteger"></a>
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

<a name="uo-press-uopresskey-count--uopressintegerinteger"></a>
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

<a name="uo-press-uopresskey-count-delay--uopressintegerintegerinteger"></a>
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

---

<a name="uo-rclick"></a>
## UO.RClick

[Українська](UO-Topic-mouse-keyboard#uo-rclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rclick)

<a name="uo-rclick-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RClick(object? x, object? y);
```

Synthetisiert einen einzelnen Mausklick: rechte Maustaste.

<a name="uo-rclick-parameter"></a>
### Parameter

- `x` – int X in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.
- `y` – int Y in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.

<a name="uo-rclick-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-rclick-verhalten"></a>
### Verhalten

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow und dann MouseButton einmal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.
- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

<a name="uo-rclick-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-rclick-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RClick");
UO.RClick(100, 100);
```

<a name="uo-rclick-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen einzelnen Mausklick: rechte Maustaste.

```csharp
UO.RClick(100, 100);
```

<a name="uo-rclick-2-explizite-option--skriptfunktion"></a>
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

<a name="uo-rclick-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="uo-rclick-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-rclick-uorclickx-y--uorclickintegerinteger"></a>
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

---

<a name="uo-rdblclick"></a>
## UO.RDblClick

[Українська](UO-Topic-mouse-keyboard#uo-rdblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rdblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rdblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rdblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rdblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rdblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rdblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rdblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rdblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rdblclick)

<a name="uo-rdblclick-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RDblClick(object? x, object? y);
```

Synthetisiert einen doppelten Mausklick: rechte Maustaste.

<a name="uo-rdblclick-parameter"></a>
### Parameter

- `x` – int X in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.
- `y` – int Y in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.

<a name="uo-rdblclick-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-rdblclick-verhalten"></a>
### Verhalten

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton zweimal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.
- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

<a name="uo-rdblclick-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-rdblclick-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RDblClick");
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen doppelten Mausklick: rechte Maustaste.

```csharp
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-2-explizite-option--skriptfunktion"></a>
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

<a name="uo-rdblclick-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="uo-rdblclick-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-rdblclick-uordblclickx-y--uordblclickintegerinteger"></a>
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
