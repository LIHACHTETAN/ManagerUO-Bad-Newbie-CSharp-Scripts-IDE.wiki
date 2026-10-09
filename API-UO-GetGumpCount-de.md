# UO.GetGumpCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Kurzfassung GetGumpsCount: Anzahl der aktiven Server-Gumps.

## Genaue Syntax

```text
UO.GetGumpCount() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer >= 0 – die Anzahl der Fenster, nicht der Index des letzten Fensters. 0 – die Liste ist leer.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetGumpCount

Kurzfassung GetGumpsCount: Anzahl der aktiven Server-Gumps. Zu diesem Zeitpunkt werden `GetGumpCount` aufgerufen. Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

```csharp
public int GetGumpCount() => bridge.GetGumpCount();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetGumpCount`.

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
# Kurzfassung GetGumpsCount: Anzahl der aktiven Server-Gumps.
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
# Kurzfassung GetGumpsCount: Anzahl der aktiven Server-Gumps.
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
# Kurzfassung GetGumpsCount: Anzahl der aktiven Server-Gumps.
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

[ru](API-UO-GetGumpCount) · [en](API-UO-GetGumpCount-en) · [uk](API-UO-GetGumpCount-uk) · [de](API-UO-GetGumpCount-de) · [fr](API-UO-GetGumpCount-fr) · [it](API-UO-GetGumpCount-it) · [es](API-UO-GetGumpCount-es) · [zh-tw](API-UO-GetGumpCount-zh-tw) · [ja](API-UO-GetGumpCount-ja) · [ko](API-UO-GetGumpCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
