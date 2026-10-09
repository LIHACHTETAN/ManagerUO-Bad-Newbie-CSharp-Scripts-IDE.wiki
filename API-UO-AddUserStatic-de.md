# UO.AddUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt einen benutzerdefinierten statischen Eintrag zum lokalen Skriptstatus hinzu. Numerisch graphic wird verwendet, um Hindernisse lokal mit pathfinder zu überprüfen; Das Objekt wird nicht auf dem Server erstellt. Ein Aufruf mit zwei Argumenten und nicht nummeriertem Text behält die legacy-Werte bei und fügt pathfinder keine statische Aufladung hinzu.

## Genaue Syntax

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```

## Parameter

- `StaticItem` — numerischer Textwert graphic oder legacy.
- `WorldNum` — Kartenindex für Aufzeichnung oder lokale Statik.
- `graphic` — ID-Statik von `0` bis `65535`.
- `z` — Höhe. Bei Addition zu pathfinder ist der Wert auf den Bereich signed byte begrenzt.
- `hue` — hue; Wenn es hinzugefügt wird, ist es auf den Bereich von `0` bis `65535` beschränkt.
- `map` — Kartenindex; Für die Managerverarbeitung ist der Bereich auf `0`–`255` beschränkt.
- `x` — Weltweite X-Benutzerstatistik; Integer. Der Manager akzeptiert Koordinaten innerhalb der aktuell geladenen Karte.
- `y` — Weltweite Y-Benutzerstatistik; Integer. Der Manager akzeptiert Koordinaten innerhalb der aktuell geladenen Karte.

## Rückgabewert

Positiver ID erstellter Eintrag. Für die Sechs-Parameter-Form ergeben negatives `graphic`, `x`, `y` oder `map` sowie `graphic` über `65535` `-1`. ID kann an `UO.UserStaticExists`, `UO.RemoveUserStatic` übergeben oder zum Überprüfen/Löschen eines legacy-Eintrags verwendet werden. Der zurückgegebene ID selbst bestätigt nicht, dass die statische Aufladung sichtbar ist oder auf dem Server angewendet wird.

## Verhalten

- - `UO.AddUserStatic('tree', 0)` – da `tree` keine Zahl ist, speichert es ein Paar Originalwerte als legacy-Datensatz im runtime-Status; pathfinder verwendet es nicht.
– Ein Zwei-Parameter-Aufruf mit dem numerischen graphic fügt die Statik dieses graphic zu den aktuellen Koordinaten des Charakters hinzu, mit dem `z` und dem hue `0` des Charakters.
- Ein Aufruf mit sechs Parametern fügt eine Statik mit dem angegebenen graphic, den Koordinaten, der Höhe, dem hue und der Karte hinzu. Pathfinding berücksichtigt es nur auf der aktiven Karte und gemäß den graphic-Flags im Client tiledata.

Diese Einträge sind lokal für den Skript-Client: Sie erstellen kein Spielobjekt, stellen keine Netzwerkanfrage und ändern die Daten von shard nicht.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Fügt einen benutzerdefinierten statischen Eintrag zum lokalen Skriptstatus hinzu. Der numerische graphic wird von pathfinder für die lokale Hindernisprüfung verwendet. Das Objekt wird nicht auf dem Server erstellt. Ein Aufruf mit zwei Argumenten und nicht nummeriertem Text behält die legacy-Werte bei und fügt pathfinder keine statische Aufladung hinzu. Zu diesem Zeitpunkt werden `GetX`, `GetY` und `GetZ` aufgerufen. Der Status von `NextUserStaticId`, `UserStatics` wird gelesen oder geändert. Fehlerzweige werfen NativeSubrutineException: Bedingungen sind im Code angegeben. - `UO.AddUserStatic('tree', 0)` – da `tree` keine Zahl ist, speichert das Originalwertpaar als legacy-Datensatz im runtime-Status; pathfinder verwendet es nicht.
– Ein Zwei-Parameter-Aufruf mit dem numerischen graphic fügt die Statik dieses graphic zu den aktuellen Koordinaten des Charakters hinzu, mit dem `z` und dem hue `0` des Charakters.
– Ein Aufruf mit sechs Parametern fügt eine Statik mit dem angegebenen graphic, den Koordinaten, der Höhe, dem hue und der Karte hinzu. Pathfinding berücksichtigt es nur auf der aktiven Karte und gemäß den graphic-Flags im Client tiledata.

Diese Einträge sind lokal für den Skript-Client: Sie erstellen kein Spielobjekt, stellen keine Netzwerkanfrage und ändern die Daten von shard nicht.

```csharp
case "adduserstatic":
                {
                    int map = Arg(1, bridge.WorldNumber);
                    if (arguments[0].Kind != InjectionValueKind.Array)
                    {
                        int graphic = 0;
                        if (arguments[0].Kind == InjectionValueKind.String &&
                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))
                        {
                            int legacyId = state.NextUserStaticId++;
                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);
                            return new InjectionValue(legacyId);
                        }
                        graphic = arguments[0].Kind == InjectionValueKind.String
                            ? graphic
                            : NumberConversions.ToInt(arguments[0]);
                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),
                            bridge.GetZ(bridge.Self), 0, map));
                    }
                    if (arguments[0].Array.Length < 4)
                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");
                    InjectionValue[] item = arguments[0].Array;
                    return new InjectionValue(AddUserStatic(
                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),
                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));
                }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. Register

Die `Register`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.UserStaticExists", (Func<InjectionValue, int>)UserStaticExists));
            metadata.Add(new NativeSubrutineDefinition("UO.AddUserStatic", 6, values => new InjectionValue(AddUserStatic(
                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))),
                new[] { "graphic", "x", "y", "z", "hue", "map" },
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 3. AddUserStatic

Die `AddUserStatic`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `AddUserStatic` aufgerufen. Der Status von `NextUserStaticId`, `UserStatics` wird gelesen oder geändert.

```csharp
private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)
        {
            if (graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0)
                return -1;
            int id = state.NextUserStaticId++;
            state.UserStatics[id] = string.Join("|", graphic, x, y, z, hue, map);
            bridge.AddUserStatic(id, graphic, x, y, z, hue, map);
            return id;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `AddUserStatic`.

#### 4. AddUserStatic

Die `AddUserStatic`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `AddUserStatic`.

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

#### 8. AddUserStatic

Die `AddUserStatic`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `AddUserStatic` aufgerufen.

```csharp
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>
            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `AddUserStatic`.

Ergebnis des externen Befehls: Positives ID des erstellten Datensatzes. Für die Sechs-Parameter-Form ergeben negatives `graphic`, `x`, `y` oder `map` sowie `graphic` über `65535` `-1`. ID kann an `UO.UserStaticExists`, `UO.RemoveUserStatic` übergeben oder zum Überprüfen/Löschen eines legacy-Eintrags verwendet werden. Der zurückgegebene ID selbst bestätigt nicht, dass die statische Aufladung sichtbar ist oder auf dem Server angewendet wird.


## Beispiele

### Speichern Sie das Paar als legacy-Daten. Der Text StaticItem stellt kein Hindernis für pathfinder dar.

```vb
# Speichern Sie das Paar als legacy-Daten. Der Text StaticItem stellt kein Hindernis für
# pathfinder dar.
#
# Fügt einen benutzerdefinierten statischen Eintrag zum lokalen Skriptstatus hinzu. Numerisch
# graphic wird verwendet, um Hindernisse lokal mit pathfinder zu überprüfen; Das Objekt wird
# nicht auf dem Server erstellt. Ein Aufruf mit zwei Argumenten und nicht nummeriertem Text
# behält die legacy-Werte bei und fügt pathfinder keine statische Aufladung hinzu.
#
# Positiver ID erstellter Eintrag. Für die Sechs-Parameter-Form ergeben negatives `graphic`,
# `x`, `y` oder `map` sowie `graphic` über `65535` `-1`. ID kann an `UO.UserStaticExists`,
# `UO.RemoveUserStatic` übergeben oder zum Überprüfen/Löschen eines legacy-Eintrags verwendet
# werden. Der zurückgegebene ID selbst bestätigt nicht, dass die statische Aufladung sichtbar
# ist oder auf dem Server angewendet wird.

SUB Main()
    # Speichern Sie das Paar als legacy-Daten. Der Text StaticItem stellt kein Hindernis für
    # pathfinder dar.

    # Speichern Sie das Paar als legacy-Daten. Der Text StaticItem stellt kein Hindernis für pathfinder dar.
    VAR legacyId = UO.AddUserStatic('tree', 0)
    UO.Print(CStr(legacyId))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Speichern Sie das Paar als legacy-Daten. Der Text StaticItem stellt kein Hindernis für pathfinder dar.

### Der numerische Wert graphic wird zur Position des Charakters auf der aktuellen Karte hinzugefügt.

```vb
# Der numerische Wert graphic wird zur Position des Charakters auf der aktuellen Karte
# hinzugefügt.
#
# Fügt einen benutzerdefinierten statischen Eintrag zum lokalen Skriptstatus hinzu. Numerisch
# graphic wird verwendet, um Hindernisse lokal mit pathfinder zu überprüfen; Das Objekt wird
# nicht auf dem Server erstellt. Ein Aufruf mit zwei Argumenten und nicht nummeriertem Text
# behält die legacy-Werte bei und fügt pathfinder keine statische Aufladung hinzu.
#
# Positiver ID erstellter Eintrag. Für die Sechs-Parameter-Form ergeben negatives `graphic`,
# `x`, `y` oder `map` sowie `graphic` über `65535` `-1`. ID kann an `UO.UserStaticExists`,
# `UO.RemoveUserStatic` übergeben oder zum Überprüfen/Löschen eines legacy-Eintrags verwendet
# werden. Der zurückgegebene ID selbst bestätigt nicht, dass die statische Aufladung sichtbar
# ist oder auf dem Server angewendet wird.

SUB Main()
    # Der numerische Wert graphic wird zur Position des Charakters auf der aktuellen Karte
    # hinzugefügt.

    # Der numerische Wert graphic wird zur Position des Charakters auf der aktuellen Karte hinzugefügt.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der numerische Wert graphic wird zur Position des Charakters auf der aktuellen Karte hinzugefügt.

### Fügen Sie explizit lokales static graphic zur angegebenen Position und zur angegebenen Karte hinzu.

```vb
# Fügen Sie explizit lokales static graphic zur angegebenen Position und zur angegebenen Karte
# hinzu.
#
# Fügt einen benutzerdefinierten statischen Eintrag zum lokalen Skriptstatus hinzu. Numerisch
# graphic wird verwendet, um Hindernisse lokal mit pathfinder zu überprüfen; Das Objekt wird
# nicht auf dem Server erstellt. Ein Aufruf mit zwei Argumenten und nicht nummeriertem Text
# behält die legacy-Werte bei und fügt pathfinder keine statische Aufladung hinzu.
#
# Positiver ID erstellter Eintrag. Für die Sechs-Parameter-Form ergeben negatives `graphic`,
# `x`, `y` oder `map` sowie `graphic` über `65535` `-1`. ID kann an `UO.UserStaticExists`,
# `UO.RemoveUserStatic` übergeben oder zum Überprüfen/Löschen eines legacy-Eintrags verwendet
# werden. Der zurückgegebene ID selbst bestätigt nicht, dass die statische Aufladung sichtbar
# ist oder auf dem Server angewendet wird.

SUB Main()
    # Fügen Sie explizit lokales static graphic zur angegebenen Position und zur angegebenen Karte
    # hinzu.

    # Fügen Sie explizit lokales static graphic zur angegebenen Position und zur angegebenen Karte hinzu.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Fügen Sie explizit lokales static graphic zur angegebenen Position und zur angegebenen Karte hinzu.

---

[ru](API-UO-AddUserStatic) · [en](API-UO-AddUserStatic-en) · [uk](API-UO-AddUserStatic-uk) · [de](API-UO-AddUserStatic-de) · [fr](API-UO-AddUserStatic-fr) · [it](API-UO-AddUserStatic-it) · [es](API-UO-AddUserStatic-es) · [zh-tw](API-UO-AddUserStatic-zh-tw) · [ja](API-UO-AddUserStatic-ja) · [ko](API-UO-AddUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
