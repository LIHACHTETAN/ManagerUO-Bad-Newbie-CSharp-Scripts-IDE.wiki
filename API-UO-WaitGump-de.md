# UO.WaitGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Registriert eine geordnete Folge einmaliger Schaltflächenantworten. Das Skript läuft sofort weiter; ein fehlendes Fenster blockiert es nicht für 30 Sekunden.

## Genaue Syntax

```text
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
```

## Parameter

- `triggerId` — Integer ButtonID oder numerischer String. Ein String kann eine durch | oder Kommas getrennte Folge enthalten. Formen mit 2..16 Parametern erlauben auch Arrays und verschachtelte Folgen. Alle IDs werden vorab ausgewertet. Eine leere Folge, mehr als 256 ausstehende Client-Schaltflächen oder mehr als 32 Verschachtelungsebenen verursachen einen Fehler ohne Teilregistrierung.
- `Value` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger1` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger2` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger3` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger4` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger5` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger6` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger7` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger8` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger9` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger10` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger11` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger12` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger13` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger14` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger15` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.
- `trigger16` — Folgenelement: Integer ButtonID, numerischer String, durch |/Kommas getrennter String oder Array dieser Elemente. Von links nach rechts nach den Regeln und Grenzen von triggerId. Value benennt den einzelnen Any-Parameter, der ebenfalls Arrays akzeptiert.

## Rückgabewert

Unit — kein Rückgabewert: weder Erfolg noch neuer Wert noch Serverbestätigung.

## Verhalten

- Benötigt eine echte Activate-Schaltfläche mit passender ButtonID; Seitenwechsel und unpassende Fenster werden übersprungen. Spätere IDs überholen die erste ausstehende ID nicht. Pro Layoutempfang höchstens eine Antwort je Fenster. Ein neues Layout darf dasselbe Fensterobjekt wiederverwenden.
- Ein weiterer WaitGump desselben Skripts ergänzt dessen ausstehende Folge. Kein GumpID-Filter: für genaue Auswahl NumGumpButton oder SendGumpSelect verwenden. ButtonID=0 benötigt eine echte Activate-Schaltfläche mit ID 0 und schließt nicht beliebige Fenster.
- Normales Prozedurende erhält ausstehende Aktionen. Abbruch des Besitzers oder Terminate mit seinem Namen entfernt sie; TerminateAll entfernt alle, auch die beendeter Prozeduren. Ein Weltwechsel leert die Warteschlange. Keine Speicherung im Profil.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WaitGump

Registriert eine Folge einmaliger Reaktionen auf Schaltflächen. Das Skript läuft sofort weiter; Das Fehlen eines Fensters führt nicht zu einer Verzögerung von 30 Sekunden.

Eingetragene Formulare:
```text
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```

Sucht nach einem echten Button Activate mit dem gewünschten ButtonID; Schaltflächen zum Wechseln von Seiten und Fenstern ohne die erforderliche Schaltfläche werden übersprungen. Nachfolgende ID umgehen nicht das erste Warten. Für eine Markup-Übermittlung – nicht mehr als eine Antwort in einem Fenster. Das aktualisierte Markup kann dasselbe Fensterobjekt verwenden.

Getestetes Fragment C#:
```csharp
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

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitGump`.

#### 2. WaitGump

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der nächste WaitGump desselben Skripts schließt seine ausstehende Sequenz ab. Die Suche ist nicht auf GumpID beschränkt: Für eine präzise Auswahl verwenden Sie NumGumpButton oder SendGumpSelect. ButtonID=0 funktioniert nur mit einer vorhandenen Taste Activate mit ID 0; Dies ist kein universeller Verschluss.

Getestetes Fragment C#:
```csharp
public void WaitGump(int triggerId)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });
            else bridge.WaitGumpSelect(triggerId, 30_000);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitGump`.

#### 3. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der normale Abschluss des Vorgangs erspart das Warten. Durch die Streichung des Eigentümers oder Terminate mit seinem Namen werden seine Erwartungen gelöscht; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

Getestetes Fragment C#:
```csharp
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 4. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der normale Abschluss des Vorgangs erspart das Warten. Durch die Streichung des Eigentümers oder Terminate mit seinem Namen werden seine Erwartungen gelöscht; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

Getestetes Fragment C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 5. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der normale Abschluss des Vorgangs erspart das Warten. Durch die Streichung des Eigentümers oder Terminate mit seinem Namen werden seine Erwartungen gelöscht; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

Getestetes Fragment C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
                int capturedArity = arity;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 6. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der normale Abschluss des Vorgangs erspart das Warten. Durch die Streichung des Eigentümers oder Terminate mit seinem Namen werden seine Erwartungen gelöscht; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

Getestetes Fragment C#:
```csharp
                string[] names = Enumerable.Range(1, capturedArity).Select(i => $"trigger{i}").ToArray();
                metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", capturedArity,
                    values =>
                    {
                        CompactWaitGump(values);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 7. CompactWaitGump

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der normale Abschluss des Vorgangs erspart das Warten. Durch die Streichung des Eigentümers oder Terminate mit seinem Namen werden seine Erwartungen gelöscht; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

Getestetes Fragment C#:
```csharp
private int CompactWaitGump(InjectionValue[] values)
        {
            if (values == null || values.Length == 0)
                throw new NativeSubrutineException("UO.WaitGump requires at least one trigger/button id.");

            if (bridge is IApiGumpAutomation automation)
            {
                var buttons = new List<int>();
                CollectGumpButtons(values, buttons);
                automation.QueueGumpButtons(buttons.ToArray());
                return 1;
            }

            foreach (InjectionValue value in values)
            {
                if (value.Kind == InjectionValueKind.Array)
                {
                    if (CompactWaitGump(value.Array) == 0)
                        return 0;
                    continue;
                }

                if (value.Kind == InjectionValueKind.String
                    && ((value.String ?? string.Empty).Contains('|') || (value.String ?? string.Empty).Contains(',')))
                {
                    InjectionValue[] nested = (value.String ?? string.Empty)
                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                        .Select(part => new InjectionValue(part.Trim())).ToArray();
                    if (CompactWaitGump(nested) == 0)
                        return 0;
                    continue;
                }

                int triggerId = NumberConversions.ToInt(value);
                if (bridge.WaitGumpSelect(triggerId, 30_000) == 0)
                    return 0;
            }
            return 1;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CompactWaitGump`.

#### 8. WaitGumpSelect

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der normale Abschluss des Vorgangs erspart das Warten. Durch die Streichung des Eigentümers oder Terminate mit seinem Namen werden seine Erwartungen gelöscht; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

Getestetes Fragment C#:
```csharp
public int WaitGumpSelect(int triggerId, int timeoutMs)
        {
            HashSet<Gump> existing = Invoke(() => ServerGumpsUnsafe().ToHashSet());
            DateTime timeout = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty));
                if (sent != 0)
                    return 1;
                if (DateTime.UtcNow >= timeout)
                    break;
                Wait(50);
            }
            while (true);
            Error($"UO.WaitGump: timeout waiting to select button {triggerId}");
            return 0;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitGumpSelect`.

Unit – gibt nichts zurück: weder Erfolg, noch einen neuen Wert, noch Serverbestätigung.


## Beispiele

### Eine Antwort

```vb
# Eine Antwort
#
# Registriert eine geordnete Folge einmaliger Schaltflächenantworten. Das Skript läuft sofort
# weiter; ein fehlendes Fenster blockiert es nicht für 30 Sekunden.
#
# Unit — kein Rückgabewert: weder Erfolg noch neuer Wert noch Serverbestätigung.

SUB Main()
    # 100 ist die Antwort-ButtonID. WaitGump registriert sie vor UseObject. Das Weiterlaufen des
    # Skripts beweist keine Serverbestätigung.

    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 100 ist die Antwort-ButtonID. WaitGump registriert sie vor UseObject. Das Weiterlaufen des Skripts beweist keine Serverbestätigung.

### Mehrere Schritte

```vb
# Mehrere Schritte
#
# Registriert eine geordnete Folge einmaliger Schaltflächenantworten. Das Skript läuft sofort
# weiter; ein fehlendes Fenster blockiert es nicht für 30 Sekunden.
#
# Unit — kein Rückgabewert: weder Erfolg noch neuer Wert noch Serverbestätigung.

SUB Main()
    # 7, 22 und 1 sind ButtonIDs aufeinanderfolgender Formulare und werden in dieser Reihenfolge
    # geprüft. Die Parameteranzahl ist keine Wartezeit; registriert wird die gesamte Folge.

    UO.WaitGump(7,22,1)
    UO.UseObject('0x40001234')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 7, 22 und 1 sind ButtonIDs aufeinanderfolgender Formulare und werden in dieser Reihenfolge geprüft. Die Parameteranzahl ist keine Wartezeit; registriert wird die gesamte Folge.

### Wartende Aktionen abbrechen

```vb
# Wartende Aktionen abbrechen
#
# Registriert eine geordnete Folge einmaliger Schaltflächenantworten. Das Skript läuft sofort
# weiter; ein fehlendes Fenster blockiert es nicht für 30 Sekunden.
#
# Unit — kein Rückgabewert: weder Erfolg noch neuer Wert noch Serverbestätigung.

SUB Main()
    # 7|22|1 beschreibt dieselbe Folge. TerminateAll entfernt anschließend alle ausstehenden
    # Gump-Aktionen und stoppt alle Prozeduren; die Wirkung ist global.

    UO.WaitGump('7|22|1')
    UO.TerminateAll()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 7|22|1 beschreibt dieselbe Folge. TerminateAll entfernt anschließend alle ausstehenden Gump-Aktionen und stoppt alle Prozeduren; die Wirkung ist global.

---

[ru](API-UO-WaitGump) · [en](API-UO-WaitGump-en) · [uk](API-UO-WaitGump-uk) · [de](API-UO-WaitGump-de) · [fr](API-UO-WaitGump-fr) · [it](API-UO-WaitGump-it) · [es](API-UO-WaitGump-es) · [zh-tw](API-UO-WaitGump-zh-tw) · [ja](API-UO-WaitGump-ja) · [ko](API-UO-WaitGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
