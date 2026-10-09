# UO.CountGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.

## Genaue Syntax

```text
UO.CountGround(type:Any) -> Integer
UO.CountGround(type:Any, color:Any) -> Integer
```

## Parameter

- `type` — Graphic/type eines Artikels (zum Beispiel 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `ObjType` — Graphic/type eines Artikels (zum Beispiel 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `color` — Hue Artikel; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert -1.
- `Color` — Hue Artikel; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert -1.

## Rückgabewert

Integer – die Summe von max(1, Amount) der gefundenen Gegenstände; Jeder Mobile fügt 1 hinzu. 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig aktualisiert.

## Verhalten

- Count sucht mit einem oder zwei Argumenten nach Artikeln, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passendem Mobile, jedoch ohne self.
- Count(type,color,serial) umgeht verschachtelte Beutel, CountEx(type,color,serial) – nur direkte Inhalte. Einschränkungen FindDistance/FindVertical gelten für Land; Ignore wird auf gefundene Objekte angewendet.
- Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur.
- Dabei ersetzt Basic CountEx das Gesamtsuchergebnis analog zu Count. Dies unterscheidet sich von der Stealth CountEx-Hilfe, in der die Suchfelder wiederhergestellt werden. Speichern Sie UO.GetFoundItems() vor dem Zählen, wenn das alte ID-Array noch benötigt wird.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. CountGround

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen. Count sucht mit einem oder zwei Argumenten nach Artikeln, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passendem Mobile, jedoch ohne self. Count(type,color,serial) umgeht verschachtelte Beutel, CountEx(type,color,serial) – nur direkte Inhalte. Einschränkungen FindDistance/FindVertical gelten für Land; Ignore gilt für gefundene Objekte. Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur. Dabei ersetzt Basic CountEx das Gesamtsuchergebnis auf die gleiche Weise wie Count. Dies unterscheidet sich von der Stealth CountEx-Hilfe, in der die Suchfelder wiederhergestellt werden. Speichern Sie UO.GetFoundItems() vor dem Zählen, wenn das alte ID-Array noch benötigt wird.

```csharp
public int CountGround(InjectionValue type)
            => CountGround(type, new InjectionValue(-1));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CountGround`.

#### 2. CountGround

Die `CountGround`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Count` aufgerufen.

```csharp
public int CountGround(InjectionValue type, InjectionValue color)
            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CountGround`.

#### 3. Count

Die `Count`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `FindDistance` wird gelesen oder geändert.

```csharp
public int Count(int type, int color, int containerId)
        {
            FindType(type, color, containerId, State.FindDistance, true);
            return _findFullQuantity;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Count`.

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
    # type=0x0EED, color=-1. Fläche ist das Land neben dem Charakter.
    # Ein Stapel 1000 ergibt units=1000, nicht 1.

    # type=0x0EED, color=-1. Fläche ist das Land neben dem Charakter.
    VAR units = UO.CountGround(0x0EED, -1)
    UO.Print('Units: ' + STR(units))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- type=0x0EED, color=-1. Fläche ist das Land neben dem Charakter.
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
    VAR units = UO.CountGround(0x0EED, -1)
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
    VAR units = UO.CountGround(0x0EED, -1)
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

[ru](API-UO-CountGround) · [en](API-UO-CountGround-en) · [uk](API-UO-CountGround-uk) · [de](API-UO-CountGround-de) · [fr](API-UO-CountGround-fr) · [it](API-UO-CountGround-it) · [es](API-UO-CountGround-es) · [zh-tw](API-UO-CountGround-zh-tw) · [ja](API-UO-CountGround-ja) · [ko](API-UO-CountGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
