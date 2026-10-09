# UO.CountEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.

## Genaue Syntax

```text
UO.CountEx(ObjType:Any, Color:Any, Container:Any) -> Integer
```

## Parameter

- `type` — Graphic/type eines Artikels (zum Beispiel 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `ObjType` — Graphic/type eines Artikels (zum Beispiel 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `color` — Hue Artikel; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert -1.
- `Color` — Hue Artikel; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert -1.
- `container` — In Count(type,color,container): my oder numerisch -1 – alle Artikel, deren Stammbesitzer self ist (einschließlich Ausrüstung und verschachtelte Taschen); backpack/serial – der Inhalt des angegebenen Containers ist rekursiv; UO.Ground(), explizite 0/"0", ground oder 1 – Gegenstände und Mobile am Boden. In CountEx bedeuten die Zahlen -1 und 0xFFFFFFFF auch den Boden, und das spezifische serial bedeutet nur den direkten Inhalt. CountEx akzeptiert backpack und benennt AddObject; Unbekannter Name verursacht Skriptfehler. Überprüfen Sie vor dem Aufruf den empfangenen serial: Eine explizite Null wählt den Boden aus, nicht den fehlenden Container.
- `Container` — In Count(type,color,container): my oder numerisch -1 – alle Artikel, deren Stammbesitzer self ist (einschließlich Ausrüstung und verschachtelte Taschen); backpack/serial – der Inhalt des angegebenen Containers ist rekursiv; UO.Ground(), explizite 0/"0", ground oder 1 – Gegenstände und Mobile am Boden. In CountEx bedeuten die Zahlen -1 und 0xFFFFFFFF auch den Boden, und das spezifische serial bedeutet nur den direkten Inhalt. CountEx akzeptiert backpack und benennt AddObject; Unbekannter Name verursacht Skriptfehler. Überprüfen Sie vor dem Aufruf den empfangenen serial: Eine explizite Null wählt den Boden aus, nicht den fehlenden Container.

## Rückgabewert

Integer – die Summe von max(1, Amount) der gefundenen Gegenstände; Jeder Mobile fügt 1 hinzu. 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig aktualisiert.

## Verhalten

- Count sucht mit einem oder zwei Argumenten nach Artikeln, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passendem Mobile, jedoch ohne self.
- Count(type,color,serial) umgeht verschachtelte Beutel, CountEx(type,color,serial) – nur direkte Inhalte. Einschränkungen FindDistance/FindVertical gelten für Land; Ignore wird auf gefundene Objekte angewendet.
- Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur.
- Dabei ersetzt Basic CountEx das Gesamtsuchergebnis analog zu Count. Dies unterscheidet sich von der Stealth CountEx-Hilfe, in der die Suchfelder wiederhergestellt werden. Speichern Sie UO.GetFoundItems() vor dem Zählen, wenn das alte ID-Array noch benötigt wird.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen. Zu diesem Zeitpunkt werden `FindType` und `FindFullQuantity` aufgerufen. Count sucht mit einem oder zwei Argumenten nach Artikeln, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passendem Mobile, jedoch ohne self. Count(type,color,serial) umgeht verschachtelte Beutel, CountEx(type,color,serial) – nur direkte Inhalte. Die Grenzwerte FindDistance/FindVertical gelten für Land; Ignore gilt für gefundene Objekte. Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur. In diesem Basic ersetzt CountEx das Gesamtsuchergebnis auf die gleiche Weise wie Count. Dies unterscheidet sich von der Stealth CountEx-Hilfe, in der die Suchfelder wiederhergestellt werden. Speichern Sie UO.GetFoundItems() vor dem Zählen, wenn das alte ID-Array noch benötigt wird.

```csharp
case "countex":
                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);
                    return new InjectionValue(bridge.FindFullQuantity());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ResolveType

Die `ResolveType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ResolveType`.

#### 3. ResolveType

Die `ResolveType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `Types` wird gelesen oder geändert.

```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ResolveType`.

#### 4. ResolveType

Die `ResolveType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `IsTargeting`, `GetWaitTargetQueue` und `CancelTarget` aufgerufen.

```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ResolveType`.

#### 5. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `IgnoreTypeLists`, `SelectedIgnoreList` wird gelesen oder geändert.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `FindType`.

#### 6. FindFullQuantity

Die `FindFullQuantity`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `FindFullQuantity`.

#### 7. IsTargeting

Die `IsTargeting`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsTargeting`.

#### 8. GetWaitTargetQueue

Die `GetWaitTargetQueue`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetPendingTargetSerials` aufgerufen.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetWaitTargetQueue`.

#### 9. CancelTarget

Die `CancelTarget`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `ClearPendingTargets` aufgerufen.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CancelTarget`.

Ergebnis des externen Befehls: Integer – die Summe von max(1, Amount) der gefundenen Elemente; Jeder Mobile fügt 1 hinzu. 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig aktualisiert.


## Beispiele

### Zählen Sie die Goldeinheiten

```vb
# Zählen Sie die Goldeinheiten
#
# Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.
#
# Integer – die Summe von max(1, Amount) der gefundenen Gegenstände; Jeder Mobile fügt 1 hinzu.
# 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die
# Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig
# aktualisiert.

SUB Main()
    # type=0x0EED, color=-1. Bereich - Rucksack; Berücksichtigen Sie den Unterschied in der
    # Rekursivität Count/CountEx.
    # Ein Stapel 1000 ergibt units=1000, nicht 1.

    # type=0x0EED, color=-1. Bereich - Rucksack; Berücksichtigen Sie den Unterschied in der Rekursivität Count/CountEx.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    UO.Print('Units: ' + STR(units))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- type=0x0EED, color=-1. Bereich - Rucksack; Berücksichtigen Sie den Unterschied in der Rekursivität Count/CountEx.
- Ein Stapel 1000 ergibt units=1000, nicht 1.

### Einheiten und Anzahl der Objekte separat anzeigen

```vb
# Einheiten und Anzahl der Objekte separat anzeigen
#
# Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.
#
# Integer – die Summe von max(1, Amount) der gefundenen Gegenstände; Jeder Mobile fügt 1 hinzu.
# 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die
# Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig
# aktualisiert.

SUB Main()
    # FindCount wird unmittelbar nach Count gelesen, vor einer weiteren Suche.
    # Zwei Stapel 50 ergeben 2 items und 100 units.

    # FindCount wird unmittelbar nach Count gelesen, vor einer weiteren Suche.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FindCount wird unmittelbar nach Count gelesen, vor einer weiteren Suche.
- Zwei Stapel 50 ergeben 2 items und 100 units.

### Fahren Sie nur fort, wenn genügend Menge vorhanden ist

```vb
# Fahren Sie nur fort, wenn genügend Menge vorhanden ist
#
# Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.
#
# Integer – die Summe von max(1, Amount) der gefundenen Gegenstände; Jeder Mobile fügt 1 hinzu.
# 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die
# Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig
# aktualisiert.

SUB Main()
    # 100 ist in diesem Beispiel der Einheitenschwellenwert.
    # Hierbei handelt es sich um eine Snapshot-Prüfung, nicht um eine Reservierung von Artikeln. Die
    # Mengen können sich zwischen Überprüfung und Übertragung ändern.

    # 100 ist in diesem Beispiel der Einheitenschwellenwert.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 100 ist in diesem Beispiel der Einheitenschwellenwert.
- Hierbei handelt es sich um eine Snapshot-Prüfung, nicht um eine Reservierung von Artikeln. Die Mengen können sich zwischen Überprüfung und Übertragung ändern.

---

[ru](API-UO-CountEx) · [en](API-UO-CountEx-en) · [uk](API-UO-CountEx-uk) · [de](API-UO-CountEx-de) · [fr](API-UO-CountEx-fr) · [it](API-UO-CountEx-it) · [es](API-UO-CountEx-es) · [zh-tw](API-UO-CountEx-zh-tw) · [ja](API-UO-CountEx-ja) · [ko](API-UO-CountEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
