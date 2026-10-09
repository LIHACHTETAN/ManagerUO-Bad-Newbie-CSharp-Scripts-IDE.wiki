# UO.WaitForClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Wartet auf den Abschluss der lokalen Auswahl ClientRequestObjectTarget/ClientRequestTileTarget.

## Genaue Syntax

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

## Parameter

- `MaxWaitTimeMS` — Maximale Zeit in Millisekunden. 0 und negative Werte geben einen Scheck aus, ohne auf unbestimmte Zeit warten zu müssen.

## Rückgabewert

Integer 1 – eine Antwort wurde bereits empfangen, einschließlich Stornierung; 0 – Timeout ist abgelaufen. Überprüfen Sie für 1 weiterhin die Länge von ClientTargetResponse. Bei 0 wird der Cursor selbst nicht automatisch geschlossen.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das Warten erfolgt im Skript-Thread in Abständen von bis zu 25 ms und wird durch Stoppen des Skripts unterbrochen.
- Ohne das vorherige ClientRequest* startet keine neue Auswahl.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Wartet auf den Abschluss der lokalen Auswahl ClientRequestObjectTarget/ClientRequestTileTarget.

Eingetragene Formulare:
```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

Das Warten erfolgt im Skript-Thread in Abständen von bis zu 25 ms und wird durch Stoppen des Skripts unterbrochen.

Getestetes Fragment C#:
```csharp
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. WaitForClientTargetResponse

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Ohne den bisherigen ClientRequest* startet eine neue Selektion nicht.

Getestetes Fragment C#:
```csharp
public int WaitForClientTargetResponse(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (_clientTargetResponsePresent) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitForClientTargetResponse`.

Integer 1 – eine Antwort wurde bereits empfangen, einschließlich Stornierung; 0 – Timeout ist abgelaufen. Überprüfen Sie für 1 weiterhin die Länge von ClientTargetResponse. Bei 0 wird der Cursor selbst nicht automatisch geschlossen.


## Beispiele

### Wählen Sie einen Gegenstand oder Charakter aus

```vb
# Wählen Sie einen Gegenstand oder Charakter aus
#
# Wartet auf den Abschluss der lokalen Auswahl ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 – eine Antwort wurde bereits empfangen, einschließlich Stornierung; 0 – Timeout ist abgelaufen. Bei 1 ist das alles das Gleiche
# Überprüfen Sie die Länge ClientTargetResponse. Bei 0 wird der Cursor selbst nicht automatisch geschlossen.

SUB Main()
    # 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
    # Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. result[0] – serial, nicht type.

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
# Wartet auf den Abschluss der lokalen Auswahl ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 – eine Antwort wurde bereits empfangen, einschließlich Stornierung; 0 – Timeout ist abgelaufen. Bei 1 ist das alles das Gleiche
# Überprüfen Sie die Länge ClientTargetResponse. Bei 0 wird der Cursor selbst nicht automatisch geschlossen.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial result[0] ist gleich 0.
    # Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen Layer-Index.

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
# Wartet auf den Abschluss der lokalen Auswahl ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 – eine Antwort wurde bereits empfangen, einschließlich Stornierung; 0 – Timeout ist abgelaufen. Bei 1 ist das alles das Gleiche
# Überprüfen Sie die Länge ClientTargetResponse. Bei 0 wird der Cursor selbst nicht automatisch geschlossen.

SUB Main()
    # CancelTarget bricht die lokale Auswahl ab; callback gibt ein leeres Ergebnis zurück.
    # ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays ist 0. Greifen Sie nicht ohne auf result[0] zu
    # Längenkontrollen.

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

[ru](API-UO-WaitForClientTargetResponse) · [en](API-UO-WaitForClientTargetResponse-en) · [uk](API-UO-WaitForClientTargetResponse-uk) · [de](API-UO-WaitForClientTargetResponse-de) · [fr](API-UO-WaitForClientTargetResponse-fr) · [it](API-UO-WaitForClientTargetResponse-it) · [es](API-UO-WaitForClientTargetResponse-es) · [zh-tw](API-UO-WaitForClientTargetResponse-zh-tw) · [ja](API-UO-WaitForClientTargetResponse-ja) · [ko](API-UO-WaitForClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
