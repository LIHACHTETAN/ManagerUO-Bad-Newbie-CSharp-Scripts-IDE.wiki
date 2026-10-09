# UO.GetMultis

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liste der geladenen Objekte, die vom Client als Häuser/multi erkannt wurden.

## Genaue Syntax

```text
UO.GetMultis() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array<Integer> – serial Weltelemente, für die IsHouse 1 zurückgibt. Leeren Sie Array, wenn keine solchen Objekte vorhanden sind. Dies sind ID-Häuser, keine Liste von Grafikkomponenten, keine Koordinaten und keine Liste aller Häuser auf dem Server.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen.
- Daten werden von geladenen Weltelementen gelesen. Für Komponenten eines Hauses verwenden Sie GetMultiAllParts(serial).

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liste der geladenen Objekte, die vom Client als home/multi erkannt werden. Zu diesem Zeitpunkt werden `GetWorldItems` und `IsHouse` aufgerufen. Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter. Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen. Daten werden von geladenen Weltelementen gelesen. Für Komponenten eines Hauses verwenden Sie GetMultiAllParts(serial).

```csharp
case "getmultis":
                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetWorldItems

Die `GetWorldItems`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetWorldItems`.

#### 3. IsHouse

Die `IsHouse`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsHouse`.

Ergebnis des externen Befehls: Array<Integer> - serial Weltobjekte, für die IsHouse 1 zurückgibt. Leeren Sie Array, wenn keine solchen Objekte vorhanden sind. Dies sind ID-Häuser, keine Liste von Grafikkomponenten, keine Koordinaten und keine Liste aller Häuser auf dem Server.


## Beispiele

### Listengröße abrufen

```vb
# Listengröße abrufen
#
# Liste der geladenen Objekte, die vom Client als Häuser/multi erkannt wurden.
#
# Array<Integer> – serial Weltelemente, für die IsHouse 1 zurückgibt. Leeren Sie Array, wenn
# keine solchen Objekte vorhanden sind. Dies sind ID-Häuser, keine Liste von Grafikkomponenten,
# keine Koordinaten und keine Liste aller Häuser auf dem Server.

SUB Main()
    # Es gibt keine Parameter; Die geladenen Elemente der Häuser/multi werden ausgewählt.
    # Länge – Anzahl der Datensätze/ID. Dies ist nicht die Summe von Amount in Stapeln. Die leere
    # Liste ergibt 0.

    # Es gibt keine Parameter; Die geladenen Elemente der Häuser/multi werden ausgewählt.
    VAR items = UO.GetMultis()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Parameter; Die geladenen Elemente der Häuser/multi werden ausgewählt.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Summe von Amount in Stapeln. Die leere Liste ergibt 0.

### Alle gefundenen ID umgehen

```vb
# Alle gefundenen ID umgehen
#
# Liste der geladenen Objekte, die vom Client als Häuser/multi erkannt wurden.
#
# Array<Integer> – serial Weltelemente, für die IsHouse 1 zurückgibt. Leeren Sie Array, wenn
# keine solchen Objekte vorhanden sind. Dies sind ID-Häuser, keine Liste von Grafikkomponenten,
# keine Koordinaten und keine Liste aller Häuser auf dem Server.

SUB Main()
    # Es gibt keine Parameter; Die geladenen Elemente der Häuser/multi werden ausgewählt.
    # items[i] – numerischer Wert serial. Hex wird nur für die Ausgabe verwendet. Die Schleife
    # greift nicht auf den letzten Index zu.

    # Es gibt keine Parameter; Die geladenen Elemente der Häuser/multi werden ausgewählt.
    VAR items = UO.GetMultis()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Parameter; Die geladenen Elemente der Häuser/multi werden ausgewählt.
- items[i] – numerischer Wert serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

### Überprüfen Sie den ersten Eintrag, bevor Sie ihn lesen

```vb
# Überprüfen Sie den ersten Eintrag, bevor Sie ihn lesen
#
# Liste der geladenen Objekte, die vom Client als Häuser/multi erkannt wurden.
#
# Array<Integer> – serial Weltelemente, für die IsHouse 1 zurückgibt. Leeren Sie Array, wenn
# keine solchen Objekte vorhanden sind. Dies sind ID-Häuser, keine Liste von Grafikkomponenten,
# keine Koordinaten und keine Liste aller Häuser auf dem Server.

SUB Main()
    # Es gibt keine Parameter; Die geladenen Elemente der Häuser/multi werden ausgewählt.
    # Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle
    # Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

    # Es gibt keine Parameter; Die geladenen Elemente der Häuser/multi werden ausgewählt.
    VAR items = UO.GetMultis()
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Parameter; Die geladenen Elemente der Häuser/multi werden ausgewählt.
- Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

---

[ru](API-UO-GetMultis) · [en](API-UO-GetMultis-en) · [uk](API-UO-GetMultis-uk) · [de](API-UO-GetMultis-de) · [fr](API-UO-GetMultis-fr) · [it](API-UO-GetMultis-it) · [es](API-UO-GetMultis-es) · [zh-tw](API-UO-GetMultis-zh-tw) · [ja](API-UO-GetMultis-ja) · [ko](API-UO-GetMultis-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
