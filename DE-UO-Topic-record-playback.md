[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# Aufnahme/Wiedergabe

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Unterstützte Aktionen aufzeichnen und wiederholen. Die Zusammensetzung der Aufnahme- und Wiedergabebeschränkungen wird durch die Implementierung der Befehle bestimmt.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| SetRec | [UO.SetRec](DE-UO-Topic-record-playback#uosetrec-1) |
| UseRec | [UO.UseRec](DE-UO-Topic-record-playback#uouserec-1) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Aufnahme

[UO.SetRec](DE-UO-Topic-record-playback#uosetrec-1) · [UO.UseRec](DE-UO-Topic-record-playback#uouserec-1)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.SetRec

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-record-playback#uosetrec-1)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-record-playback#uouserec-1)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

## Vollständige Befehlsreferenz

---

<a name="uo-setrec"></a>
## UO.SetRec

[Українська](UO-Topic-record-playback#uosetrec-1) · [Русский](RU-UO-Topic-record-playback#uosetrec-1) · [English](EN-UO-Topic-record-playback#uosetrec-1) · [Deutsch](DE-UO-Topic-record-playback#uosetrec-1) · [Français](FR-UO-Topic-record-playback#uosetrec-1) · [Italiano](IT-UO-Topic-record-playback#uosetrec-1) · [Español](ES-UO-Topic-record-playback#uosetrec-1) · [繁體中文](ZH-TW-UO-Topic-record-playback#uosetrec-1) · [日本語](JA-UO-Topic-record-playback#uosetrec-1) · [한국어](KO-UO-Topic-record-playback#uosetrec-1)

<a name="uo-setrec-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetRec();
```

Bereitet die Aufzeichnung des nächsten Legacy-Befehls UO vor.

<a name="uo-setrec-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-setrec-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-setrec-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias löscht den Status. RecordedAction und setzt recordNextLegacyAction=true. Der nächste Aufruf an denselben Legacy-Dispatcher, außer SetRec/UseRec, serialisiert den Namen und die Argumente vor der Ausführung des Befehls und löscht dann das Flag.
- Dabei werden nicht alle Mausaktionen, alle UO-Getter oder Serverereignisse aufgezeichnet. Wiederholt nur einen Befehl von einem unterstützten Legacy-Dispatcher. Der alte Speicher wird sofort gelöscht.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.
- Der Eintrag behält die Argumenttypen int, double, string, recursive Array und void bei. Andere Objekte werden als Text ToString geschrieben; Das Live-Objekt/Handle wird bei Wiederholung nicht wiederhergestellt.
- RecordedAction ist der allgemeine Status des Profils und recordNextLegacyAction/replayingLegacyAction sind die privaten Felder dieses InjectionApiUO. Nur diese Instanz zeichnet ihren nächsten Legacy-Aufruf auf. Ein anderes Skript kann einen gemeinsamen Schreibvorgang löschen oder wiederholen, verbraucht jedoch nicht das Schreibwarteflag dieser Instanz.
- Es wird nur SetRec() registriert, streng ohne Argumente. Es löscht RecordedAction sofort, sodass „remain()“ 0 zurückgibt, bevor eine nachfolgende Legacy-Aktion von dieser Instanz geschrieben wird; Durch die Aktivierung der Schreibwartezeit wird keine gespeicherte Aktion erstellt. „remain()“ liest nur das Warteflag und verbraucht es nicht.

<a name="uo-setrec-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setrec-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetRec");
UO.SetRec();
```

<a name="uo-setrec-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Bereitet die Aufzeichnung des nächsten Legacy-Befehls UO vor.

```csharp
UO.SetRec();
UO.Light(15);
```

<a name="uo-setrec-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias löscht den Status. RecordedAction und setzt recordNextLegacyAction=true. Der nächste Aufruf an denselben Legacy-Dispatcher, außer SetRec/UseRec, serialisiert den Namen und die Argumente vor der Ausführung des Befehls und löscht dann das Flag.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

<a name="uo-setrec-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dabei werden nicht alle Mausaktionen, alle UO-Getter oder Serverereignisse aufgezeichnet. Wiederholt nur einen Befehl von einem unterstützten Legacy-Dispatcher. Der alte Speicher wird sofort gelöscht.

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
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrec-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-setrec-uosetrec--uosetrec"></a>
#### `UO.SetRec()` — `UO.SetRec()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-userec"></a>
## UO.UseRec

[Українська](UO-Topic-record-playback#uouserec-1) · [Русский](RU-UO-Topic-record-playback#uouserec-1) · [English](EN-UO-Topic-record-playback#uouserec-1) · [Deutsch](DE-UO-Topic-record-playback#uouserec-1) · [Français](FR-UO-Topic-record-playback#uouserec-1) · [Italiano](IT-UO-Topic-record-playback#uouserec-1) · [Español](ES-UO-Topic-record-playback#uouserec-1) · [繁體中文](ZH-TW-UO-Topic-record-playback#uouserec-1) · [日本語](JA-UO-Topic-record-playback#uouserec-1) · [한국어](KO-UO-Topic-record-playback#uouserec-1)

<a name="uo-userec-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UseRec();
```

Wiederholt den gespeicherten Legacy-Befehl UO.

<a name="uo-userec-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-userec-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-userec-verhalten"></a>
### Verhalten

- TryDeserializeRecordedLegacyAction prüft das YOKOREC1-Präfix und die typisierten Argumente. Kein/ungültiger Eintrag – lokale Meldung, keine Aktion. Ein gültiger Eintrag ruft ExecuteLegacyManualAlias mit dem gespeicherten Namen und den Argumenten auf.
- Das Flag replayingLegacyAction schützt die Wiedergabe davor, sich selbst zu schreiben, und wird auch bei einem Fehler gelöscht `finally`. Der Eintrag wird nach Wiederholung nicht gelöscht: UseRec kann erneut aufgerufen werden. Namen/serial werden nach gespeicherten Typen und der aktuellen Welt aufgelöst.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.
- Der Eintrag behält die Argumenttypen int, double, string, recursive Array und void bei. Andere Objekte werden als Text ToString geschrieben; Das Live-Objekt/Handle wird bei Wiederholung nicht wiederhergestellt.
- RecordedAction ist der allgemeine Status des Profils und recordNextLegacyAction/replayingLegacyAction sind die privaten Felder dieses InjectionApiUO. Nur diese Instanz zeichnet ihren nächsten Legacy-Aufruf auf. Ein anderes Skript kann einen gemeinsamen Schreibvorgang löschen oder wiederholen, verbraucht jedoch nicht das Schreibwarteflag dieser Instanz.

<a name="uo-userec-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-userec-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="uo-userec-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Wiederholt den gespeicherten Legacy-Befehl UO.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="uo-userec-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- TryDeserializeRecordedLegacyAction prüft das YOKOREC1-Präfix und die typisierten Argumente. Kein/ungültiger Eintrag – lokale Meldung, keine Aktion. Ein gültiger Eintrag ruft ExecuteLegacyManualAlias mit dem gespeicherten Namen und den Argumenten auf.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

<a name="uo-userec-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Flag replayingLegacyAction schützt die Wiedergabe davor, sich selbst zu schreiben, und wird auch bei einem Fehler gelöscht `finally`. Der Eintrag wird nach Wiederholung nicht gelöscht: UseRec kann erneut aufgerufen werden. Namen/serial werden nach gespeicherten Typen und der aktuellen Welt aufgelöst.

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
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-userec-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-userec-uouserec--uouserec"></a>
#### `UO.UseRec()` — `UO.UseRec()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](DE-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuotrydeserializerecordedlegacyaction): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "userec":

                    if (!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments))

                    {

                        if (bridge != null) SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.");

                        break;

                    }

                    replayingLegacyAction = true;

                    try

                    {

                        ExecuteLegacyManualAlias(recordedName, recordedArguments);

                    }

                    finally

                    {

                        replayingLegacyAction = false;

                    }

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
