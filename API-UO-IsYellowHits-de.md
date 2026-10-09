# UO.IsYellowHits

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft das gelbe Gesundheitsbalken-Flag mobile.

## Genaue Syntax

```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

## Parameter

- `id` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.
- `ObjID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.
- `MobID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.

## Rückgabewert

Integer 1 – geladenes mobile hat das Attribut IsYellowHits. Integer 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist eine Server-/kompatible Flagge, keine IDE-Themenfarbe oder eine HP-Menge. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server zeigt den Schutz möglicherweise anders an.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Dies ist eine Server-/kompatible Flagge, keine IDE-Designfarbe oder HP-Menge. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server zeigt den Schutz möglicherweise anders an.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft das gelbe Gesundheitsbalken-Flag mobile.

Eingetragene Formulare:
```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetYellowBar

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetYellowBar`.

Integer 1 – geladenes mobile hat das Attribut IsYellowHits. Integer 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist eine Server-/kompatible Flagge, keine IDE-Themenfarbe oder eine HP-Menge. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server zeigt den Schutz möglicherweise anders an.


## Beispiele

### Überprüfen Sie Ihren eigenen Zustand

```vb
# Überprüfen Sie Ihren eigenen Zustand
#
# Überprüft das gelbe Gesundheitsbalken-Flag mobile.
#
# Integer 1 – geladenes mobile hat das Attribut IsYellowHits. Integer 0 - kein Zeichen,
# Das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist eine Server-/kompatible Flagge, keine Farbe
# Themen IDE und nicht Menge HP. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server kann dies tun
# Schutz anders bezeichnen.

SUB Main()
    # Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
    # Dies ist eine Server-/kompatible Flagge, keine IDE-Designfarbe oder HP-Menge. Keine Flagge
    # weist auf eine Schwachstelle hin: Der Server zeigt den Schutz möglicherweise anders an.

    VAR state = UO.IsYellowHits('self')
    VAR hp = UO.GetHP('self')
    UO.Print('Yellow flag: ' + STR(state))
    UO.Print('Known HP: ' + STR(hp))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
- Dies ist eine Server-/kompatible Flagge, keine IDE-Designfarbe oder HP-Menge. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server zeigt den Schutz möglicherweise anders an.

### Überprüfen Sie die ausgewählten mobile

```vb
# Überprüfen Sie die ausgewählten mobile
#
# Überprüft das gelbe Gesundheitsbalken-Flag mobile.
#
# Integer 1 – geladenes mobile hat das Attribut IsYellowHits. Integer 0 - kein Zeichen,
# Das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist eine Server-/kompatible Flagge, keine Farbe
# Themen IDE und nicht Menge HP. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server kann dies tun
# Schutz anders bezeichnen.

SUB Main()
    # IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial, keinen Live-Link
    # zum sich ändernden lasttarget.
    # Das Ergebnis bezieht sich auf das Feld IsYellowHits. Die Daten werden erst nach Erhalt aktualisiert
    # entsprechenden Status durch den Client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsYellowHits(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial und keinen Live-Link zu einem sich ändernden lasttarget.
- Das Ergebnis bezieht sich auf das Feld IsYellowHits. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

### Vergleichen Sie den Zustand vor und nach der Pause

```vb
# Vergleichen Sie den Zustand vor und nach der Pause
#
# Überprüft das gelbe Gesundheitsbalken-Flag mobile.
#
# Integer 1 – geladenes mobile hat das Attribut IsYellowHits. Integer 0 - kein Zeichen,
# Das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist eine Server-/kompatible Flagge, keine Farbe
# Themen IDE und nicht Menge HP. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server kann dies tun
# Schutz anders bezeichnen.

SUB Main()
    # WAIT(500) – Pause in Millisekunden. Anschließend wird separat überprüft, ob mobile noch vorhanden ist.
    # Zwei Fotos werden verglichen. Zwischenänderungen können übersehen werden und es ist nicht kontinuierlich
    # Abonnement für Serverereignisse.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsYellowHits(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsYellowHits(target)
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

[ru](API-UO-IsYellowHits) · [en](API-UO-IsYellowHits-en) · [uk](API-UO-IsYellowHits-uk) · [de](API-UO-IsYellowHits-de) · [fr](API-UO-IsYellowHits-fr) · [it](API-UO-IsYellowHits-it) · [es](API-UO-IsYellowHits-es) · [zh-tw](API-UO-IsYellowHits-zh-tw) · [ja](API-UO-IsYellowHits-ja) · [ko](API-UO-IsYellowHits-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
