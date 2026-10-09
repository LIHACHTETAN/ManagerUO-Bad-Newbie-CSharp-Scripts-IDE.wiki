# UO.GetGumpsCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt die Anzahl der aktiven Server-Gumps zurück.

## Genaue Syntax

```text
UO.GetGumpsCount() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer >= 0 – die Anzahl der Fenster, nicht der Index des letzten Fensters. 0 – die Liste ist leer.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Gibt die Anzahl der aktiven Server-Gumps zurück. Zu diesem Zeitpunkt werden `GetGumpCount` aufgerufen. Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

```csharp
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetGumpCount

Die `GetGumpCount`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGumpCount`.

Ergebnis des externen Befehls: Integer >= 0 – die Anzahl der Fenster, nicht der Index des letzten Fensters. 0 – die Liste ist leer.


## Beispiele

### Suchen Sie nach Fenstern

```vb
# Suchen Sie nach Fenstern
#
# Gibt die Anzahl der aktiven Server-Gumps zurück.
#
# Integer >= 0 – die Anzahl der Fenster, nicht der Index des letzten Fensters. 0 – die Liste ist
# leer.

SUB Main()
    # Es gibt keine Argumente. count=0 bedeutet, dass in der aktuellen Liste keine Serverfenster
    # vorhanden sind.

    # Es gibt keine Argumente. count=0 bedeutet, dass in der aktuellen Liste keine Serverfenster vorhanden sind.
    VAR count = UO.GetGumpsCount()
    IF count = 0 THEN
        UO.Print('No server gumps')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente. count=0 bedeutet, dass in der aktuellen Liste keine Serverfenster vorhanden sind.

### Liste ID

```vb
# Liste ID
#
# Gibt die Anzahl der aktiven Server-Gumps zurück.
#
# Integer >= 0 – die Anzahl der Fenster, nicht der Index des letzten Fensters. 0 – die Liste ist
# leer.

SUB Main()
    # i ist ein Index mit 0. Das resultierende ID identifiziert Fenstertypen, nicht Positionen in
    # der Liste.
    # Wenn sich die Fenster während des Spaziergangs ändern, muss die Liste erneut gelesen werden;
    # count blockiert die Schnittstelle nicht.

    # i ist ein Index mit 0. Das resultierende ID identifiziert Fenstertypen, nicht Positionen in der Liste.
    VAR count = UO.GetGumpsCount()
    VAR i = 0
    WHILE i < count
        UO.Print(Hex(UO.GetGumpID(i)))
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- i ist ein Index mit 0. Das resultierende ID identifiziert Fenstertypen, nicht Positionen in der Liste.
- Wenn sich die Fenster während des Spaziergangs ändern, muss die Liste erneut gelesen werden; count blockiert die Schnittstelle nicht.

### Lesen Sie das letzte Element der Liste

```vb
# Lesen Sie das letzte Element der Liste
#
# Gibt die Anzahl der aktiven Server-Gumps zurück.
#
# Integer >= 0 – die Anzahl der Fenster, nicht der Index des letzten Fensters. 0 – die Liste ist
# leer.

SUB Main()
    # count-1 ist der letzte Index der aktuellen Liste, keine Garantie für das neueste Fenster. info
    # ist leer, wenn das Fenster vor dem Lesen verschwunden ist.

    # count-1 ist der letzte Index der aktuellen Liste, keine Garantie für das neueste Fenster. info ist leer, wenn das Fenster vor dem Lesen verschwunden ist.
    VAR count = UO.GetGumpsCount()
    IF count > 0 THEN
        VAR info = UO.GetGumpInfo(count - 1)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- count-1 ist der letzte Index der aktuellen Liste, keine Garantie für das neueste Fenster. info ist leer, wenn das Fenster vor dem Lesen verschwunden ist.

---

[ru](API-UO-GetGumpsCount) · [en](API-UO-GetGumpsCount-en) · [uk](API-UO-GetGumpsCount-uk) · [de](API-UO-GetGumpsCount-de) · [fr](API-UO-GetGumpsCount-fr) · [it](API-UO-GetGumpsCount-it) · [es](API-UO-GetGumpsCount-es) · [zh-tw](API-UO-GetGumpsCount-zh-tw) · [ja](API-UO-GetGumpsCount-ja) · [ko](API-UO-GetGumpsCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
