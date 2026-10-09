# UO.GetRace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Rasse des Charakters aus dem Clientmodell.

## Genaue Syntax

```text
UO.GetRace() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer - 1=human, 2=elf, 3=gargoyle entsprechend dem Client-Modell. 0 bedeutet, dass kein Zeichen geladen ist. Dies ist nicht body/graphic und nicht serial.

## Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. RegisterCharacterGetterAliases

Liest die Rasse des Charakters aus dem Clientmodell. Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern. Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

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

AddInteger(() => bridge.Race, "Race", "GetRace");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `RegisterCharacterGetterAliases`.

#### 2. Invoke

Liest die Rasse des Charakters aus dem Clientmodell. Integer - 1=human, 2=elf, 3=gargoyle entsprechend dem Client-Modell. 0 bedeutet, dass kein Zeichen geladen ist. Dies ist nicht body/graphic und nicht serial.

```csharp
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Invoke`.

Ergebnis des externen Befehls: Integer - 1=human, 2=elf, 3=gargoyle entsprechend dem Client-Modell. 0 bedeutet, dass kein Zeichen geladen ist. Dies ist nicht body/graphic und nicht serial.


## Beispiele

### Zeigt den aktuellen Wert Ihres Charakters an

```vb
# Zeigt den aktuellen Wert Ihres Charakters an
#
# Liest die Rasse des Charakters aus dem Clientmodell.
#
# Integer - 1=human, 2=elf, 3=gargoyle entsprechend dem Client-Modell. 0 bedeutet, dass kein
# Zeichen geladen ist. Dies ist nicht body/graphic und nicht serial.

SUB Main()
    # Der Aufruf ohne Argumente bezieht sich auf self. Die Rasse des Charakters wird in value
    # gespeichert.
    # STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

    # Der Aufruf ohne Argumente bezieht sich auf self. Die Rasse des Charakters wird in value gespeichert.
    VAR value = UO.GetRace()
    UO.Print('GetRace: ' + STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die Rasse des Charakters wird in value gespeichert.
- STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

### Nutzen Sie den Wert bei der Anwendungsvalidierung

```vb
# Nutzen Sie den Wert bei der Anwendungsvalidierung
#
# Liest die Rasse des Charakters aus dem Clientmodell.
#
# Integer - 1=human, 2=elf, 3=gargoyle entsprechend dem Client-Modell. 0 bedeutet, dass kein
# Zeichen geladen ist. Dies ist nicht body/graphic und nicht serial.

SUB Main()
    # Der Wert wird einmal ohne Argumente gelesen. Die Rasse des Charakters wird in der angezeigten
    # Berechnung oder Bedingung verwendet.
    # Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen
    # Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und
    # Einschränkungen.

    # Der Wert wird einmal ohne Argumente gelesen. Die Rasse des Charakters wird in der angezeigten Berechnung oder Bedingung verwendet.
    VAR value = UO.GetRace()
    IF value = 3 THEN
        UO.Print('Player race is gargoyle')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Wert wird einmal ohne Argumente gelesen. Die Rasse des Charakters wird in der angezeigten Berechnung oder Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

### Sehen Sie die Veränderung in einer Sekunde

```vb
# Sehen Sie die Veränderung in einer Sekunde
#
# Liest die Rasse des Charakters aus dem Clientmodell.
#
# Integer - 1=human, 2=elf, 3=gargoyle entsprechend dem Client-Modell. 0 bedeutet, dass kein
# Zeichen geladen ist. Dies ist nicht body/graphic und nicht serial.

SUB Main()
    # Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in
    # Millisekunden zwischen Snapshots an.
    # Änderung im Vergleich: Charakterrasse. Ein Beispiel ändert nichts auf der Welt und wartet
    # nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

    # Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in Millisekunden zwischen Snapshots an.
    VAR before = UO.GetRace()
    WAIT(1000)
    VAR after = UO.GetRace()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in Millisekunden zwischen Snapshots an.
- Änderung im Vergleich: Charakterrasse. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

---

[ru](API-UO-GetRace) · [en](API-UO-GetRace-en) · [uk](API-UO-GetRace-uk) · [de](API-UO-GetRace-de) · [fr](API-UO-GetRace-fr) · [it](API-UO-GetRace-it) · [es](API-UO-GetRace-es) · [zh-tw](API-UO-GetRace-zh-tw) · [ja](API-UO-GetRace-ja) · [ko](API-UO-GetRace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
