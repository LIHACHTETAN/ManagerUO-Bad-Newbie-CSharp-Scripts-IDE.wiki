# UO.NumGumpTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Legt den Text des Eingabefelds im Server nach Index fest.

## Genaue Syntax

```text
UO.NumGumpTextEntry(GumpIndex:Any, TextEntryID:Any, Value:Any) -> Integer
```

## Parameter

- `GumpIndex` — Obligatorisch Integer ist der Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Bitte überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie fortfahren.
- `TextEntryID` — Integer ist das genaue ID des Elements aus der Gump-Beschreibung. Dies ist nicht die Seriennummer des Elements; das fehlende ID wird nicht durch einen Index ersetzt.
- `Value` — String – neuer Text. Eine leere Zeichenfolge löscht das Feld; Längen-/Zeichenbeschränkungen für das Feld selbst bleiben erhalten.

## Rückgabewert

Integer (Boolean) — 1, wenn das erforderliche Element gefunden wird und sein Endwert mit dem angegebenen übereinstimmt; 0, wenn der Index ungültig ist, kein ID/Elementtyp vorhanden ist oder wenn das Feld keinen genauen Wert akzeptiert hat. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ändert den lokalen Status. Die Felder und aktivierten Optionsfelder werden gesendet, gefolgt von der Schaltflächenantwort.
- Durch die Auswahl eines Optionsfelds wird die Auswahl des benachbarten Optionsfelds derselben Gruppe aufgehoben. Normale Kontrollkästchen sind unabhängig.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Legt den Text des Eingabefelds im Server nach Index fest.

Eingetragene Formulare:
```text
UO.NumGumpTextEntry(GumpIndex:Any, TextEntryID:Any, Value:Any) -> Integer
```

Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

Getestetes Fragment C#:
```csharp
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SetIndexedGumpValue

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Ändert den lokalen Status. Die Felder und aktivierten Optionsfelder werden gesendet, gefolgt von der Schaltflächenantwort.

Getestetes Fragment C#:
```csharp
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)
            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)
                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetIndexedGumpValue`.

#### 3. TrySetGumpValue

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Durch die Auswahl eines Optionsfelds wird die Auswahl des benachbarten Optionsfelds derselben Gruppe aufgehoben. Normale Kontrollkästchen sind unabhängig.

Getestetes Fragment C#:
```csharp
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)
            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TrySetGumpValue`.

Integer (Boolean) — 1, wenn das erforderliche Element gefunden wird und sein Endwert mit dem angegebenen übereinstimmt; 0, wenn der Index ungültig ist, kein ID/Elementtyp vorhanden ist oder wenn das Feld keinen genauen Wert akzeptiert hat. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.


## Beispiele

### Stellen Sie den Wert ein und überprüfen Sie das Ergebnis

```vb
# Stellen Sie den Wert ein und überprüfen Sie das Ergebnis
#
# Legt den Text des Eingabefelds im Server nach Index fest.
#
# Integer (Boolean) — 1, wenn das erforderliche Element gefunden wird und sein Endwert übereinstimmt
# gegeben; 0, wenn der Index ungültig ist, kein ID/Elementtyp vorhanden ist oder wenn das Feld nicht gültig ist
# nahm den exakten Wert an. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.

SUB Main()
    # 0 – Fensterindex; 33 – exaktes TextEntryID; '500' – neuer Wert. Ersetzen Sie 33 ID von Ihrem
    # Gampa.

    VAR ok = UO.NumGumpTextEntry(0, 33, '500')
    IF ok = 0 THEN
        UO.Print('Control missing or value rejected')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 – Fensterindex; 33 – exaktes TextEntryID; '500' – neuer Wert. Ersetzen Sie 33 durch ID aus Ihrem Gump.

### Klarer Wert

```vb
# Klarer Wert
#
# Legt den Text des Eingabefelds im Server nach Index fest.
#
# Integer (Boolean) — 1, wenn das erforderliche Element gefunden wird und sein Endwert übereinstimmt
# gegeben; 0, wenn der Index ungültig ist, kein ID/Elementtyp vorhanden ist oder wenn das Feld nicht gültig ist
# nahm den exakten Wert an. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.

SUB Main()
    # '' löscht das Feld oder deaktiviert es. Der Erfolg der Änderung wird zurückgegeben, nicht der neue Wert des Feldes.

    VAR ok = UO.NumGumpTextEntry(0, 33, '')
    UO.Print(STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- '' löscht das Feld oder deaktiviert es. Der Erfolg der Änderung wird zurückgegeben, nicht der neue Wert des Feldes.

### Füllen Sie es aus, bevor Sie antworten

```vb
# Füllen Sie es aus, bevor Sie antworten
#
# Legt den Text des Eingabefelds im Server nach Index fest.
#
# Integer (Boolean) — 1, wenn das erforderliche Element gefunden wird und sein Endwert übereinstimmt
# gegeben; 0, wenn der Index ungültig ist, kein ID/Elementtyp vorhanden ist oder wenn das Feld nicht gültig ist
# nahm den exakten Wert an. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.

SUB Main()
    # 100 – Beispiel einer Serverbestätigung ButtonID; Es muss ersetzt werden ID Ihres Fensters. 0 in
    # SendGumpSelect(0,100) – Fensterindex.
    # Die Antwort kann den Gump schließen und die Indizes ändern. sent bedeutet lokales Senden, nicht
    # das vom Server bestätigte Ergebnis der Operation.

    IF UO.NumGumpTextEntry(0, 33, '500') THEN
        VAR sent = UO.SendGumpSelect(0, 100)
        UO.Print(STR(sent))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 100 – Beispiel einer Serverbestätigung ButtonID; Es muss ersetzt werden ID Ihres Fensters. 0 bis SendGumpSelect(0,100) – Fensterindex.
- Die Antwort kann den Gump schließen und die Indizes ändern. sent bedeutet lokales Senden, das Ergebnis des Vorgangs wird vom Server nicht bestätigt.

---

[ru](API-UO-NumGumpTextEntry) · [en](API-UO-NumGumpTextEntry-en) · [uk](API-UO-NumGumpTextEntry-uk) · [de](API-UO-NumGumpTextEntry-de) · [fr](API-UO-NumGumpTextEntry-fr) · [it](API-UO-NumGumpTextEntry-it) · [es](API-UO-NumGumpTextEntry-es) · [zh-tw](API-UO-NumGumpTextEntry-zh-tw) · [ja](API-UO-NumGumpTextEntry-ja) · [ko](API-UO-NumGumpTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
