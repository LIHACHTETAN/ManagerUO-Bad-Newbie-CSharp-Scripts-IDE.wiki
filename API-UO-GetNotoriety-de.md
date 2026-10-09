# UO.GetNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Ruf des Charakters aus dem Clientmodell.

## Genaue Syntax

```text
UO.GetNotoriety() -> Integer
UO.GetNotoriety(ObjID:Any) -> Any
UO.GetNotoriety(id:Integer) -> Integer
UO.GetNotoriety(id:String) -> Integer
```

## Parameter

- `id` — Optionales Objekt nur in den angegebenen Einzelparameterformen: serial-Nummer/hex-Zeichenfolge, "self", "lasttarget" oder Name AddObject. Dies ist nicht graphic/type. Ohne Argumente wird der eigene Charakter gelesen. Überprüfen Sie UO.Exists, bevor Sie ein anderes Objekt lesen. Ein unbekannter Name öffnet den Bereich nicht.
- `ObjID` — Optionales Objekt nur in den angegebenen Einzelparameterformen: serial-Nummer/hex-Zeichenfolge, "self", "lasttarget" oder Name AddObject. Dies ist nicht graphic/type. Ohne Argumente wird der eigene Charakter gelesen. Überprüfen Sie UO.Exists, bevor Sie ein anderes Objekt lesen. Ein unbekannter Name öffnet den Bereich nicht.

## Rückgabewert

Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Dies ist ein Statuscode, nicht hue, karma oder fame. Unbekannter mobile ergibt 0.

## Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. RegisterCharacterGetterAliases

Liest den Ruf des Charakters aus dem Clientmodell. Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern. Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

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

AddInteger(() => bridge.GetNotoriety(bridge.Self), "Notoriety", "GetNotoriety");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `RegisterCharacterGetterAliases`.

#### 2. GetNotoriety

Die `GetNotoriety`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetNotoriety`.

#### 3. GetNotoriety

Die `GetNotoriety`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetNotoriety` aufgerufen.

```csharp
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetNotoriety`.

#### 4. ExecuteClientApiCompatibility

Die `ExecuteClientApiCompatibility`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetNotoriety` aufgerufen.

```csharp
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 5. GetNotoriety

Die `GetNotoriety`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetNotoriety`.

Ergebnis des externen Befehls: Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Dies ist ein Statuscode, nicht hue, karma oder fame. Unbekannter mobile ergibt 0.


## Beispiele

### Zeigt den aktuellen Wert Ihres Charakters an

```vb
# Zeigt den aktuellen Wert Ihres Charakters an
#
# Liest den Ruf des Charakters aus dem Clientmodell.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Dies ist ein Statuscode, nicht hue, karma oder fame. Unbekannter mobile ergibt
# 0.

SUB Main()
    # Der Aufruf ohne Argumente bezieht sich auf self. Der Ruf des Charakters wird in value
    # gespeichert.
    # STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

    # Der Aufruf ohne Argumente bezieht sich auf self. Der Ruf des Charakters wird in value gespeichert.
    VAR value = UO.GetNotoriety()
    UO.Print('GetNotoriety: ' + STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Aufruf ohne Argumente bezieht sich auf self. Der Ruf des Charakters wird in value gespeichert.
- STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

### Nutzen Sie den Wert bei der Anwendungsvalidierung

```vb
# Nutzen Sie den Wert bei der Anwendungsvalidierung
#
# Liest den Ruf des Charakters aus dem Clientmodell.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Dies ist ein Statuscode, nicht hue, karma oder fame. Unbekannter mobile ergibt
# 0.

SUB Main()
    # Der Wert wird einmal ohne Argumente gelesen. Der Ruf des Charakters wird in der Berechnung
    # oder der angezeigten Bedingung verwendet.
    # Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen
    # Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und
    # Einschränkungen.

    # Der Wert wird einmal ohne Argumente gelesen. Der Ruf des Charakters wird in der Berechnung oder der angezeigten Bedingung verwendet.
    VAR value = UO.GetNotoriety()
    IF value = 3 OR value = 4 THEN
        UO.Print('Gray or criminal notoriety')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Wert wird einmal ohne Argumente gelesen. Der Ruf des Charakters wird in der Berechnung oder der angezeigten Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

### Eigenschaft des ausgewählten Objekts lesen

```vb
# Eigenschaft des ausgewählten Objekts lesen
#
# Liest den Ruf des Charakters aus dem Clientmodell.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Dies ist ein Statuscode, nicht hue, karma oder fame. Unbekannter mobile ergibt
# 0.

SUB Main()
    # Das einzelne Argument wählt das Objekt lasttarget aus; Sein serial muss dem Client bekannt
    # sein. Graphic/type wird hier nicht übertragen.
    # Die Daten eines anderen Objekts können unbekannt sein, auch wenn Exists positiv ist. Für die
    # Koordinaten eines Gegenstands in einer Tasche wird die Position des Behälters ermittelt, nicht
    # der Weltpunkt.

    # Das einzelne Argument wählt das Objekt lasttarget aus; Sein serial muss dem Client bekannt sein. Graphic/type wird hier nicht übertragen.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetNotoriety('lasttarget')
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

[ru](API-UO-GetNotoriety) · [en](API-UO-GetNotoriety-en) · [uk](API-UO-GetNotoriety-uk) · [de](API-UO-GetNotoriety-de) · [fr](API-UO-GetNotoriety-fr) · [it](API-UO-GetNotoriety-it) · [es](API-UO-GetNotoriety-es) · [zh-tw](API-UO-GetNotoriety-zh-tw) · [ja](API-UO-GetNotoriety-ja) · [ko](API-UO-GetNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
