# UO.Dump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Druckt einen Diagnose-Snapshot eines dem Client bekannten Objekts.

## Genaue Syntax

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```

## Parameter

- `object` — Optional serial/Link. Ohne Argument wird bridge.LastTarget verwendet.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Die Nachricht enthält serial als 0xXXXXXXXX, Name, graphic/type, hue und X/Y/Z. Die Felder werden aus dem lokalen Modell gelesen; Ein fehlendes Objekt führt zu einem leeren Namen und Nullfeldern. Der Befehl fordert keine neuen server properties an.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Druckt einen Diagnose-Snapshot eines dem Client bekannten Objekts. Zu diesem Zeitpunkt werden `GetName`, `GetGraphics`, `GetColor`, `GetX`, `GetY`, `GetZ` aufgerufen. Die Nachricht enthält serial als 0xXXXXXXXX, Name, graphic/type, hue und X/Y/Z. Die Felder werden aus dem lokalen Modell gelesen; Ein fehlendes Objekt führt zu einem leeren Namen und Nullfeldern. Der Befehl fordert kein neues server properties an.

```csharp
case "dump":
                {
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");
                    break;
                }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. GetName

Die `GetName`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetName`.

#### 3. GetGraphics

Die `GetGraphics`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGraphics`.

#### 4. GetColor

Die `GetColor`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetColor`.

#### 5. GetX

Die `GetX`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetX`.

#### 6. GetY

Die `GetY`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetY`.

#### 7. GetZ

Die `GetZ`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetZ`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Schnappschuss des letzten Ziels

```vb
# Schnappschuss des letzten Ziels
#
# Druckt einen Diagnose-Snapshot eines dem Client bekannten Objekts.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Ein fehlendes Argument bedeutet LastTarget.

    # Ein fehlendes Argument bedeutet LastTarget.
    UO.Dump()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein fehlendes Argument bedeutet LastTarget.

### Selbst erschossen

```vb
# Selbst erschossen
#
# Druckt einen Diagnose-Snapshot eines dem Client bekannten Objekts.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Alle Felder sind spezifisch für Ihren eigenen Charakter.

    # Alle Felder sind spezifisch für Ihren eigenen Charakter.
    UO.Dump('self')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Alle Felder sind spezifisch für Ihren eigenen Charakter.

### Schnappschuss des verifizierten Objekts

```vb
# Schnappschuss des verifizierten Objekts
#
# Druckt einen Diagnose-Snapshot eines dem Client bekannten Objekts.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Exists-Prüfung trennt ein fehlendes Modell von einem Objekt mit null Feldern.

    # Die Exists-Prüfung trennt ein fehlendes Modell von einem Objekt mit null Feldern.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        UO.Dump(id)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Exists-Prüfung trennt ein fehlendes Modell von einem Objekt mit null Feldern.

---

[ru](API-UO-Dump) · [en](API-UO-Dump-en) · [uk](API-UO-Dump-uk) · [de](API-UO-Dump-de) · [fr](API-UO-Dump-fr) · [it](API-UO-Dump-it) · [es](API-UO-Dump-es) · [zh-tw](API-UO-Dump-zh-tw) · [ja](API-UO-Dump-ja) · [ko](API-UO-Dump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
