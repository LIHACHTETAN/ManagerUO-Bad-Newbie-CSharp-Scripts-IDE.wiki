# UO.Count

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.

## Genaue Syntax

```text
UO.Count(type:Any) -> Integer
UO.Count(type:Any, color:Any) -> Integer
UO.Count(type:Any, color:Any, container:Any) -> Integer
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

#### 1. Count

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen. Count sucht mit einem oder zwei Argumenten nach Artikeln, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passendem Mobile, jedoch ohne self. Count(type,color,serial) umgeht verschachtelte Beutel, CountEx(type,color,serial) – nur direkte Inhalte. Einschränkungen FindDistance/FindVertical gelten für Land; Ignore gilt für gefundene Objekte. Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur. Dabei ersetzt Basic CountEx das Gesamtsuchergebnis auf die gleiche Weise wie Count. Dies unterscheidet sich von der Stealth CountEx-Hilfe, in der die Suchfelder wiederhergestellt werden. Speichern Sie UO.GetFoundItems() vor dem Zählen, wenn das alte ID-Array noch benötigt wird.

```csharp
public int Count(InjectionValue type) 
            => Count(ResolveType(type), -1, -1);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Count`.

#### 2. Count

Die `Count`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int Count(InjectionValue type, InjectionValue color) 
            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Count`.

#### 3. Count

Die `Count`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)
            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Count`.

#### 4. Count

Die `Count`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Count` aufgerufen.

```csharp
public int Count(int type, int color, int container)
            => bridge.Count(type, color, container);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Count`.

#### 5. Count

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
    # type=0x0EED, color=-1. Bereich - Rucksack; Berücksichtigen Sie den Unterschied in der
    # Rekursivität Count/CountEx.
    # Ein Stapel 1000 ergibt units=1000, nicht 1.

    # type=0x0EED, color=-1. Bereich - Rucksack; Berücksichtigen Sie den Unterschied in der Rekursivität Count/CountEx.
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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

[ru](API-UO-Count) · [en](API-UO-Count-en) · [uk](API-UO-Count-uk) · [de](API-UO-Count-de) · [fr](API-UO-Count-fr) · [it](API-UO-Count-it) · [es](API-UO-Count-es) · [zh-tw](API-UO-Count-zh-tw) · [ja](API-UO-Count-ja) · [ko](API-UO-Count-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
