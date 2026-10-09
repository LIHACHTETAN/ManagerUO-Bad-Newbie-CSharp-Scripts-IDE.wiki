# UO.ClearBadObjectList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt alle type/hue/radius-Regeln, die von SetBadObject im aktuellen runtime hinzugefügt wurden.

## Genaue Syntax

```text
UO.ClearBadObjectList() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.

## Verhalten

- Es gibt keine Parameter. Ein erneuter Anruf, wenn die Liste leer ist, ist sicher.
- Reinigt weder SetBadLocation noch entfernt es natürliche Hindernisse. Eine neue Bewegungs- oder Pfadanforderung verwendet die gelöschte Liste; Die zuvor gestartete Route speichert einen eigenen Snapshot.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Entfernt alle type/hue/radius-Regeln, die von SetBadObject im aktuellen runtime hinzugefügt wurden. Der Status von `BadObjects` wird gelesen oder geändert. Es gibt keine Parameter. Ein erneuter Anruf, wenn die Liste leer ist, ist sicher. Reinigt SetBadLocation nicht und entfernt keine natürlichen Hindernisse. Eine neue Bewegungs- oder Pfadanforderung verwendet die gelöschte Liste; Die zuvor gestartete Route speichert einen eigenen Snapshot.

```csharp
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.


## Beispiele

### Artikelregeln zurücksetzen

```vb
# Artikelregeln zurücksetzen
#
# Entfernt alle type/hue/radius-Regeln, die von SetBadObject im aktuellen runtime hinzugefügt
# wurden.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht
# true/false und nicht die Anzahl der Schritte.

SUB Main()
    # Es gibt keine Argumente; Der Anruf wird auf einer separaten Leitung aufgezeichnet.
    # Es gibt kein Ergebnis true/false und es gibt keine Anzahl gelöschter Regeln.

    # Es gibt keine Argumente; Der Anruf wird auf einer separaten Leitung aufgezeichnet.
    UO.ClearBadObjectList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente; Der Anruf wird auf einer separaten Leitung aufgezeichnet.
- Es gibt kein Ergebnis true/false und es gibt keine Anzahl gelöschter Regeln.

### Regelsatz ersetzen

```vb
# Regelsatz ersetzen
#
# Entfernt alle type/hue/radius-Regeln, die von SetBadObject im aktuellen runtime hinzugefügt
# wurden.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht
# true/false und nicht die Anzahl der Schritte.

SUB Main()
    # Nach dem Löschen wird nur type=0x398C einer beliebigen Farbe hinzugefügt.
    # Radius=2 eliminiert das Quadrat 5×5 um geeignete Elemente in der nächsten Route.

    # Nach dem Löschen wird nur type=0x398C einer beliebigen Farbe hinzugefügt.
    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, -1, 2)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nach dem Löschen wird nur type=0x398C einer beliebigen Farbe hinzugefügt.
- Radius=2 eliminiert das Quadrat 5×5 um geeignete Elemente in der nächsten Route.

### Berechnen Sie den Pfad neu, nachdem Sie die Anwendungsbeschränkungen vollständig zurückgesetzt haben

```vb
# Berechnen Sie den Pfad neu, nachdem Sie die Anwendungsbeschränkungen vollständig zurückgesetzt
# haben
#
# Entfernt alle type/hue/radius-Regeln, die von SetBadObject im aktuellen runtime hinzugefügt
# wurden.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht
# true/false und nicht die Anzahl der Schritte.

SUB Main()
    # Die beiden Listen sind unabhängig: Beide Befehle werden aufgerufen, um beide zurückzusetzen.
    # Die drei Quadrate im Osten sind ein Beispiel für ein Ziel. Passierbarkeit der Karte, Höhe und
    # Suchlimit bleiben erhalten; Ein leeres Array ist immer noch ein gültiges Ergebnis.

    # Die beiden Listen sind unabhängig: Beide Befehle werden aufgerufen, um beide zurückzusetzen.
    UO.ClearBadObjectList()
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die beiden Listen sind unabhängig: Beide Befehle werden aufgerufen, um beide zurückzusetzen.
- Die drei Quadrate im Osten sind ein Beispiel für ein Ziel. Passierbarkeit der Karte, Höhe und Suchlimit bleiben erhalten; Ein leeres Array ist immer noch ein gültiges Ergebnis.

---

[ru](API-UO-ClearBadObjectList) · [en](API-UO-ClearBadObjectList-en) · [uk](API-UO-ClearBadObjectList-uk) · [de](API-UO-ClearBadObjectList-de) · [fr](API-UO-ClearBadObjectList-fr) · [it](API-UO-ClearBadObjectList-it) · [es](API-UO-ClearBadObjectList-es) · [zh-tw](API-UO-ClearBadObjectList-zh-tw) · [ja](API-UO-ClearBadObjectList-ja) · [ko](API-UO-ClearBadObjectList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
