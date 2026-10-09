# UO.IsGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft, ob mindestens ein aktiver Server-Gump vorhanden ist.

## Genaue Syntax

```text
UO.IsGump() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer — 1, wenn die Liste nicht leer ist; 0, falls leer. Dies ist ein Zeichen der Verfügbarkeit, nicht der Anzahl der Fenster.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft, ob mindestens ein aktiver Server-Gump vorhanden ist.

Eingetragene Formulare:
```text
UO.IsGump() -> Integer
```

Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

Getestetes Fragment C#:
```csharp
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetGumpCount

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

Getestetes Fragment C#:
```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGumpCount`.

Integer — 1, wenn die Liste nicht leer ist; 0, falls leer. Dies ist ein Zeichen der Verfügbarkeit, nicht der Anzahl der Fenster.


## Beispiele

### Bedingtes Lesen

```vb
# Bedingtes Lesen
#
# Überprüft, ob mindestens ein aktiver Server-Gump vorhanden ist.
#
# Integer — 1, wenn die Liste nicht leer ist; 0, falls leer. Dies ist ein Zeichen der Verfügbarkeit, nicht der Anzahl der Fenster.

SUB Main()
    # Es gibt keine Argumente. GetGumpInfo(0) liest das erste Element und gibt möglicherweise ein leeres Array zurück, wenn das Fenster
    # bereits geschlossen.

    IF UO.IsGump() THEN
        VAR info = UO.GetGumpInfo(0)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente. GetGumpInfo(0) liest das erste Element und gibt möglicherweise ein leeres Array zurück, wenn das Fenster bereits geschlossen wurde.

### Unterscheiden Sie zwischen Menge und Verfügbarkeit

```vb
# Unterscheiden Sie zwischen Menge und Verfügbarkeit
#
# Überprüft, ob mindestens ein aktiver Server-Gump vorhanden ist.
#
# Integer — 1, wenn die Liste nicht leer ist; 0, falls leer. Dies ist ein Zeichen der Verfügbarkeit, nicht der Anzahl der Fenster.

SUB Main()
    # Mit drei stabilen Fenstern present=1, count=3.

    VAR present = UO.IsGump()
    VAR count = UO.GetGumpsCount()
    UO.Print(STR(present) + '/' + STR(count))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Mit drei stabilen Fenstern present=1, count=3.

### Begrenzte Wartezeit

```vb
# Begrenzte Wartezeit
#
# Überprüft, ob mindestens ein aktiver Server-Gump vorhanden ist.
#
# Integer — 1, wenn die Liste nicht leer ist; 0, falls leer. Dies ist ein Zeichen der Verfügbarkeit, nicht der Anzahl der Fenster.

SUB Main()
    # Warten Sie nicht länger als etwa 3000 ms, überprüfen Sie alle 50 ms. Die endgültigen present-Shows
    # Zustand nach dem Warten.

    VAR started = Now()
    WHILE UO.IsGump() = 0 AND Now() - started < 3000
        WAIT(50)
    WEND
    VAR present = UO.IsGump()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Warten Sie nicht länger als etwa 3000 ms, überprüfen Sie alle 50 ms. Das abschließende present zeigt den Status nach dem Warten an.

---

[ru](API-UO-IsGump) · [en](API-UO-IsGump-en) · [uk](API-UO-IsGump-uk) · [de](API-UO-IsGump-de) · [fr](API-UO-IsGump-fr) · [it](API-UO-IsGump-it) · [es](API-UO-IsGump-es) · [zh-tw](API-UO-IsGump-zh-tw) · [ja](API-UO-IsGump-ja) · [ko](API-UO-IsGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
