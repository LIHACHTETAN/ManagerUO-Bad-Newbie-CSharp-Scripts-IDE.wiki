# UO.Sex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Geschlechts- und Rassencode aus dem Clientmodell.

## Genaue Syntax

```text
UO.Sex() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – kompatibler Code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von Exists(self). Dies ist kein einfacher Boolean female.

## Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest den Geschlechts- und Rassencode aus dem Clientmodell.

Eingetragene Formulare:
```text
UO.Sex() -> Any
```

Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.

Getestetes Fragment C#:
```csharp
case "sex": return new InjectionValue(bridge.Sex);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Integer – kompatibler Code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von Exists(self). Dies ist kein einfacher Boolean female.


## Beispiele

### Zeigt den aktuellen Wert Ihres Charakters an

```vb
# Zeigt den aktuellen Wert Ihres Charakters an
#
# Liest den Geschlechts- und Rassencode aus dem Clientmodell.
#
# Integer – kompatibler Code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von Exists(self).
# Dies ist kein einfaches Boolean female.

SUB Main()
    # Der Aufruf ohne Argumente bezieht sich auf self. Der Geschlechts- und Rassencode wird in value gespeichert.
    # STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

    VAR value = UO.Sex()
    UO.Print('Sex: ' + STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Aufruf ohne Argumente bezieht sich auf self. Der Geschlechts- und Rassencode wird in value gespeichert.
- STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

### Nutzen Sie den Wert bei der Anwendungsvalidierung

```vb
# Nutzen Sie den Wert bei der Anwendungsvalidierung
#
# Liest den Geschlechts- und Rassencode aus dem Clientmodell.
#
# Integer – kompatibler Code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von Exists(self).
# Dies ist kein einfaches Boolean female.

SUB Main()
    # Der Wert wird einmal ohne Argumente gelesen. In der angezeigten Berechnung wurden Geschlecht und Rassencode verwendet
    # oder Zustand.
    # Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert Server
    # Einheiten und Einschränkungen wie oben beschrieben.

    VAR value = UO.Sex()
    IF value = 4 OR value = 5 THEN
        UO.Print('Gargoyle sex/race code')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Wert wird einmal ohne Argumente gelesen. Der Geschlechts- und Rassencode wird in der Berechnung oder der angezeigten Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

### Sehen Sie die Veränderung in einer Sekunde

```vb
# Sehen Sie die Veränderung in einer Sekunde
#
# Liest den Geschlechts- und Rassencode aus dem Clientmodell.
#
# Integer – kompatibler Code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von Exists(self).
# Dies ist kein einfaches Boolean female.

SUB Main()
    # Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in Millisekunden an
    # zwischen Bildern.
    # Veränderung wird verglichen: Geschlecht und Rassencode. Ein Beispiel ändert nichts auf der Welt und wartet nicht
    # unendlich. Ereignisse innerhalb dieser Sekunde können übersehen werden.

    VAR before = UO.Sex()
    WAIT(1000)
    VAR after = UO.Sex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in Millisekunden zwischen Snapshots an.
- Veränderung wird verglichen: Geschlecht und Rassencode. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

---

[ru](API-UO-Sex) · [en](API-UO-Sex-en) · [uk](API-UO-Sex-uk) · [de](API-UO-Sex-de) · [fr](API-UO-Sex-fr) · [it](API-UO-Sex-it) · [es](API-UO-Sex-es) · [zh-tw](API-UO-Sex-zh-tw) · [ja](API-UO-Sex-ja) · [ko](API-UO-Sex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
