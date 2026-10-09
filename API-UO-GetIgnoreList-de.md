# UO.GetIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Zeigt bestimmte ID an, die über Ignore zum serial-Filter hinzugefügt wurden. Hilft zu prüfen, welche Artikel bereits bearbeitet wurden und von der erneuten Suche ausgeschlossen werden. Die benannten Regeln type/hue von AddIgnoreList sind in diesem Array nicht enthalten.

## Genaue Syntax

```text
UO.GetIgnoreList() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array<Integer> – serial aus der Ignore-Liste in aufsteigender numerischer Reihenfolge ID. Leeren Sie Array, wenn die Liste leer ist. ID existiert möglicherweise nicht mehr auf der Welt; Dabei handelt es sich um Suchregeln, nicht um eine Liste sichtbarer Elemente.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen.
- Im Client gehört der Satz zum allgemeinen Zustand der Profilskripte. Das Array ist eine Kopie von: IgnoreOff(serial) löscht eine Ausnahme, IgnoreReset löscht alle serial. Sie deaktivieren nicht die ausgewählten type/hue-Regeln; sie erfordern SelectIgnoreList, DeleteIgnoreList oder ClearIgnoreList. GetContent/GetEquipment und GetWorldItems ohne Argumente wenden diesen Filter selbst nicht an.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Zeigt bestimmte ID an, die über Ignore zum serial-Filter hinzugefügt wurden. Hilft zu prüfen, welche Artikel bereits bearbeitet wurden und von der erneuten Suche ausgeschlossen werden. Die benannten Regeln type/hue von AddIgnoreList sind in diesem Array nicht enthalten. Zu diesem Zeitpunkt werden `GetIgnoreList` aufgerufen. Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter. Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen. Im Client gehört der Satz zum allgemeinen Zustand der Profilskripte. Das Array ist eine Kopie: IgnoreOff(serial) löscht eine Ausnahme, IgnoreReset löscht alle serial. Sie deaktivieren nicht die ausgewählten type/hue-Regeln; sie erfordern SelectIgnoreList, DeleteIgnoreList oder ClearIgnoreList. GetContent/GetEquipment und GetWorldItems ohne Argumente wenden diesen Filter selbst nicht an.

```csharp
case "getignorelist":
                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetIgnoreList

Die `GetIgnoreList`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `IgnoredSerials` wird gelesen oder geändert.

```csharp
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetIgnoreList`.

Ergebnis des externen Befehls: Array<Integer> - serial aus der Ignore-Liste in aufsteigender numerischer Reihenfolge ID. Leeren Sie Array, wenn die Liste leer ist. ID existiert möglicherweise nicht mehr auf der Welt; Dabei handelt es sich um Suchregeln, nicht um eine Liste sichtbarer Elemente.


## Beispiele

### Listengröße abrufen

```vb
# Listengröße abrufen
#
# Zeigt bestimmte ID an, die über Ignore zum serial-Filter hinzugefügt wurden. Hilft zu prüfen,
# welche Artikel bereits bearbeitet wurden und von der erneuten Suche ausgeschlossen werden. Die
# benannten Regeln type/hue von AddIgnoreList sind in diesem Array nicht enthalten.
#
# Array<Integer> – serial aus der Ignore-Liste in aufsteigender numerischer Reihenfolge ID.
# Leeren Sie Array, wenn die Liste leer ist. ID existiert möglicherweise nicht mehr auf der
# Welt; Dabei handelt es sich um Suchregeln, nicht um eine Liste sichtbarer Elemente.

SUB Main()
    # Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen
    # gelesen. Ein leeres Array bedeutet nicht, dass es keine benannten Regeln type/hue gibt.
    # Länge – Anzahl der Datensätze/ID. Dies ist nicht die Summe von Amount in Stapeln. Die leere
    # Liste ergibt 0.

    # Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass es keine benannten Regeln type/hue gibt.
    VAR items = UO.GetIgnoreList()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass es keine benannten Regeln type/hue gibt.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Summe von Amount in Stapeln. Die leere Liste ergibt 0.

### Alle gefundenen ID umgehen

```vb
# Alle gefundenen ID umgehen
#
# Zeigt bestimmte ID an, die über Ignore zum serial-Filter hinzugefügt wurden. Hilft zu prüfen,
# welche Artikel bereits bearbeitet wurden und von der erneuten Suche ausgeschlossen werden. Die
# benannten Regeln type/hue von AddIgnoreList sind in diesem Array nicht enthalten.
#
# Array<Integer> – serial aus der Ignore-Liste in aufsteigender numerischer Reihenfolge ID.
# Leeren Sie Array, wenn die Liste leer ist. ID existiert möglicherweise nicht mehr auf der
# Welt; Dabei handelt es sich um Suchregeln, nicht um eine Liste sichtbarer Elemente.

SUB Main()
    # Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen
    # gelesen. Ein leeres Array bedeutet nicht, dass es keine benannten Regeln type/hue gibt.
    # items[i] – numerischer Wert serial. Hex wird nur für die Ausgabe verwendet. Die Schleife
    # greift nicht auf den letzten Index zu.

    # Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass es keine benannten Regeln type/hue gibt.
    VAR items = UO.GetIgnoreList()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass es keine benannten Regeln type/hue gibt.
- items[i] – numerischer Wert serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

### Überprüfen Sie den ersten Eintrag, bevor Sie ihn lesen

```vb
# Überprüfen Sie den ersten Eintrag, bevor Sie ihn lesen
#
# Zeigt bestimmte ID an, die über Ignore zum serial-Filter hinzugefügt wurden. Hilft zu prüfen,
# welche Artikel bereits bearbeitet wurden und von der erneuten Suche ausgeschlossen werden. Die
# benannten Regeln type/hue von AddIgnoreList sind in diesem Array nicht enthalten.
#
# Array<Integer> – serial aus der Ignore-Liste in aufsteigender numerischer Reihenfolge ID.
# Leeren Sie Array, wenn die Liste leer ist. ID existiert möglicherweise nicht mehr auf der
# Welt; Dabei handelt es sich um Suchregeln, nicht um eine Liste sichtbarer Elemente.

SUB Main()
    # Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen
    # gelesen. Ein leeres Array bedeutet nicht, dass es keine benannten Regeln type/hue gibt.
    # Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle
    # Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

    # Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass es keine benannten Regeln type/hue gibt.
    VAR items = UO.GetIgnoreList()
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

- Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass es keine benannten Regeln type/hue gibt.
- Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

---

[ru](API-UO-GetIgnoreList) · [en](API-UO-GetIgnoreList-en) · [uk](API-UO-GetIgnoreList-uk) · [de](API-UO-GetIgnoreList-de) · [fr](API-UO-GetIgnoreList-fr) · [it](API-UO-GetIgnoreList-it) · [es](API-UO-GetIgnoreList-es) · [zh-tw](API-UO-GetIgnoreList-zh-tw) · [ja](API-UO-GetIgnoreList-ja) · [ko](API-UO-GetIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
