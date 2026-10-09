# UO.IsHouse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft das multi-Attribut eines geladenen Objekts: ein Haus, ein Schiff oder eine andere Struktur mit mehreren Kacheln.

## Genaue Syntax

```text
UO.IsHouse(ObjID:Any) -> Integer
```

## Parameter

- `ObjID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target.

## Rückgabewert

Integer 1 ist ein Gegenstand mit der Eigenschaft IsMulti. Integer 0 ist ein reguläres Element, mobile ist ein unbekanntes oder entferntes Objekt. Der Name beschränkt das Ergebnis nicht auf Häuser: Ein Schiff kann auch 1 geben. Das Team gibt keinen Hausbesitzer, keine Region oder kein Gebiet zurück.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft das multi-Attribut eines geladenen Objekts: ein Haus, ein Schiff oder eine andere Struktur mit mehreren Kacheln.

Eingetragene Formulare:
```text
UO.IsHouse(ObjID:Any) -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. IsHouse

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsHouse`.

Integer 1 ist ein Gegenstand mit der Eigenschaft IsMulti. Integer 0 ist ein reguläres Element, mobile ist ein unbekanntes oder entferntes Objekt. Der Name beschränkt das Ergebnis nicht auf Häuser: Ein Schiff kann auch 1 geben. Das Team gibt keinen Hausbesitzer, keine Region oder kein Gebiet zurück.


## Beispiele

### Überprüfen Sie das ausgewählte Design

```vb
# Überprüfen Sie das ausgewählte Design
#
# Überprüft das multi-Attribut eines geladenen Objekts: Haus, Schiff oder andere Mehrkacheln
# Entwürfe.
#
# Integer 1 ist ein Gegenstand mit der Eigenschaft IsMulti. Integer 0 – häufiger Gegenstand, mobile, unbekannt oder
# entferntes Objekt. Der Name beschränkt das Ergebnis nicht auf Häuser: Ein Schiff kann auch 1 geben.
# Das Team gibt keinen Hausbesitzer, keine Region oder kein Gebiet zurück.

SUB Main()
    # target sollte serial des Objekts multi enthalten, nicht graphic einer separaten Wand.
    # 1 bedeutet Klasse multi; Dies ist kein Beweis dafür, dass es sich bei dem Bauwerk um ein Wohngebäude handelt.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsHouse(target) THEN
        UO.Print('Loaded multi structure')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- target sollte serial des Objekts multi enthalten, nicht graphic einer separaten Wand.
- 1 bedeutet Klasse multi; Dies ist kein Beweis dafür, dass es sich bei dem Bauwerk um ein Wohngebäude handelt.

### Trennen Sie multi von einem regulären Artikel

```vb
# Trennen Sie multi von einem regulären Artikel
#
# Überprüft das multi-Attribut eines geladenen Objekts: Haus, Schiff oder andere Mehrkacheln
# Entwürfe.
#
# Integer 1 ist ein Gegenstand mit der Eigenschaft IsMulti. Integer 0 – häufiger Gegenstand, mobile, unbekannt oder
# entferntes Objekt. Der Name beschränkt das Ergebnis nicht auf Häuser: Ein Schiff kann auch 1 geben.
# Das Team gibt keinen Hausbesitzer, keine Region oder kein Gebiet zurück.

SUB Main()
    # Zuerst wird die Anwesenheit geprüft, dann wird mobile ausgeschlossen.
    # Eine Null ohne Exists könnte bedeuten, dass es sich nicht um ein gewöhnliches Objekt handelt, sondern um kein Objekt.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        IF UO.IsNpc(target) = 0 THEN
            IF UO.IsHouse(target) THEN
                UO.Print('Multi')
            ELSE
                UO.Print('Ordinary item')
            END IF
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zuerst wird die Anwesenheit geprüft, dann wird mobile ausgeschlossen.
- Eine Null ohne Exists könnte bedeuten, dass es sich nicht um ein gewöhnliches Objekt handelt, sondern um kein Objekt.

### Verwechseln Sie die Position des Charakters nicht mit dem Hausobjekt

```vb
# Verwechseln Sie die Position des Charakters nicht mit dem Hausobjekt
#
# Überprüft das multi-Attribut eines geladenen Objekts: Haus, Schiff oder andere Mehrkacheln
# Entwürfe.
#
# Integer 1 ist ein Gegenstand mit der Eigenschaft IsMulti. Integer 0 – häufiger Gegenstand, mobile, unbekannt oder
# entferntes Objekt. Der Name beschränkt das Ergebnis nicht auf Häuser: Ein Schiff kann auch 1 geben.
# Das Team gibt keinen Hausbesitzer, keine Region oder kein Gebiet zurück.

SUB Main()
    # self - mobile, sodass das erste Ergebnis auch innerhalb des Hauses gleich 0 ist.
    # Um ein Design zu testen, übergeben Sie sein eigenes serial; Das Team sucht nicht nach einem Haus in der Nähe
    # Charakter.

    VAR selfIsMulti = UO.IsHouse('self')
    VAR selectedIsMulti = UO.IsHouse('lasttarget')
    UO.Print('Self: ' + STR(selfIsMulti))
    UO.Print('Selected object: ' + STR(selectedIsMulti))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- self - mobile, sodass das erste Ergebnis auch innerhalb des Hauses gleich 0 ist.
- Um ein Design zu testen, übergeben Sie sein eigenes serial; Das Team sucht nicht nach einem Haus rund um den Charakter.

---

[ru](API-UO-IsHouse) · [en](API-UO-IsHouse-en) · [uk](API-UO-IsHouse-uk) · [de](API-UO-IsHouse-de) · [fr](API-UO-IsHouse-fr) · [it](API-UO-IsHouse-it) · [es](API-UO-IsHouse-es) · [zh-tw](API-UO-IsHouse-zh-tw) · [ja](API-UO-IsHouse-ja) · [ko](API-UO-IsHouse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
