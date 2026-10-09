# UO.WorldNum

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die aktuelle Kartennummer vom Client-Modell.

## Genaue Syntax

```text
UO.WorldNum() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – Index der aktuellen Karte des Kunden, normalerweise 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Der Benutzerserver verwendet möglicherweise einen anderen Kartensatz. 0 ist eine vollwertige Karte, kein Anzeichen für einen Fehler.

## Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest die aktuelle Kartennummer vom Client-Modell.

Eingetragene Formulare:
```text
UO.WorldNum() -> Any
```

Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.

Getestetes Fragment C#:
```csharp
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Integer – Index der aktuellen Karte des Kunden, normalerweise 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Der Benutzerserver verwendet möglicherweise einen anderen Kartensatz. 0 ist eine vollwertige Karte, kein Anzeichen für einen Fehler.


## Beispiele

### Zeigt den aktuellen Wert Ihres Charakters an

```vb
# Zeigt den aktuellen Wert Ihres Charakters an
#
# Liest die aktuelle Kartennummer vom Client-Modell.
#
# Integer – Index der aktuellen Karte des Kunden, normalerweise 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. Der Benutzerserver verwendet möglicherweise einen anderen Kartensatz. 0 —
# Eine vollständige Karte, kein Anzeichen eines Fehlers.

SUB Main()
    # Der Aufruf ohne Argumente bezieht sich auf self. Die aktuelle Kartennummer wird in value gespeichert.
    # STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

    VAR value = UO.WorldNum()
    UO.Print('WorldNum: ' + STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die aktuelle Kartennummer wird in value gespeichert.
- STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

### Nutzen Sie den Wert bei der Anwendungsvalidierung

```vb
# Nutzen Sie den Wert bei der Anwendungsvalidierung
#
# Liest die aktuelle Kartennummer vom Client-Modell.
#
# Integer – Index der aktuellen Karte des Kunden, normalerweise 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. Der Benutzerserver verwendet möglicherweise einen anderen Kartensatz. 0 —
# Eine vollständige Karte, kein Anzeichen eines Fehlers.

SUB Main()
    # Der Wert wird einmal ohne Argumente gelesen. In der Abbildung wird die aktuelle Kartennummer verwendet
    # Berechnung oder Bedingung.
    # Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert Server
    # Einheiten und Einschränkungen wie oben beschrieben.

    VAR value = UO.WorldNum()
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value)
    UO.Print('Land record length: ' + STR(GetArrayLength(land)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Wert wird einmal ohne Argumente gelesen. Die aktuelle Kartennummer wird in der angezeigten Berechnung bzw. Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

### Sehen Sie die Veränderung in einer Sekunde

```vb
# Sehen Sie die Veränderung in einer Sekunde
#
# Liest die aktuelle Kartennummer vom Client-Modell.
#
# Integer – Index der aktuellen Karte des Kunden, normalerweise 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. Der Benutzerserver verwendet möglicherweise einen anderen Kartensatz. 0 —
# Eine vollständige Karte, kein Anzeichen eines Fehlers.

SUB Main()
    # Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in Millisekunden an
    # zwischen Bildern.
    # Die verglichene Änderung ist die Nummer der aktuellen Karte. Ein Beispiel ändert nichts auf der Welt und wartet nicht
    # unendlich. Ereignisse innerhalb dieser Sekunde können übersehen werden.

    VAR before = UO.WorldNum()
    WAIT(1000)
    VAR after = UO.WorldNum()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in Millisekunden zwischen Snapshots an.
- Die verglichene Änderung ist die Nummer der aktuellen Karte. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

---

[ru](API-UO-WorldNum) · [en](API-UO-WorldNum-en) · [uk](API-UO-WorldNum-uk) · [de](API-UO-WorldNum-de) · [fr](API-UO-WorldNum-fr) · [it](API-UO-WorldNum-it) · [es](API-UO-WorldNum-es) · [zh-tw](API-UO-WorldNum-zh-tw) · [ja](API-UO-WorldNum-ja) · [ko](API-UO-WorldNum-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
