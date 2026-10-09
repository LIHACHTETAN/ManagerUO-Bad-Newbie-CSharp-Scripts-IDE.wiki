# UO.IsGumpCanBeClosed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft, ob das lokale Schließen des Server-Gumps mit der rechten Maustaste zulässig ist.

## Genaue Syntax

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

## Parameter

- `GumpIndex` — Obligatorisch Integer ist der Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Bitte überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie fortfahren.

## Rückgabewert

Integer – 1, wenn das Fenster vorhanden und CanCloseWithRightClick aktiviert ist; sonst 0. Dies ist nicht auf das Schließen oder das Vorhandensein der Cancel-Taste zurückzuführen.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- NoClose verbietet CloseSimpleGump; Die Möglichkeit, ButtonID an den Server zu senden, ist eine separate Aktion.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft, ob das lokale Schließen des Server-Gumps mit der rechten Maustaste zulässig ist.

Eingetragene Formulare:
```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

Getestetes Fragment C#:
```csharp
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. IsGumpCanBeClosed

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

NoClose verbietet CloseSimpleGump; Die Möglichkeit, ButtonID an den Server zu senden, ist eine separate Aktion.

Getestetes Fragment C#:
```csharp
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsGumpCanBeClosed`.

Integer – 1, wenn das Fenster vorhanden und CanCloseWithRightClick aktiviert ist; sonst 0. Dies ist nicht auf das Schließen oder das Vorhandensein der Cancel-Taste zurückzuführen.


## Beispiele

### Bedingter Abschluss

```vb
# Bedingter Abschluss
#
# Überprüft, ob das lokale Schließen des Server-Gumps mit der rechten Maustaste zulässig ist.
#
# Integer – 1, wenn das Fenster vorhanden und CanCloseWithRightClick aktiviert ist; sonst 0. Das ist nicht das Ergebnis
# Schließen und Fehlen der Cancel-Taste.

SUB Main()
    # 0 – Fensterindex. Verifizierung und Abschluss sind unterschiedliche Herausforderungen; Der Index kann sich zwischen ihnen ändern.

    IF UO.IsGumpCanBeClosed(0) THEN
        UO.CloseSimpleGump(0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 – Fensterindex. Verifizierung und Abschluss sind unterschiedliche Herausforderungen; Der Index kann sich zwischen ihnen ändern.

### Schließverbot anzeigen

```vb
# Schließverbot anzeigen
#
# Überprüft, ob das lokale Schließen des Server-Gumps mit der rechten Maustaste zulässig ist.
#
# Integer – 1, wenn das Fenster vorhanden und CanCloseWithRightClick aktiviert ist; sonst 0. Das ist nicht das Ergebnis
# Schließen und Fehlen der Cancel-Taste.

SUB Main()
    # closable=0 für ein vorhandenes Fenster bedeutet, dass das Schließen verboten ist, nicht das Fehlen eines Fensters.

    IF UO.GetGumpsCount() > 0 THEN
        VAR closable = UO.IsGumpCanBeClosed(0)
        UO.Print(STR(closable))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- closable=0 für ein vorhandenes Fenster bedeutet, dass das Schließen verboten ist, nicht das Fehlen eines Fensters.

### Ungültiger Index

```vb
# Ungültiger Index
#
# Überprüft, ob das lokale Schließen des Server-Gumps mit der rechten Maustaste zulässig ist.
#
# Integer – 1, wenn das Fenster vorhanden und CanCloseWithRightClick aktiviert ist; sonst 0. Das ist nicht das Ergebnis
# Schließen und Fehlen der Cancel-Taste.

SUB Main()
    # -1 ist für diesen Indexbefehl ungültig und ergibt 0; Dies ist nicht die letzte Fensterauswahl.

    VAR result = UO.IsGumpCanBeClosed(-1)
    UO.Print(STR(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- -1 ist für diesen Indexbefehl ungültig und ergibt 0; Dies ist nicht die letzte Fensterauswahl.

---

[ru](API-UO-IsGumpCanBeClosed) · [en](API-UO-IsGumpCanBeClosed-en) · [uk](API-UO-IsGumpCanBeClosed-uk) · [de](API-UO-IsGumpCanBeClosed-de) · [fr](API-UO-IsGumpCanBeClosed-fr) · [it](API-UO-IsGumpCanBeClosed-it) · [es](API-UO-IsGumpCanBeClosed-es) · [zh-tw](API-UO-IsGumpCanBeClosed-zh-tw) · [ja](API-UO-IsGumpCanBeClosed-ja) · [ko](API-UO-IsGumpCanBeClosed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
