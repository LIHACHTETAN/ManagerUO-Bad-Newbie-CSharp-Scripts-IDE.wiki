# UO.GetFindedList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Erstellt eine Kopie der Liste ID der letzten regulären Suche.

## Genaue Syntax

```text
UO.GetFindedList(UserList:Any) -> Any
```

## Parameter

- `UserList` — Erforderliches Kompatibilitätsargument. In der aktuellen Implementierung wird sie nicht aufgefüllt oder geändert: Die Liste wird als Ergebnis des Befehls zurückgegeben. Sie können 0 übertragen. Für ein Formular ohne Argumente verwenden Sie GetFoundItems.

## Rückgabewert

Array<Integer> ist ein separates Array serial/ID in der Reihenfolge der letzten Suche. Leeren Sie Array, wenn keine Übereinstimmungen vorhanden sind. Enthält nicht graphic, hue oder Amount. Durch das Ändern des zurückgegebenen Arrays wird die gespeicherte Suchliste nicht bearbeitet.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen.
- Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich.
- Eine neue Suche ohne Übereinstimmungen setzt FindItem, FindCount und FindFullQuantity zurück und löscht GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Erstellt eine Kopie der Liste ID der letzten regulären Suche. Zu diesem Zeitpunkt werden `GetFoundItems` aufgerufen. Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter. Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen. Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich. Eine neue Suche ohne Übereinstimmungen setzt FindItem, FindCount und FindFullQuantity zurück und löscht GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

```csharp
case "getfindedlist":
                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetFoundItems

Die `GetFoundItems`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[] GetFoundItems() => _foundItems.ToArray();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetFoundItems`.

Ergebnis des externen Befehls: Array<Integer> – ein separates Array serial/ID in der Reihenfolge der letzten Suche. Leeren Sie Array, wenn keine Übereinstimmungen vorhanden sind. Enthält nicht graphic, hue oder Amount. Durch das Ändern des zurückgegebenen Arrays wird die gespeicherte Suchliste nicht bearbeitet.


## Beispiele

### Listengröße abrufen

```vb
# Listengröße abrufen
#
# Erstellt eine Kopie der Liste ID der letzten regulären Suche.
#
# Array<Integer> ist ein separates Array serial/ID in der Reihenfolge der letzten Suche. Leeren
# Sie Array, wenn keine Übereinstimmungen vorhanden sind. Enthält nicht graphic, hue oder
# Amount. Durch das Ändern des zurückgegebenen Arrays wird die gespeicherte Suchliste nicht
# bearbeitet.

SUB Main()
    # Das übliche FindType für das Gold im Rucksack ist vorgefertigt. UserList=0 ist kein
    # Ausgabeparameter.
    # Länge – Anzahl der Datensätze/ID. Dies ist nicht die Summe von Amount in Stapeln. Die leere
    # Liste ergibt 0.

    # Das übliche FindType für das Gold im Rucksack ist vorgefertigt. UserList=0 ist kein Ausgabeparameter.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das übliche FindType für das Gold im Rucksack ist vorgefertigt. UserList=0 ist kein Ausgabeparameter.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Summe von Amount in Stapeln. Die leere Liste ergibt 0.

### Alle gefundenen ID umgehen

```vb
# Alle gefundenen ID umgehen
#
# Erstellt eine Kopie der Liste ID der letzten regulären Suche.
#
# Array<Integer> ist ein separates Array serial/ID in der Reihenfolge der letzten Suche. Leeren
# Sie Array, wenn keine Übereinstimmungen vorhanden sind. Enthält nicht graphic, hue oder
# Amount. Durch das Ändern des zurückgegebenen Arrays wird die gespeicherte Suchliste nicht
# bearbeitet.

SUB Main()
    # Das übliche FindType für das Gold im Rucksack ist vorgefertigt. UserList=0 ist kein
    # Ausgabeparameter.
    # items[i] – numerischer Wert serial. Hex wird nur für die Ausgabe verwendet. Die Schleife
    # greift nicht auf den letzten Index zu.

    # Das übliche FindType für das Gold im Rucksack ist vorgefertigt. UserList=0 ist kein Ausgabeparameter.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das übliche FindType für das Gold im Rucksack ist vorgefertigt. UserList=0 ist kein Ausgabeparameter.
- items[i] – numerischer Wert serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

### Überprüfen Sie den ersten Eintrag, bevor Sie ihn lesen

```vb
# Überprüfen Sie den ersten Eintrag, bevor Sie ihn lesen
#
# Erstellt eine Kopie der Liste ID der letzten regulären Suche.
#
# Array<Integer> ist ein separates Array serial/ID in der Reihenfolge der letzten Suche. Leeren
# Sie Array, wenn keine Übereinstimmungen vorhanden sind. Enthält nicht graphic, hue oder
# Amount. Durch das Ändern des zurückgegebenen Arrays wird die gespeicherte Suchliste nicht
# bearbeitet.

SUB Main()
    # Das übliche FindType für das Gold im Rucksack ist vorgefertigt. UserList=0 ist kein
    # Ausgabeparameter.
    # Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle
    # Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

    # Das übliche FindType für das Gold im Rucksack ist vorgefertigt. UserList=0 ist kein Ausgabeparameter.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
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

- Das übliche FindType für das Gold im Rucksack ist vorgefertigt. UserList=0 ist kein Ausgabeparameter.
- Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

---

[ru](API-UO-GetFindedList) · [en](API-UO-GetFindedList-en) · [uk](API-UO-GetFindedList-uk) · [de](API-UO-GetFindedList-de) · [fr](API-UO-GetFindedList-fr) · [it](API-UO-GetFindedList-it) · [es](API-UO-GetFindedList-es) · [zh-tw](API-UO-GetFindedList-zh-tw) · [ja](API-UO-GetFindedList-ja) · [ko](API-UO-GetFindedList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
