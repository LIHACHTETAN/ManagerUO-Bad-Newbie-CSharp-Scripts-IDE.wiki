# UO.GetLocked

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft die Lähmung von mobile.

## Genaue Syntax

```text
UO.GetLocked(id:Any) -> Integer
```

## Parameter

- `id` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.
- `ObjID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.
- `MobID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.

## Rückgabewert

Integer 1 – geladenes mobile hat das Attribut IsParalyzed. Integer 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Trotz des Namens Locked handelt es sich nicht um ein Brustschloss, einen zu sichernden Gegenstand oder einen Grund für die Unfähigkeit, sich zu bewegen. Es wird das gleiche Flag wie in Paralyzed gelesen.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Trotz des Namens Locked handelt es sich nicht um ein Brustschloss, einen zu sichernden Gegenstand oder einen Grund für die Unfähigkeit, sich zu bewegen. Es wird das gleiche Flag gelesen wie für Paralyzed.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetLocked

Überprüft die mobile-Lähmung. Zu diesem Zeitpunkt werden `GetLocked` aufgerufen. Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben. Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern. Trotz des Namens Locked handelt es sich nicht um ein Brustschloss, einen gesicherten Gegenstand oder einen Grund für die Unfähigkeit, sich zu bewegen. Es wird das gleiche Flag gelesen wie für Paralyzed.

```csharp
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetLocked`.

#### 2. GetLocked

Die `GetLocked`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLocked`.

Ergebnis des externen Befehls: Integer 1 - geladen mobile hat das Attribut IsParalyzed. Integer 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Trotz des Namens Locked handelt es sich nicht um ein Brustschloss, einen zu sichernden Gegenstand oder einen Grund für die Unfähigkeit, sich zu bewegen. Es wird das gleiche Flag wie in Paralyzed gelesen.


## Beispiele

### Überprüfen Sie Ihren eigenen Zustand

```vb
# Überprüfen Sie Ihren eigenen Zustand
#
# Überprüft die Lähmung von mobile.
#
# Integer 1 – geladenes mobile hat das Attribut IsParalyzed. Integer 0 – das Attribut fehlt, das
# Objekt ist nicht mobile, unbekannt oder gelöscht. Trotz des Namens Locked handelt es sich
# nicht um ein Brustschloss, einen zu sichernden Gegenstand oder einen Grund für die
# Unfähigkeit, sich zu bewegen. Es wird das gleiche Flag wie in Paralyzed gelesen.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
    # Trotz des Namens Locked handelt es sich nicht um ein Brustschloss, einen zu sichernden
    # Gegenstand oder einen Grund für die Unfähigkeit, sich zu bewegen. Es wird das gleiche Flag
    # gelesen wie für Paralyzed.

    # Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
    VAR state = UO.GetLocked('self')
    VAR paralyzed = UO.Paralyzed()
    UO.Print('GetLocked: ' + STR(state))
    UO.Print('Paralyzed: ' + STR(paralyzed))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
- Trotz des Namens Locked handelt es sich nicht um ein Brustschloss, einen zu sichernden Gegenstand oder einen Grund für die Unfähigkeit, sich zu bewegen. Es wird das gleiche Flag gelesen wie für Paralyzed.

### Überprüfen Sie die ausgewählten mobile

```vb
# Überprüfen Sie die ausgewählten mobile
#
# Überprüft die Lähmung von mobile.
#
# Integer 1 – geladenes mobile hat das Attribut IsParalyzed. Integer 0 – das Attribut fehlt, das
# Objekt ist nicht mobile, unbekannt oder gelöscht. Trotz des Namens Locked handelt es sich
# nicht um ein Brustschloss, einen zu sichernden Gegenstand oder einen Grund für die
# Unfähigkeit, sich zu bewegen. Es wird das gleiche Flag wie in Paralyzed gelesen.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial und keinen
    # Live-Link zu einem sich ändernden lasttarget.
    # Das Ergebnis bezieht sich auf das Feld IsParalyzed. Die Daten werden erst aktualisiert,
    # nachdem der Client den entsprechenden Status erhält.

    # IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial und keinen Live-Link zu einem sich ändernden lasttarget.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetLocked(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial und keinen Live-Link zu einem sich ändernden lasttarget.
- Das Ergebnis bezieht sich auf das Feld IsParalyzed. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

### Vergleichen Sie den Zustand vor und nach der Pause

```vb
# Vergleichen Sie den Zustand vor und nach der Pause
#
# Überprüft die Lähmung von mobile.
#
# Integer 1 – geladenes mobile hat das Attribut IsParalyzed. Integer 0 – das Attribut fehlt, das
# Objekt ist nicht mobile, unbekannt oder gelöscht. Trotz des Namens Locked handelt es sich
# nicht um ein Brustschloss, einen zu sichernden Gegenstand oder einen Grund für die
# Unfähigkeit, sich zu bewegen. Es wird das gleiche Flag wie in Paralyzed gelesen.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # WAIT(500) – Pause in Millisekunden. Anschließend wird separat überprüft, ob mobile noch
    # vorhanden ist.
    # Zwei Fotos werden verglichen. Zwischenänderungen können unter Umständen übersehen werden und
    # es handelt sich hierbei nicht um ein fortlaufendes Abonnement von Serverereignissen.

    # WAIT(500) – Pause in Millisekunden. Anschließend wird separat überprüft, ob mobile noch vorhanden ist.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.GetLocked(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetLocked(target)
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

[ru](API-UO-GetLocked) · [en](API-UO-GetLocked-en) · [uk](API-UO-GetLocked-uk) · [de](API-UO-GetLocked-de) · [fr](API-UO-GetLocked-fr) · [it](API-UO-GetLocked-it) · [es](API-UO-GetLocked-es) · [zh-tw](API-UO-GetLocked-zh-tw) · [ja](API-UO-GetLocked-ja) · [ko](API-UO-GetLocked-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
