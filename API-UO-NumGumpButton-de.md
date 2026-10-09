# UO.NumGumpButton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Aktiviert eine vorhandene Server-Gump-Schaltfläche durch strikten Fensterindex und genaues ButtonID.

## Genaue Syntax

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

## Parameter

- `GumpIndex` — Obligatorisch Integer ist der Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Bitte überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie fortfahren.
- `Value` — Integer - ButtonID aus der Beschreibung einer regulären Schaltfläche. Nicht die Zeilennummer, nicht die graphic-Taste, nicht die GumpID.

## Rückgabewert

Integer (Boolean) – 1, wenn das Fenster und die Schaltfläche gefunden werden und die lokale Aktion ausgeführt wird; 0, wenn kein Fenster/keine Schaltfläche vorhanden ist. Beim Ändern der Seite wird auch 1 zurückgegeben. Dies ist keine Bestätigung der Serververarbeitung.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Button SwitchPage schaltet die Seite lokal um. Die Activate-Taste löst eine Gump-Reaktion aus; Normalerweise schließt sich das Fenster. Im Gegensatz zu SendGumpSelect erfordert dieser Befehl ein vorhandenes ButtonID im Kontrollbaum.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Aktiviert eine vorhandene Server-Gump-Schaltfläche durch strikten Fensterindex und genaues ButtonID.

Eingetragene Formulare:
```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

Getestetes Fragment C#:
```csharp
case "numgumpbutton": return (bridge is IApiGumpAccess buttons
                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ActivateGumpButton

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Button SwitchPage schaltet die Seite lokal um. Die Activate-Taste löst eine Gump-Reaktion aus; Normalerweise schließt sich das Fenster. Im Gegensatz zu SendGumpSelect erfordert dieser Befehl ein vorhandenes ButtonID im Kontrollbaum.

Getestetes Fragment C#:
```csharp
public int ActivateGumpButton(int gumpId, int buttonId)
            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ActivateGumpButton`.

Integer (Boolean) – 1, wenn das Fenster und die Schaltfläche gefunden werden und die lokale Aktion ausgeführt wird; 0, wenn kein Fenster/keine Schaltfläche vorhanden ist. Beim Ändern der Seite wird auch 1 zurückgegeben. Dies ist keine Bestätigung der Serververarbeitung.


## Beispiele

### Drücken Sie eine bekannte Taste

```vb
# Drücken Sie eine bekannte Taste
#
# Aktiviert eine vorhandene Server-Gump-Schaltfläche durch strikten Fensterindex und genaues ButtonID.
#
# Integer (Boolean) – 1, wenn das Fenster und die Schaltfläche gefunden werden und die lokale Aktion ausgeführt wird; 0 wenn nicht
# Fenster/Schaltflächen. Beim Ändern der Seite wird auch 1 zurückgegeben. Dies ist keine Bestätigung der Serververarbeitung.

SUB Main()
    # 0 ist der Fensterindex, 77 ist ein Beispiel für ButtonID aus dem Inspektor. Für Ihr Formular benötigen Sie das echte ID.

    VAR ok = UO.NumGumpButton(0, 77)
    IF ok = 0 THEN
        UO.Print('Button not found')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 ist der Fensterindex, 77 ist ein Beispiel für ButtonID aus dem Inspektor. Für Ihr Formular benötigen Sie das echte ID.

### Überprüfen Sie zunächst den Fenstertyp

```vb
# Überprüfen Sie zunächst den Fenstertyp
#
# Aktiviert eine vorhandene Server-Gump-Schaltfläche durch strikten Fensterindex und genaues ButtonID.
#
# Integer (Boolean) – 1, wenn das Fenster und die Schaltfläche gefunden werden und die lokale Aktion ausgeführt wird; 0 wenn nicht
# Fenster/Schaltflächen. Beim Ändern der Seite wird auch 1 zurückgegeben. Dies ist keine Bestätigung der Serververarbeitung.

SUB Main()
    # 0x12345678 – erwartet GumpID, 100 – ButtonID. Diese beiden Zahlen gehören zu unterschiedlichen Räumen
    # ID.

    IF UO.GetGumpID(0) = 0x12345678 THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x12345678 – erwartet GumpID, 100 – ButtonID. Diese beiden Zahlen gehören zu unterschiedlichen Räumen ID.

### Ändern Sie das Kontrollkästchen vor einer Schaltfläche

```vb
# Ändern Sie das Kontrollkästchen vor einer Schaltfläche
#
# Aktiviert eine vorhandene Server-Gump-Schaltfläche durch strikten Fensterindex und genaues ButtonID.
#
# Integer (Boolean) – 1, wenn das Fenster und die Schaltfläche gefunden werden und die lokale Aktion ausgeführt wird; 0 wenn nicht
# Fenster/Schaltflächen. Beim Ändern der Seite wird auch 1 zurückgegeben. Dies ist keine Bestätigung der Serververarbeitung.

SUB Main()
    # 33 – Kontrollkästchen ID, 1 – aktivieren, 100 – Schaltfläche ID. Der Flaggenstaat wird nur für in die Antwort einbezogen
    # Tasten Activate.

    IF UO.NumGumpCheckBox(0, 33, 1) THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 33 – Kontrollkästchen ID, 1 – aktivieren, 100 – Schaltfläche ID. Der Kontrollkästchenstatus wird nur für die Schaltfläche Activate in die Antwort einbezogen.

---

[ru](API-UO-NumGumpButton) · [en](API-UO-NumGumpButton-en) · [uk](API-UO-NumGumpButton-uk) · [de](API-UO-NumGumpButton-de) · [fr](API-UO-NumGumpButton-fr) · [it](API-UO-NumGumpButton-it) · [es](API-UO-NumGumpButton-es) · [zh-tw](API-UO-NumGumpButton-zh-tw) · [ja](API-UO-NumGumpButton-ja) · [ko](API-UO-NumGumpButton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
