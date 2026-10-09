# UO.IsRunning

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft das Laufflag in der letzten bekannten Richtung mobile.

## Genaue Syntax

```text
UO.IsRunning(ObjID:Any) -> Integer
```

## Parameter

- `id` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.
- `ObjID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.
- `MobID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.

## Rückgabewert

Integer 1 – geladenes mobile hat das Attribut Direction.Running. Integer 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft das Laufflag in der letzten bekannten Richtung mobile.

Eingetragene Formulare:
```text
UO.IsRunning(ObjID:Any) -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetRun

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetRun`.

Integer 1 – geladenes mobile hat das Attribut Direction.Running. Integer 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().


## Beispiele

### Überprüfen Sie Ihren eigenen Zustand

```vb
# Überprüfen Sie Ihren eigenen Zustand
#
# Überprüft das Laufflag in der letzten bekannten Richtung mobile.
#
# Integer 1 – geladenes mobile hat das Attribut Direction.Running. Integer 0 - sign
# fehlt, Objekt ist nicht mobile, unbekannt oder gelöscht. Die letzte Flagge des Laufs kann
# nach dem Anhalten speichern. Dabei handelt es sich nicht um Streckenaktivität, weder um Geschwindigkeit noch um Menge
# verbleibende Schritte. Um self zu verschieben, verwenden Sie auch Moving().

SUB Main()
    # Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
    # Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Dabei handelt es sich nicht um Streckenaktivität, nicht um Geschwindigkeit
    # und nicht die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

    VAR state = UO.IsRunning('self')
    VAR moving = UO.Moving()
    UO.Print('Running flag: ' + STR(state))
    UO.Print('Self movement active: ' + STR(moving))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
- Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

### Überprüfen Sie die ausgewählten mobile

```vb
# Überprüfen Sie die ausgewählten mobile
#
# Überprüft das Laufflag in der letzten bekannten Richtung mobile.
#
# Integer 1 – geladenes mobile hat das Attribut Direction.Running. Integer 0 - sign
# fehlt, Objekt ist nicht mobile, unbekannt oder gelöscht. Die letzte Flagge des Laufs kann
# nach dem Anhalten speichern. Dabei handelt es sich nicht um Streckenaktivität, weder um Geschwindigkeit noch um Menge
# verbleibende Schritte. Um self zu verschieben, verwenden Sie auch Moving().

SUB Main()
    # IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial, keinen Live-Link
    # zum sich ändernden lasttarget.
    # Das Ergebnis bezieht sich auf das Feld Direction.Running. Die Daten werden erst nach Erhalt aktualisiert
    # entsprechenden Status durch den Client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsRunning(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial und keinen Live-Link zu einem sich ändernden lasttarget.
- Das Ergebnis bezieht sich auf das Feld Direction.Running. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

### Vergleichen Sie den Zustand vor und nach der Pause

```vb
# Vergleichen Sie den Zustand vor und nach der Pause
#
# Überprüft das Laufflag in der letzten bekannten Richtung mobile.
#
# Integer 1 – geladenes mobile hat das Attribut Direction.Running. Integer 0 - sign
# fehlt, Objekt ist nicht mobile, unbekannt oder gelöscht. Die letzte Flagge des Laufs kann
# nach dem Anhalten speichern. Dabei handelt es sich nicht um Streckenaktivität, weder um Geschwindigkeit noch um Menge
# verbleibende Schritte. Um self zu verschieben, verwenden Sie auch Moving().

SUB Main()
    # WAIT(500) – Pause in Millisekunden. Anschließend wird separat überprüft, ob mobile noch vorhanden ist.
    # Zwei Fotos werden verglichen. Zwischenänderungen können übersehen werden und es ist nicht kontinuierlich
    # Abonnement für Serverereignisse.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsRunning(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsRunning(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WAIT(500) – Pause in Millisekunden. Anschließend wird separat überprüft, ob mobile noch vorhanden ist.
- Zwei Fotos werden verglichen. Zwischenänderungen können unter Umständen übersehen werden und es handelt sich hierbei nicht um ein fortlaufendes Abonnement von Serverereignissen.

---

[ru](API-UO-IsRunning) · [en](API-UO-IsRunning-en) · [uk](API-UO-IsRunning-uk) · [de](API-UO-IsRunning-de) · [fr](API-UO-IsRunning-fr) · [it](API-UO-IsRunning-it) · [es](API-UO-IsRunning-es) · [zh-tw](API-UO-IsRunning-zh-tw) · [ja](API-UO-IsRunning-ja) · [ko](API-UO-IsRunning-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
