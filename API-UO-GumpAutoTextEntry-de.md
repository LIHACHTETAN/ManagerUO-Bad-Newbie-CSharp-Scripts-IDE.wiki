# UO.GumpAutoTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Setzt einen Wert einmalig im ersten passenden Steuerelement eines Server-Gumps. Fehlt es, bleibt die Aktion ausstehend.

## Genaue Syntax

```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```

## Parameter

- `TextEntryID` — Integer — genaue ID des betreffenden Steuerelementtyps. Kein Index, keine GumpID und keine Fenster-Serial. 0 ist eine gewöhnliche ID und wählt nicht ersatzweise das erste Element.
- `Value` — String — Feldtext; eine leere Zeichenfolge leert das Feld. Längen- und Zeichenbeschränkungen des Feldes bleiben bestehen.

## Rückgabewert

Unit — kein Rückgabewert: weder Erfolg noch neuer Wert noch Serverbestätigung.

## Verhalten

- Prüft bestehende Fenster in aktueller Oberflächenreihenfolge, danach empfangene oder neu aufgebaute Serverlayouts. Der erste passende Typ mit passender ID verbraucht die Aktion. Für ein bestimmtes Fenster NumGump* mit Index verwenden.
- Ausstehende Felder werden vor automatischen Schaltflächenantworten gesetzt. Ein erneuter Aufruf mit gleichem Typ und gleicher ID im selben Skript ersetzt einen noch ausstehenden Wert. Höchstens 1024 ausstehende Felder im Client; Überschreitung verursacht einen Skriptfehler.
- Normales Prozedurende erhält ausstehende Aktionen. Abbruch des Besitzers oder Terminate mit seinem Namen entfernt sie; TerminateAll entfernt alle, auch die beendeter Prozeduren. Ein Weltwechsel leert die Warteschlange. Keine Speicherung im Profil.
- Ein Feld kann Text kürzen oder ablehnen; das gefundene Element verbraucht die Aktion dennoch. Der Befehl sendet keine Schaltflächenantwort und wartet nicht auf den Server. Text mit GetGumpInfo/NumGumpTextEntry prüfen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Setzt den Wert des Elements einmal im ersten geeigneten Server-Gump; Wenn das Element noch nicht existiert, wird das Warten erspart.

Eingetragene Formulare:
```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```

Überprüft zunächst vorhandene Fenster in der aktuellen Schnittstellenreihenfolge, dann neue oder aktualisierte Serverlayouts. Wird beim ersten Treffer des Typs und ID einmal ausgelöst. Verwenden Sie für ein bestimmtes Fenster NumGump* mit einem Index.

Getestetes Fragment C#:
```csharp
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. QueueGumpControl

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Alle ausstehenden Felder werden vor den automatischen Schaltflächenantworten angewendet. Eine Wiederholung desselben Typs und ID in einem Skript ersetzt den Wert, der noch nicht ausgeführt wurde. Limit – 1024 ausstehende Clientfelder; Eine Überschreitung führt zu einem Skriptfehler.

Getestetes Fragment C#:
```csharp
private void QueueGumpControl(string kind, int id, string value)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpControl(kind, id, value);
            else bridge.SetGumpValue(-1, kind, id, value);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `QueueGumpControl`.

#### 3. SetGumpValue

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der normale Abschluss des Vorgangs erspart das Warten. Durch die Streichung des Eigentümers oder Terminate mit seinem Namen werden seine Erwartungen gelöscht; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

Getestetes Fragment C#:
```csharp
public void SetGumpValue(int gumpId, string identifier, int key, string state)
        {
            if (TrySetGumpValue(gumpId, identifier, key, state) == 0)
                Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}");
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetGumpValue`.

Unit – gibt nichts zurück: weder Erfolg, noch einen neuen Wert, noch Serverbestätigung.


## Beispiele

### Offenes Element ausfüllen

```vb
# Offenes Element ausfüllen
#
# Setzt einen Wert einmalig im ersten passenden Steuerelement eines Server-Gumps. Fehlt es,
# bleibt die Aktion ausstehend.
#
# Unit — kein Rückgabewert: weder Erfolg noch neuer Wert noch Serverbestätigung.

SUB Main()
    # 33 ist eine Beispiel-ID; durch die tatsächliche ID aus InfoGump ersetzen. Der zweite Parameter
    # ist der Wert. Fehlt das Element, bleibt die Aktion ausstehend.

    UO.GumpAutoTextEntry(33, '500')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 33 ist eine Beispiel-ID; durch die tatsächliche ID aus InfoGump ersetzen. Der zweite Parameter ist der Wert. Fehlt das Element, bleibt die Aktion ausstehend.

### Vor dem Öffnen ausfüllen

```vb
# Vor dem Öffnen ausfüllen
#
# Setzt einen Wert einmalig im ersten passenden Steuerelement eines Server-Gumps. Fehlt es,
# bleibt die Aktion ausstehend.
#
# Unit — kein Rückgabewert: weder Erfolg noch neuer Wert noch Serverbestätigung.

SUB Main()
    # 33 ist die Element-ID, 100 eine Beispiel-ButtonID zur Bestätigung und 0x40001234 die Serial
    # des Objekts, das das Formular öffnet. Alle drei anpassen. Das Feld wird vor der Antwort
    # gesetzt, auch bei späterem Fenstereingang.

    UO.GumpAutoTextEntry(33, '500')
    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 33 ist die Element-ID, 100 eine Beispiel-ButtonID zur Bestätigung und 0x40001234 die Serial des Objekts, das das Formular öffnet. Alle drei anpassen. Das Feld wird vor der Antwort gesetzt, auch bei späterem Fenstereingang.

### Ausstehenden Wert ersetzen

```vb
# Ausstehenden Wert ersetzen
#
# Setzt einen Wert einmalig im ersten passenden Steuerelement eines Server-Gumps. Fehlt es,
# bleibt die Aktion ausstehend.
#
# Unit — kein Rückgabewert: weder Erfolg noch neuer Wert noch Serverbestätigung.

SUB Main()
    # Beide Aufrufe verwenden ID 33. Vor dem Eintreffen des Elements gilt der letzte Wert. Bei
    # offenem Fenster werden beide Änderungen sofort in Aufrufreihenfolge ausgeführt.

    UO.GumpAutoTextEntry(33, '500')
    UO.GumpAutoTextEntry(33, '')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beide Aufrufe verwenden ID 33. Vor dem Eintreffen des Elements gilt der letzte Wert. Bei offenem Fenster werden beide Änderungen sofort in Aufrufreihenfolge ausgeführt.

---

[ru](API-UO-GumpAutoTextEntry) · [en](API-UO-GumpAutoTextEntry-en) · [uk](API-UO-GumpAutoTextEntry-uk) · [de](API-UO-GumpAutoTextEntry-de) · [fr](API-UO-GumpAutoTextEntry-fr) · [it](API-UO-GumpAutoTextEntry-it) · [es](API-UO-GumpAutoTextEntry-es) · [zh-tw](API-UO-GumpAutoTextEntry-zh-tw) · [ja](API-UO-GumpAutoTextEntry-ja) · [ko](API-UO-GumpAutoTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
