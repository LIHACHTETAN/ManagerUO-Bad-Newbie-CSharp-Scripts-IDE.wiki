# UO.ClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Kopiert das Ergebnis des letzten lokalen ClientRequest* in ein Array.

## Genaue Syntax

```text
UO.ClientTargetResponse() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array von fünf Integer: [0]=serial Objekt (0 in Bodennähe/statisch), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Vor der Auswahl, nach dem Zurücksetzen durch eine neue Anfrage oder bei Abbruch oder ungeeigneter Auswahl wird ein leeres Array zurückgegeben. hue, map, statischer Layer-Index und land/static-Attribut fehlen. Dies ist kein Objekt mit benannten Feldern.

## Verhalten

- Beim Lesen wird das Ergebnis nicht verbraucht: Es kann erneut gelesen werden. Der neue ClientRequest* ersetzt es.
- Überprüfen Sie immer GetArrayLength(result)=5, bevor Sie auf Indizes zugreifen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Kopiert das Ergebnis des letzten lokalen ClientRequest* in ein Array. Zu diesem Zeitpunkt werden `ClientTargetResponse` aufgerufen. Beim Lesen wird das Ergebnis nicht verbraucht: Es kann erneut gelesen werden. Der neue ClientRequest* ersetzt es. Überprüfen Sie immer GetArrayLength(result)=5, bevor Sie auf Indizes zugreifen.

```csharp
case "clienttargetresponse":
                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponse

Die `ClientTargetResponse`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ClientTargetResponse`.

Ergebnis des externen Befehls: Array von fünf Integer: [0]=serial Objekt (0 in Bodennähe/statisch), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Vor der Auswahl, nach dem Zurücksetzen durch eine neue Anfrage oder bei Abbruch oder ungeeigneter Auswahl wird ein leeres Array zurückgegeben. hue, map, statischer Layer-Index und land/static-Attribut fehlen. Dies ist kein Objekt mit benannten Feldern.


## Beispiele

### Wählen Sie einen Gegenstand oder Charakter aus

```vb
# Wählen Sie einen Gegenstand oder Charakter aus
#
# Kopiert das Ergebnis des letzten lokalen ClientRequest* in ein Array.
#
# Array von fünf Integer: [0]=serial Objekt (0 in Bodennähe/statisch), [1]=graphic/type, [2]=X,
# [3]=Y, [4]=Z. Vor der Auswahl, nach dem Zurücksetzen durch eine neue Anfrage oder bei Abbruch
# oder ungeeigneter Auswahl wird ein leeres Array zurückgegeben. hue, map, statischer
# Layer-Index und land/static-Attribut fehlen. Dies ist kein Objekt mit benannten Feldern.

SUB Main()
    # 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige
    # Ergebnis zurück.
    # Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. result[0] – serial, nicht type.

    # 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
- Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. result[0] – serial, nicht type.

### Koordinaten der ausgewählten Kachel lesen

```vb
# Koordinaten der ausgewählten Kachel lesen
#
# Kopiert das Ergebnis des letzten lokalen ClientRequest* in ein Array.
#
# Array von fünf Integer: [0]=serial Objekt (0 in Bodennähe/statisch), [1]=graphic/type, [2]=X,
# [3]=Y, [4]=Z. Vor der Auswahl, nach dem Zurücksetzen durch eine neue Anfrage oder bei Abbruch
# oder ungeeigneter Auswahl wird ein leeres Array zurückgegeben. hue, map, statischer
# Layer-Index und land/static-Attribut fehlen. Dies ist kein Objekt mit benannten Feldern.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial result[0] ist gleich
    # 0.
    # Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen
    # Layer-Index.

    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial result[0] ist gleich 0.
    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial result[0] ist gleich 0.
- Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen Layer-Index.

### Abbrechen ist eine Antwort, aber kein Objekt

```vb
# Abbrechen ist eine Antwort, aber kein Objekt
#
# Kopiert das Ergebnis des letzten lokalen ClientRequest* in ein Array.
#
# Array von fünf Integer: [0]=serial Objekt (0 in Bodennähe/statisch), [1]=graphic/type, [2]=X,
# [3]=Y, [4]=Z. Vor der Auswahl, nach dem Zurücksetzen durch eine neue Anfrage oder bei Abbruch
# oder ungeeigneter Auswahl wird ein leeres Array zurückgegeben. hue, map, statischer
# Layer-Index und land/static-Attribut fehlen. Dies ist kein Objekt mit benannten Feldern.

SUB Main()
    # CancelTarget bricht die lokale Auswahl ab; callback gibt ein leeres Ergebnis zurück.
    # ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays ist 0. Greifen Sie nicht auf
    # result[0] zu, ohne die Länge zu überprüfen.

    # CancelTarget bricht die lokale Auswahl ab; callback gibt ein leeres Ergebnis zurück.
    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- CancelTarget bricht die lokale Auswahl ab; callback gibt ein leeres Ergebnis zurück.
- ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays ist 0. Greifen Sie nicht auf result[0] zu, ohne die Länge zu überprüfen.

---

[ru](API-UO-ClientTargetResponse) · [en](API-UO-ClientTargetResponse-en) · [uk](API-UO-ClientTargetResponse-uk) · [de](API-UO-ClientTargetResponse-de) · [fr](API-UO-ClientTargetResponse-fr) · [it](API-UO-ClientTargetResponse-it) · [es](API-UO-ClientTargetResponse-es) · [zh-tw](API-UO-ClientTargetResponse-zh-tw) · [ja](API-UO-ClientTargetResponse-ja) · [ko](API-UO-ClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
