# UO.GetSex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Geschlechts- und Rassencode aus dem Clientmodell.

## Genaue Syntax

```text
UO.GetSex() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – kompatibler Code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von Exists(self). Dies ist kein einfacher Boolean female.

## Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. RegisterCharacterGetterAliases

Liest den Geschlechts- und Rassencode aus dem Clientmodell. Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern. Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.Sex, "Sex", "GetSex");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `RegisterCharacterGetterAliases`.

#### 2. Invoke

Liest den Geschlechts- und Rassencode aus dem Clientmodell. Integer – kompatibler Code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von Exists(self). Dies ist kein einfacher Boolean female.

```csharp
public int Sex => Invoke(() => CurrentPlayer is { } player
            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Invoke`.

Zusammenfassung der externen Befehle: Integer – kompatibler Code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von Exists(self). Dies ist kein einfacher Boolean female.


## Beispiele

### Zeigt den aktuellen Wert Ihres Charakters an

```vb
# Zeigt den aktuellen Wert Ihres Charakters an
#
# Liest den Geschlechts- und Rassencode aus dem Clientmodell.
#
# Integer – kompatibler Code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von
# Exists(self). Dies ist kein einfacher Boolean female.

SUB Main()
    # Der Aufruf ohne Argumente bezieht sich auf self. Der Geschlechts- und Rassencode wird in value
    # gespeichert.
    # STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

    # Der Aufruf ohne Argumente bezieht sich auf self. Der Geschlechts- und Rassencode wird in value gespeichert.
    VAR value = UO.GetSex()
    UO.Print('GetSex: ' + STR(value))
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
# male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von
# Exists(self). Dies ist kein einfacher Boolean female.

SUB Main()
    # Der Wert wird einmal ohne Argumente gelesen. Der Geschlechts- und Rassencode wird in der
    # Berechnung oder der angezeigten Bedingung verwendet.
    # Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen
    # Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und
    # Einschränkungen.

    # Der Wert wird einmal ohne Argumente gelesen. Der Geschlechts- und Rassencode wird in der Berechnung oder der angezeigten Bedingung verwendet.
    VAR value = UO.GetSex()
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
# male, 5=gargoyle female. Ohne Zeichen auch 0, prüfen Sie daher die Verfügbarkeit von
# Exists(self). Dies ist kein einfacher Boolean female.

SUB Main()
    # Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in
    # Millisekunden zwischen Snapshots an.
    # Veränderung wird verglichen: Geschlecht und Rassencode. Ein Beispiel ändert nichts auf der
    # Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

    # Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in Millisekunden zwischen Snapshots an.
    VAR before = UO.GetSex()
    WAIT(1000)
    VAR after = UO.GetSex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in Millisekunden zwischen Snapshots an.
- Veränderung wird verglichen: Geschlecht und Rassencode. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

---

[ru](API-UO-GetSex) · [en](API-UO-GetSex-en) · [uk](API-UO-GetSex-uk) · [de](API-UO-GetSex-de) · [fr](API-UO-GetSex-fr) · [it](API-UO-GetSex-it) · [es](API-UO-GetSex-es) · [zh-tw](API-UO-GetSex-zh-tw) · [ja](API-UO-GetSex-ja) · [ko](API-UO-GetSex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
