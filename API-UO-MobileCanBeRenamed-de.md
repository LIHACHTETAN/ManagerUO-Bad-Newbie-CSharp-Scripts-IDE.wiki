# UO.MobileCanBeRenamed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft das bekannte Zeichen des Clients für die Fähigkeit, mobile umzubenennen.

## Genaue Syntax

```text
UO.MobileCanBeRenamed(MobID:Any) -> Integer
```

## Parameter

- `id` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.
- `ObjID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.
- `MobID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Das Argument ist erforderlich; Geben Sie für sich selbst self weiter.

## Rückgabewert

Integer 1 – geladenes mobile hat das Attribut IsRenamable. Integer 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist die letzte Serverberechtigung, beispielsweise für ein Haustier. Der Befehl benennt das Objekt nicht um und garantiert nicht, dass eine nachfolgende Anfrage vom Server akzeptiert wird.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Dies ist die letzte Serverberechtigung, beispielsweise für ein Haustier. Der Befehl benennt das Objekt nicht um und garantiert nicht, dass eine nachfolgende Anfrage vom Server akzeptiert wird.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft das bekannte Zeichen des Clients für die Fähigkeit, mobile umzubenennen.

Eingetragene Formulare:
```text
UO.MobileCanBeRenamed(MobID:Any) -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. CanChangeName

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CanChangeName`.

Integer 1 – geladenes mobile hat das Attribut IsRenamable. Integer 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist die letzte Serverberechtigung, beispielsweise für ein Haustier. Der Befehl benennt das Objekt nicht um und garantiert nicht, dass eine nachfolgende Anfrage vom Server akzeptiert wird.


## Beispiele

### Überprüfen Sie Ihren eigenen Zustand

```vb
# Überprüfen Sie Ihren eigenen Zustand
#
# Überprüft das bekannte Zeichen des Clients für die Fähigkeit, mobile umzubenennen.
#
# Integer 1 – geladenes mobile hat das Attribut IsRenamable. Integer 0 - kein Zeichen,
# Das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist beispielsweise die letzte Serverberechtigung
# für ein Haustier. Der Befehl benennt das Objekt nicht um und garantiert nicht, dass eine nachfolgende Anfrage dies tut
# vom Server akzeptiert.

SUB Main()
    # Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
    # Dies ist die letzte Serverberechtigung, beispielsweise für ein Haustier. Der Befehl benennt das Objekt nicht um
    # garantiert nicht, dass eine spätere Anfrage vom Server akzeptiert wird.

    VAR state = UO.MobileCanBeRenamed('self')
    IF state THEN
        UO.Print('Rename permission flag is present')
    ELSE
        UO.Print('Rename permission flag is absent')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das self-Argument bestimmt eindeutig seinen Charakter. state – nur 1/0.
- Dies ist die letzte Serverberechtigung, beispielsweise für ein Haustier. Der Befehl benennt das Objekt nicht um und garantiert nicht, dass eine nachfolgende Anfrage vom Server akzeptiert wird.

### Überprüfen Sie die ausgewählten mobile

```vb
# Überprüfen Sie die ausgewählten mobile
#
# Überprüft das bekannte Zeichen des Clients für die Fähigkeit, mobile umzubenennen.
#
# Integer 1 – geladenes mobile hat das Attribut IsRenamable. Integer 0 - kein Zeichen,
# Das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist beispielsweise die letzte Serverberechtigung
# für ein Haustier. Der Befehl benennt das Objekt nicht um und garantiert nicht, dass eine nachfolgende Anfrage dies tut
# vom Server akzeptiert.

SUB Main()
    # IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial, keinen Live-Link
    # zum sich ändernden lasttarget.
    # Das Ergebnis bezieht sich auf das Feld IsRenamable. Die Daten werden erst nach Erhalt aktualisiert
    # entsprechenden Status durch den Client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.MobileCanBeRenamed(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- IsNpc schließt Artikel und unbekannte Objekte aus. target speichert einen serial und keinen Live-Link zu einem sich ändernden lasttarget.
- Das Ergebnis bezieht sich auf das Feld IsRenamable. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

### Vergleichen Sie den Zustand vor und nach der Pause

```vb
# Vergleichen Sie den Zustand vor und nach der Pause
#
# Überprüft das bekannte Zeichen des Clients für die Fähigkeit, mobile umzubenennen.
#
# Integer 1 – geladenes mobile hat das Attribut IsRenamable. Integer 0 - kein Zeichen,
# Das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist beispielsweise die letzte Serverberechtigung
# für ein Haustier. Der Befehl benennt das Objekt nicht um und garantiert nicht, dass eine nachfolgende Anfrage dies tut
# vom Server akzeptiert.

SUB Main()
    # WAIT(500) – Pause in Millisekunden. Anschließend wird separat überprüft, ob mobile noch vorhanden ist.
    # Zwei Fotos werden verglichen. Zwischenänderungen können übersehen werden und es ist nicht kontinuierlich
    # Abonnement für Serverereignisse.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.MobileCanBeRenamed(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.MobileCanBeRenamed(target)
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

[ru](API-UO-MobileCanBeRenamed) · [en](API-UO-MobileCanBeRenamed-en) · [uk](API-UO-MobileCanBeRenamed-uk) · [de](API-UO-MobileCanBeRenamed-de) · [fr](API-UO-MobileCanBeRenamed-fr) · [it](API-UO-MobileCanBeRenamed-it) · [es](API-UO-MobileCanBeRenamed-es) · [zh-tw](API-UO-MobileCanBeRenamed-zh-tw) · [ja](API-UO-MobileCanBeRenamed-ja) · [ko](API-UO-MobileCanBeRenamed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
