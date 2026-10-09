# UO.IsWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft die Kampfhaltung von mobile.

## Genaue Syntax

```text
UO.IsWarMode(ObjID:Any) -> Integer
```

## Parameter

- `id` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.
- `ObjID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.
- `MobID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.

## Rückgabewert

Integer 1 – geladenes mobile hat das Attribut InWarMode. Integer 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft die Kampfhaltung von mobile.

Eingetragene Formulare:
```text
UO.IsWarMode(ObjID:Any) -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. WarMode

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
public void WarMode(int mode) => bridge.WarMode(mode);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WarMode`.

#### 3. WarMode

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

Getestetes Fragment C#:
```csharp
public int WarMode() => bridge.WarMode();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WarMode`.

#### 4. IsWarMode

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

Getestetes Fragment C#:
```csharp
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsWarMode`.

#### 5. WarMode

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

Getestetes Fragment C#:
```csharp
public void WarMode(int mode) => Invoke(() =>
        {
            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))
            {
                GameActions.ToggleWarMode(_world.Player);
            }
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WarMode`.

#### 6. WarMode

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

Getestetes Fragment C#:
```csharp
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WarMode`.

Integer 1 – geladenes mobile hat das Attribut InWarMode. Integer 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.


## Beispiele

### Überprüfen Sie Ihren eigenen Zustand

```vb
# Überprüfen Sie Ihren eigenen Zustand
#
# Überprüft die Kampfhaltung von mobile.
#
# Integer 1 – geladenes mobile hat das Attribut InWarMode. Integer 0 - kein Zeichen,
# Das Objekt ist nicht mobile, unbekannt oder gelöscht. Sagt nicht, wen der Charakter angreift oder
# schaltet den Kampfmodus ein. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

SUB Main()
    # Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
    # Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Den Modus eines anderen lesen
    # durch die vom Server empfangenen Daten begrenzt.

    VAR state = UO.IsWarMode('self')
    IF state THEN
        UO.Print('Combat stance is active')
    ELSE
        UO.Print('Combat stance is inactive')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
- Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

### Überprüfen Sie die ausgewählten mobile

```vb
# Überprüfen Sie die ausgewählten mobile
#
# Überprüft die Kampfhaltung von mobile.
#
# Integer 1 – geladenes mobile hat das Attribut InWarMode. Integer 0 - kein Zeichen,
# Das Objekt ist nicht mobile, unbekannt oder gelöscht. Sagt nicht, wen der Charakter angreift oder
# schaltet den Kampfmodus ein. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

SUB Main()
    # IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial, keinen Live-Link
    # zum sich ändernden lasttarget.
    # Das Ergebnis bezieht sich auf das Feld InWarMode. Die Daten werden erst nach Erhalt aktualisiert
    # entsprechenden Status durch den Client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsWarMode(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial und keinen Live-Link zu einem sich ändernden lasttarget.
- Das Ergebnis bezieht sich auf das Feld InWarMode. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

### Vergleichen Sie den Zustand vor und nach der Pause

```vb
# Vergleichen Sie den Zustand vor und nach der Pause
#
# Überprüft die Kampfhaltung von mobile.
#
# Integer 1 – geladenes mobile hat das Attribut InWarMode. Integer 0 - kein Zeichen,
# Das Objekt ist nicht mobile, unbekannt oder gelöscht. Sagt nicht, wen der Charakter angreift oder
# schaltet den Kampfmodus ein. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

SUB Main()
    # WAIT(500) – Pause in Millisekunden. Anschließend wird separat überprüft, ob mobile noch vorhanden ist.
    # Zwei Fotos werden verglichen. Zwischenänderungen können übersehen werden und es ist nicht kontinuierlich
    # Abonnement für Serverereignisse.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsWarMode(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsWarMode(target)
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

[ru](API-UO-IsWarMode) · [en](API-UO-IsWarMode-en) · [uk](API-UO-IsWarMode-uk) · [de](API-UO-IsWarMode-de) · [fr](API-UO-IsWarMode-fr) · [it](API-UO-IsWarMode-it) · [es](API-UO-IsWarMode-es) · [zh-tw](API-UO-IsWarMode-zh-tw) · [ja](API-UO-IsWarMode-ja) · [ko](API-UO-IsWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
