# UO.ClientTargetResponsePresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft, ob eine Antwort auf die letzte lokale Auswahlanforderung empfangen wurde.

## Genaue Syntax

```text
UO.ClientTargetResponsePresent() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer 1 – callback hat bereits geantwortet, einschließlich Stornierung; 0 – Neuauswahl ist noch nicht abgeschlossen. Der Wert 1 garantiert nicht die Existenz des Objekts: Bei Abbruch gibt ClientTargetResponse ein leeres Array zurück.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Bedeutet nicht das Vorhandensein einer Serveransicht und beschreibt nicht die WaitTarget-Warteschlange.
- Durch das Lesen des Ergebnisses wird dieses Flag nicht gelöscht. es wird beim nächsten ClientRequest* zurückgesetzt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Überprüft, ob eine Antwort auf die letzte lokale Auswahlanforderung empfangen wurde. Zu diesem Zeitpunkt werden `ClientTargetResponsePresent` aufgerufen. Bedeutet nicht das Vorhandensein einer Serveransicht und beschreibt nicht die WaitTarget-Warteschlange. Durch das Lesen des Ergebnisses wird dieses Flag nicht gelöscht. es wird beim nächsten ClientRequest* zurückgesetzt.

```csharp
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponsePresent

Die `ClientTargetResponsePresent`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ClientTargetResponsePresent`.

Ergebnis des externen Befehls: Integer 1 - callback hat bereits geantwortet, inklusive Abbruch; 0 – Neuauswahl ist noch nicht abgeschlossen. Der Wert 1 garantiert nicht die Existenz des Objekts: Bei Abbruch gibt ClientTargetResponse ein leeres Array zurück.


## Beispiele

### Wählen Sie einen Gegenstand oder Charakter aus

```vb
# Wählen Sie einen Gegenstand oder Charakter aus
#
# Überprüft, ob eine Antwort auf die letzte lokale Auswahlanforderung empfangen wurde.
#
# Integer 1 – callback hat bereits geantwortet, einschließlich Stornierung; 0 – Neuauswahl ist
# noch nicht abgeschlossen. Der Wert 1 garantiert nicht die Existenz des Objekts: Bei Abbruch
# gibt ClientTargetResponse ein leeres Array zurück.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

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
# Überprüft, ob eine Antwort auf die letzte lokale Auswahlanforderung empfangen wurde.
#
# Integer 1 – callback hat bereits geantwortet, einschließlich Stornierung; 0 – Neuauswahl ist
# noch nicht abgeschlossen. Der Wert 1 garantiert nicht die Existenz des Objekts: Bei Abbruch
# gibt ClientTargetResponse ein leeres Array zurück.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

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
# Überprüft, ob eine Antwort auf die letzte lokale Auswahlanforderung empfangen wurde.
#
# Integer 1 – callback hat bereits geantwortet, einschließlich Stornierung; 0 – Neuauswahl ist
# noch nicht abgeschlossen. Der Wert 1 garantiert nicht die Existenz des Objekts: Bei Abbruch
# gibt ClientTargetResponse ein leeres Array zurück.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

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

[ru](API-UO-ClientTargetResponsePresent) · [en](API-UO-ClientTargetResponsePresent-en) · [uk](API-UO-ClientTargetResponsePresent-uk) · [de](API-UO-ClientTargetResponsePresent-de) · [fr](API-UO-ClientTargetResponsePresent-fr) · [it](API-UO-ClientTargetResponsePresent-it) · [es](API-UO-ClientTargetResponsePresent-es) · [zh-tw](API-UO-ClientTargetResponsePresent-zh-tw) · [ja](API-UO-ClientTargetResponsePresent-ja) · [ko](API-UO-ClientTargetResponsePresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
