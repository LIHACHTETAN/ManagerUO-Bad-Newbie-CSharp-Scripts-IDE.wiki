# UO.GetPlayerStatusText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Erzeugt einen kurzen Text mit dem Namen und dem Zustand des Objekts.

## Genaue Syntax

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```

## Parameter

- `ObjID` — Serial/ID eines bestimmten Objekts: Integer, dezimal/hex Zeichenfolge oder etablierter Alias self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type.

## Rückgabewert

String im Format „Name HP/MaxHP“. Zum Beispiel "Raven 75/100". Für ein unbekanntes Objekt normalerweise " 0/0" mit einem führenden Leerzeichen. Dies ist Text, keine Struktur, Boolean oder ein offener Status.

## Verhalten

- Lesen Sie GetName/GetHP/GetMaxHP, ohne ein Update anzufordern. Analysieren Sie Text nicht nach Leerzeichen, um ID oder HP zu erhalten: Der Name kann Leerzeichen enthalten. Verwenden Sie separate getter-Befehle für Zahlen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Erzeugt einen kurzen Text mit dem Namen und dem Zustand des Objekts. Zu diesem Zeitpunkt werden `GetName`, `GetHP` und `GetMaxHP` aufgerufen. Lesen Sie GetName/GetHP/GetMaxHP, ohne ein Update anzufordern. Analysieren Sie Text nicht nach Leerzeichen, um ID oder HP zu erhalten: Der Name kann Leerzeichen enthalten. Verwenden Sie separate getter-Befehle für Zahlen.

```csharp
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetName

Die `GetName`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetName`.

#### 3. GetHP

Die `GetHP`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetHP`.

#### 4. GetMaxHP

Die `GetMaxHP`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetMaxHP`.

Ergebnis des externen Befehls: String im Format „Name HP/MaxHP“. Zum Beispiel "Raven 75/100". Für ein unbekanntes Objekt normalerweise " 0/0" mit einem führenden Leerzeichen. Dies ist Text, keine Struktur, Boolean oder ein offener Status.


## Beispiele

### Zeigen Sie Ihre Gesundheit

```vb
# Zeigen Sie Ihre Gesundheit
#
# Erzeugt einen kurzen Text mit dem Namen und dem Zustand des Objekts.
#
# String im Format „Name HP/MaxHP“. Zum Beispiel "Raven 75/100". Für ein unbekanntes Objekt
# normalerweise " 0/0" mit einem führenden Leerzeichen. Dies ist Text, keine Struktur, Boolean
# oder ein offener Status.

SUB Main()
    # ObjID=self – aktuelles Zeichen.
    # Print zeigt den fertigen Text im Journal.

    # ObjID=self – aktuelles Zeichen.
    UO.Print(UO.GetPlayerStatusText('self'))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjID=self – aktuelles Zeichen.
- Print zeigt den fertigen Text im Journal.

### Überprüfen Sie das Ziel, bevor Sie es zeigen

```vb
# Überprüfen Sie das Ziel, bevor Sie es zeigen
#
# Erzeugt einen kurzen Text mit dem Namen und dem Zustand des Objekts.
#
# String im Format „Name HP/MaxHP“. Zum Beispiel "Raven 75/100". Für ein unbekanntes Objekt
# normalerweise " 0/0" mit einem führenden Leerzeichen. Dies ist Text, keine Struktur, Boolean
# oder ein offener Status.

SUB Main()
    # ObjID=serial des letzten Ziels.
    # Exists verhindert die Ausgabe eines unbekannten Objekts als 0/0.

    # ObjID=serial des letzten Ziels.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        UO.Print(UO.GetPlayerStatusText(target))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjID=serial des letzten Ziels.
- Exists verhindert die Ausgabe eines unbekannten Objekts als 0/0.

### Speichern Sie zwei Bilder

```vb
# Speichern Sie zwei Bilder
#
# Erzeugt einen kurzen Text mit dem Namen und dem Zustand des Objekts.
#
# String im Format „Name HP/MaxHP“. Zum Beispiel "Raven 75/100". Für ein unbekanntes Objekt
# normalerweise " 0/0" mit einem führenden Leerzeichen. Dies ist Text, keine Struktur, Boolean
# oder ein offener Status.

SUB Main()
    # 500 – Millisekunden zwischen den Messwerten.
    # Der Text des Namens/HP wird verglichen, nicht alle Merkmale des Charakters.

    # 500 – Millisekunden zwischen den Messwerten.
    VAR before = UO.GetPlayerStatusText('self')
    WAIT(500)
    VAR after = UO.GetPlayerStatusText('self')
    IF before <> after THEN
        UO.Print(after)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 500 – Millisekunden zwischen den Messwerten.
- Der Text des Namens/HP wird verglichen, nicht alle Merkmale des Charakters.

---

[ru](API-UO-GetPlayerStatusText) · [en](API-UO-GetPlayerStatusText-en) · [uk](API-UO-GetPlayerStatusText-uk) · [de](API-UO-GetPlayerStatusText-de) · [fr](API-UO-GetPlayerStatusText-fr) · [it](API-UO-GetPlayerStatusText-it) · [es](API-UO-GetPlayerStatusText-es) · [zh-tw](API-UO-GetPlayerStatusText-zh-tw) · [ja](API-UO-GetPlayerStatusText-ja) · [ko](API-UO-GetPlayerStatusText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
