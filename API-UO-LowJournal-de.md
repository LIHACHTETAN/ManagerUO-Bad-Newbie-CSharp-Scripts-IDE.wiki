# UO.LowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt den minimal verfügbaren Protokollindex zurück.

## Genaue Syntax

```text
UO.LowJournal() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – 0 für ein nicht leeres Journal, -1 für ein leeres. In Basic ist der Index 0 die neueste Zeile, der maximale Index ist die älteste. Dies ist das Indexlimit, nicht die Anzahl der Übereinstimmungen.

## Verhalten

- Neue Nachrichten und Aufräumarbeiten verändern die Grenzen. Die Reihenfolge hier ist Journal(0) vom neuen zum alten Datensatz.
- Primärverzeichnis: 

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Gibt den minimal verfügbaren Protokollindex zurück.

Eingetragene Formulare:
```text
UO.LowJournal() -> Any
```

Neue Nachrichten und Aufräumarbeiten verändern die Grenzen. Die Reihenfolge hier ist Journal(0) vom neuen Datensatz zum alten.

Getestetes Fragment C#:
```csharp
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. JournalEntryCount

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `JournalEntryCount`.

Integer – 0 für ein nicht leeres Journal, -1 für ein leeres. In Basic ist der Index 0 die neueste Zeile, der maximale Index ist die älteste. Dies ist das Indexlimit, nicht die Anzahl der Übereinstimmungen.


## Beispiele

### Suchen Sie nach Einträgen

```vb
# Suchen Sie nach Einträgen
#
# Gibt den minimal verfügbaren Protokollindex zurück.
#
# Integer – 0 für ein nicht leeres Journal, -1 für ein leeres. In Basic ist der Index 0 die neueste Zeile,
# maximaler Index - ältester. Dies ist das Indexlimit, nicht die Anzahl der Übereinstimmungen.

SUB Main()
    # Eine negative Grenze bedeutet einen leeren Puffer.
    # Wenn der Puffer nicht leer ist, liest Journal(0) einen neuen Eintrag.

    IF UO.LowJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.Print(text)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine negative Grenze bedeutet einen leeren Puffer.
- Wenn der Puffer nicht leer ist, liest Journal(0) einen neuen Eintrag.

### Anzahl der verfügbaren Zeilen

```vb
# Anzahl der verfügbaren Zeilen
#
# Gibt den minimal verfügbaren Protokollindex zurück.
#
# Integer – 0 für ein nicht leeres Journal, -1 für ein leeres. In Basic ist der Index 0 die neueste Zeile,
# maximaler Index - ältester. Dies ist das Indexlimit, nicht die Anzahl der Übereinstimmungen.

SUB Main()
    # HighJournal=-1, wenn das Journal leer ist, also total=0. LowJournal beschreibt die Untergrenze, nicht
    # Anzahl der Zeilen.
    # Dies ist die Gesamtzahl der lokal gespeicherten Zeilen; LineCount bezieht sich auf die letzte Suche.

    VAR total = UO.HighJournal() + 1
    UO.Print('Rows: ' + STR(total))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- HighJournal=-1, wenn das Journal leer ist, also total=0. LowJournal beschreibt die Untergrenze, nicht die Anzahl der Zeilen.
- Dies ist die Gesamtzahl der lokal gespeicherten Zeilen; LineCount bezieht sich auf die letzte Suche.

### Zeile am Rand lesen

```vb
# Zeile am Rand lesen
#
# Gibt den minimal verfügbaren Protokollindex zurück.
#
# Integer – 0 für ein nicht leeres Journal, -1 für ein leeres. In Basic ist der Index 0 die neueste Zeile,
# maximaler Index - ältester. Dies ist das Indexlimit, nicht die Anzahl der Übereinstimmungen.

SUB Main()
    # index wird direkt an Journal übertragen, ohne dass eins abgezogen wird.
    # Der Index kann sich mit eingehenden Nachrichten verschieben; Der Puffer wird zwischen Aufrufen nicht eingefroren.

    VAR index = UO.LowJournal()
    IF index >= 0 THEN
        VAR text = UO.Journal(index)
        UO.Print(text)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- index wird direkt an Journal übertragen, ohne dass eins abgezogen wird.
- Der Index kann sich mit eingehenden Nachrichten verschieben; Der Puffer wird zwischen Aufrufen nicht eingefroren.

---

[ru](API-UO-LowJournal) · [en](API-UO-LowJournal-en) · [uk](API-UO-LowJournal-uk) · [de](API-UO-LowJournal-de) · [fr](API-UO-LowJournal-fr) · [it](API-UO-LowJournal-it) · [es](API-UO-LowJournal-es) · [zh-tw](API-UO-LowJournal-zh-tw) · [ja](API-UO-LowJournal-ja) · [ko](API-UO-LowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
