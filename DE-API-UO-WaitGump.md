[Українська](API-UO-WaitGump) · [Русский](RU-API-UO-WaitGump) · [English](EN-API-UO-WaitGump) · [Deutsch](DE-API-UO-WaitGump) · [Français](FR-API-UO-WaitGump) · [Italiano](IT-API-UO-WaitGump) · [Español](ES-API-UO-WaitGump) · [繁體中文](ZH-TW-API-UO-WaitGump) · [日本語](JA-API-UO-WaitGump) · [한국어](KO-API-UO-WaitGump)

# UO.WaitGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.WaitGump(object? value);
void UO.WaitGump(object? trigger1, object? trigger2);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14, object? trigger15);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14, object? trigger15, object? trigger16);
```

Registriert eine Folge einmaliger Reaktionen auf Schaltflächen. Das Skript läuft sofort weiter; Das Fehlen eines Fensters führt nicht zu einer Verzögerung von 30 Sekunden.

## Parameter

- `value` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger1` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger2` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger3` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger4` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger5` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger6` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger7` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger8` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger9` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger10` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger11` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger12` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger13` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger14` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger15` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger16` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.

## Rückgabewert

void – gibt nichts zurück: weder Erfolg, noch einen neuen Wert, noch Serverbestätigung.

## Verhalten

- Sucht nach einem echten Activate-Button mit der gewünschten ButtonID; Schaltflächen zum Wechseln von Seiten und Fenstern ohne die erforderliche Schaltfläche werden übersprungen. Nachfolgende ID umgehen nicht das erste Warten. Für eine Markup-Übermittlung – nicht mehr als eine Antwort in einem Fenster. Das aktualisierte Markup kann dasselbe Fensterobjekt verwenden.
- Der nächste WaitGump desselben Skripts schließt seine ausstehende Sequenz ab. Die Suche ist nicht auf GumpID beschränkt: Verwenden Sie NumGumpButton oder SendGumpSelect für eine genaue Auswahl. ButtonID=0 funktioniert nur, wenn eine vorhandene Aktivierungsschaltfläche mit ID 0 vorhanden ist; Dies ist kein universeller Verschluss.
- Der normale Abschluss des Vorgangs erspart das Warten. Wenn Sie den Eigentümer oder Terminate mit seinem Namen stornieren, werden seine Wartezeiten entfernt; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitGump");
UO.WaitGump(100);
```

### 1. Eine Antwort: direktes Drehbuch

**Parameter und Ablauf:**

- 100 – ButtonID der Antwort. WaitGump registriert es vor UseObject; Eine weitere Ausführung bedeutet nicht, dass der Server die Antwort bereits akzeptiert hat.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

### 2. Mehrere Schritte – Skriptfunktion

**Parameter und Ablauf:**

- 7, 22 und 1 sind die ButtonIDs der sequentiellen Formulare. Diese ID werden der Reihe nach überprüft. Die Anzahl der Argumente gibt nicht die Verzögerung an; Der Anruf protokolliert die gesamte Sequenz.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Erwartungen abbrechen – Skriptklasse

**Parameter und Ablauf:**

- Die Zeile 7|22|1 gibt die gleiche Reihenfolge an. TerminateAll löscht dann alle ausstehenden Gumps und stoppt alle Vorgänge; Dies ist eine globale Aktion.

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

### `UO.WaitGump(value)` — `UO.WaitGump(Any)`

**Parameter:** `value` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-867410bb7b937c11).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

### `UO.WaitGump(value)` — `UO.WaitGump(Integer)`

**Parameter:** `value` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](DE-Runtime-Helpers-2#helper-2405752653d8f98a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGumpSelect`](DE-Runtime-Helpers-D#helper-d350bc2bf683581e): `bridge.WaitGumpSelect(triggerId, 30_000)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(int triggerId)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });

            else bridge.WaitGumpSelect(triggerId, 30_000);

        }
```

### `UO.WaitGump(value)` — `UO.WaitGump(String)`

**Parameter:** `value` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](DE-Runtime-Helpers-D#helper-df4f6aff12c81042).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(chain)`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](DE-Runtime-Helpers-2#helper-2405752653d8f98a): `WaitGump(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(string triggerId)

        {

            string text = (triggerId ?? string.Empty).Trim();

            if (text.Contains('|') || text.Contains(','))

            {

                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select(value => new InjectionValue(value.Trim())).ToArray();

                CompactWaitGump(chain);

                return;

            }

            WaitGump(NumberConversions.ToInt(triggerId));

        }
```

### `UO.WaitGump(trigger1, trigger2)` — `UO.WaitGump(Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3)` — `UO.WaitGump(Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4)` — `UO.WaitGump(Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5)` — `UO.WaitGump(Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14, trigger15)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any), `trigger15` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14, trigger15, trigger16)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any), `trigger15` (Any), `trigger16` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
