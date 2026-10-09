# UO.LineCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Anzahl der übereinstimmenden Zeilen aus der letzten Suche.

## Genaue Syntax

```text
UO.LineCount() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer ist die Anzahl der übereinstimmenden Datensätze im zuletzt überprüften Bereich. 0, wenn es keine Übereinstimmungen gibt; mit newestOnly=TRUE nicht mehr als 1. Dabei handelt es sich nicht um die Anzahl der Zeilen im gesamten Protokoll, noch um die Anzahl des Vorkommens einer Teilzeichenfolge in einer Nachricht, noch um die Position des gefundenen Textes.

## Verhalten

- Die Suche berücksichtigt Limit, Zeit, serial, hue und Einzelargument SetJournalLine. Direct Journal/GetJournal berechnet den Zähler nicht neu. Durch die Reinigung wird es zurückgesetzt. Der Zähler gehört zur Bridge des aktuellen Skripts.
- Primärverzeichnis: 

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest die Anzahl der übereinstimmenden Zeilen aus der letzten Suche.

Eingetragene Formulare:
```text
UO.LineCount() -> Any
```

Die Suche berücksichtigt Limit, Zeit, serial, hue und Einzelargument SetJournalLine. Direct Journal/GetJournal berechnet den Zähler nicht neu. Durch die Reinigung wird es zurückgesetzt. Der Zähler gehört zur Bridge des aktuellen Skripts.

Getestetes Fragment C#:
```csharp
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. JournalMatchCount

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int JournalMatchCount() => _journalMatchCount;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `JournalMatchCount`.

Integer ist die Anzahl der übereinstimmenden Datensätze im zuletzt überprüften Bereich. 0, wenn es keine Übereinstimmungen gibt; mit newestOnly=TRUE nicht mehr als 1. Dabei handelt es sich nicht um die Anzahl der Zeilen im gesamten Protokoll, noch um die Anzahl des Vorkommens einer Teilzeichenfolge in einer Nachricht, noch um die Position des gefundenen Textes.


## Beispiele

### Alle Spiele

```vb
# Alle Spiele
#
# Liest die Anzahl der übereinstimmenden Zeilen aus der letzten Suche.
#
# Integer ist die Anzahl der übereinstimmenden Datensätze im zuletzt überprüften Bereich. 0 in Abwesenheit
# Zufälle; mit newestOnly=TRUE nicht mehr als 1. Dies ist nicht die Anzahl der Zeilen des gesamten Protokolls, nicht die Anzahl
# Vorkommen des Teilstrings in einer Nachricht und nicht die Position des gefundenen Textes.

SUB Main()
    # Unbegrenzt suchen und registrieren. Es werden die Zeilen gezählt, nicht die Anzahl der ore innerhalb der Zeile.
    # result - Position plus 1; matches – separate Menge.

    VAR result = UO.InJournal('ore', -1)
    VAR matches = UO.LineCount()
    UO.Print(STR(matches))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Unbegrenzt suchen und registrieren. Es werden die Zeilen gezählt, nicht die Anzahl der ore innerhalb der Zeile.
- result - Position plus 1; matches – separate Menge.

### Übereinstimmungen zwischen den letzten zehn Zeilen

```vb
# Übereinstimmungen zwischen den letzten zehn Zeilen
#
# Liest die Anzahl der übereinstimmenden Zeilen aus der letzten Suche.
#
# Integer ist die Anzahl der übereinstimmenden Datensätze im zuletzt überprüften Bereich. 0 in Abwesenheit
# Zufälle; mit newestOnly=TRUE nicht mehr als 1. Dies ist nicht die Anzahl der Zeilen des gesamten Protokolls, nicht die Anzahl
# Vorkommen des Teilstrings in einer Nachricht und nicht die Position des gefundenen Textes.

SUB Main()
    # 10 – maximale Anzahl der zu prüfenden Zeilen; Fall berücksichtigt wird.
    # Die Nummer kann von 0 bis 10 reichen, auch wenn es noch viele weitere ältere Übereinstimmungen gibt.

    VAR result = UO.InJournal('ore', 10)
    UO.Print(STR(UO.LineCount()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 10 – maximale Anzahl der zu prüfenden Zeilen; Fall berücksichtigt wird.
- Die Nummer kann von 0 bis 10 reichen, auch wenn es noch viele weitere ältere Übereinstimmungen gibt.

### Suche nach frühem Ende

```vb
# Suche nach frühem Ende
#
# Liest die Anzahl der übereinstimmenden Zeilen aus der letzten Suche.
#
# Integer ist die Anzahl der übereinstimmenden Datensätze im zuletzt überprüften Bereich. 0 in Abwesenheit
# Zufälle; mit newestOnly=TRUE nicht mehr als 1. Dies ist nicht die Anzahl der Zeilen des gesamten Protokolls, nicht die Anzahl
# Vorkommen des Teilstrings in einer Nachricht und nicht die Position des gefundenen Textes.

SUB Main()
    # serial/color=-1, Zeit=0/0 – Filter sind deaktiviert. TRUE stoppt die Suche beim ersten passenden
    # Linie.
    # checkedMatches ist gleich 0 oder 1 und gibt nicht die Gesamtzahl der Übereinstimmungen im gesamten Protokoll an.

    VAR result = UO.InJournal('ore', -1, -1, 0, 0, TRUE, FALSE)
    VAR checkedMatches = UO.LineCount()
    UO.Print(STR(checkedMatches))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- serial/color=-1, Zeit=0/0 – Filter sind deaktiviert. TRUE stoppt die Suche bei der ersten passenden Zeile.
- checkedMatches ist gleich 0 oder 1 und gibt nicht die Gesamtzahl der Übereinstimmungen im gesamten Protokoll an.

---

[ru](API-UO-LineCount) · [en](API-UO-LineCount-en) · [uk](API-UO-LineCount-uk) · [de](API-UO-LineCount-de) · [fr](API-UO-LineCount-fr) · [it](API-UO-LineCount-it) · [es](API-UO-LineCount-es) · [zh-tw](API-UO-LineCount-zh-tw) · [ja](API-UO-LineCount-ja) · [ko](API-UO-LineCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
