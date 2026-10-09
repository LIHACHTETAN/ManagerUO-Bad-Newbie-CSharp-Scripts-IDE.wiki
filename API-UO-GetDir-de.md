# UO.GetDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Zeichenrichtung aus dem Clientmodell.

## Genaue Syntax

```text
UO.GetDir() -> Integer
UO.GetDir(id:Integer) -> Integer
UO.GetDir(id:String) -> Integer
```

## Parameter

- `id` — Optionales Objekt nur in den angegebenen Einzelparameterformen: serial-Nummer/hex-Zeichenfolge, "self", "lasttarget" oder Name AddObject. Dies ist nicht graphic/type. Ohne Argumente wird der eigene Charakter gelesen. Überprüfen Sie UO.Exists, bevor Sie ein anderes Objekt lesen. Ein unbekannter Name öffnet den Bereich nicht.

## Rückgabewert

Integer - mobile Richtung ohne Laufbit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Für den unbekannten mobile lautet die Rückgabe 0, was ebenfalls Norden bedeutet.

## Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetDir

Liest die Zeichenrichtung aus dem Clientmodell. Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern. Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

```csharp
public int GetDir() => GetDir("self");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetDir`.

#### 2. GetDir

Die `GetDir`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetDir(string id) => GetDir(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetDir`.

#### 3. GetDir

Die `GetDir`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetDir` aufgerufen.

```csharp
public int GetDir(int id) => bridge.GetDir(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetDir`.

#### 4. GetDir

Die `GetDir`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetDir`.

Ergebnis des externen Befehls: Integer - Richtung mobile ohne Laufbit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Für den unbekannten mobile lautet die Rückgabe 0, was ebenfalls Norden bedeutet.


## Beispiele

### Zeigt den aktuellen Wert Ihres Charakters an

```vb
# Zeigt den aktuellen Wert Ihres Charakters an
#
# Liest die Zeichenrichtung aus dem Clientmodell.
#
# Integer - mobile Richtung ohne Laufbit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Für den
# unbekannten mobile lautet die Rückgabe 0, was ebenfalls Norden bedeutet.

SUB Main()
    # Der Aufruf ohne Argumente bezieht sich auf self. Die Richtung des Charakters wird in value
    # gespeichert.
    # STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

    # Der Aufruf ohne Argumente bezieht sich auf self. Die Richtung des Charakters wird in value gespeichert.
    VAR value = UO.GetDir()
    UO.Print('GetDir: ' + STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die Richtung des Charakters wird in value gespeichert.
- STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

### Nutzen Sie den Wert bei der Anwendungsvalidierung

```vb
# Nutzen Sie den Wert bei der Anwendungsvalidierung
#
# Liest die Zeichenrichtung aus dem Clientmodell.
#
# Integer - mobile Richtung ohne Laufbit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Für den
# unbekannten mobile lautet die Rückgabe 0, was ebenfalls Norden bedeutet.

SUB Main()
    # Der Wert wird einmal ohne Argumente gelesen. Die Richtung des Zeichens wird in der angezeigten
    # Berechnung oder Bedingung verwendet.
    # Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen
    # Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und
    # Einschränkungen.

    # Der Wert wird einmal ohne Argumente gelesen. Die Richtung des Zeichens wird in der angezeigten Berechnung oder Bedingung verwendet.
    VAR value = UO.GetDir()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Wert wird einmal ohne Argumente gelesen. Die Richtung des Zeichens wird in der angezeigten Berechnung oder Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

### Eigenschaft des ausgewählten Objekts lesen

```vb
# Eigenschaft des ausgewählten Objekts lesen
#
# Liest die Zeichenrichtung aus dem Clientmodell.
#
# Integer - mobile Richtung ohne Laufbit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Für den
# unbekannten mobile lautet die Rückgabe 0, was ebenfalls Norden bedeutet.

SUB Main()
    # Das einzelne Argument wählt das Objekt lasttarget aus; Sein serial muss dem Client bekannt
    # sein. Graphic/type wird hier nicht übertragen.
    # Die Daten eines anderen Objekts können unbekannt sein, auch wenn Exists positiv ist. Für die
    # Koordinaten eines Gegenstands in einer Tasche wird die Position des Behälters ermittelt, nicht
    # der Weltpunkt.

    # Das einzelne Argument wählt das Objekt lasttarget aus; Sein serial muss dem Client bekannt sein. Graphic/type wird hier nicht übertragen.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetDir('lasttarget')
        UO.Print('Selected value: ' + STR(targetValue))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das einzelne Argument wählt das Objekt lasttarget aus; Sein serial muss dem Client bekannt sein. Graphic/type wird hier nicht übertragen.
- Die Daten eines anderen Objekts können unbekannt sein, auch wenn Exists positiv ist. Für die Koordinaten eines Gegenstands in einer Tasche wird die Position des Behälters ermittelt, nicht der Weltpunkt.

---

[ru](API-UO-GetDir) · [en](API-UO-GetDir-en) · [uk](API-UO-GetDir-uk) · [de](API-UO-GetDir-de) · [fr](API-UO-GetDir-fr) · [it](API-UO-GetDir-it) · [es](API-UO-GetDir-es) · [zh-tw](API-UO-GetDir-zh-tw) · [ja](API-UO-GetDir-ja) · [ko](API-UO-GetDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
