# UO.IsNpc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft, ob das Objekt mobile: NPC, ein Monster oder ein Spielercharakter einschließlich self ist.

## Genaue Syntax

```text
UO.IsNpc() -> Integer
UO.IsNpc(ObjID:Any) -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
```

## Parameter

- `id` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Nur für IsNpc ist auch eine Form ohne Argumente registriert: self wird verwendet.
- `ObjID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Der nicht angegebene Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target. Nur für IsNpc ist auch eine Form ohne Argumente registriert: self wird verwendet.

## Rückgabewert

Integer 1 – geladen, nicht gelöscht mobile. Integer 0 ist ein Element, das serial unbekannt ist, oder ein Remote-Objekt. Der Name IsNPC bedeutet nicht „nur Nicht-Spieler-Charakter“: Auch der eigene Charakter und andere Spieler geben 1.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- IsNpc und IsNPC haben denselben Namen, Groß- und Kleinschreibung wird nicht beachtet. Dieses Ergebnis kann den Spieler nicht zuverlässig von NPC unterscheiden; Die Regeln für diese Unterscheidung hängen vom Server ab.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. IsNpc

Überprüft, ob das Objekt mobile: NPC, ein Monster oder ein Spielercharakter einschließlich self ist.

Eingetragene Formulare:
```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
public int IsNpc() => IsNpc(bridge.Self);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `IsNpc`.

#### 2. IsNpc

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
public int IsNpc(string id) => IsNpc(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `IsNpc`.

#### 3. IsNpc

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

IsNpc und IsNPC haben denselben Namen, Groß- und Kleinschreibung wird nicht beachtet. Dieses Ergebnis kann den Spieler nicht zuverlässig von NPC unterscheiden; Die Regeln für diese Unterscheidung hängen vom Server ab.

Getestetes Fragment C#:
```csharp
public int IsNpc(int id) => bridge.IsNpc(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `IsNpc`.

#### 4. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

IsNpc und IsNPC haben denselben Namen, Groß- und Kleinschreibung wird nicht beachtet. Dieses Ergebnis kann den Spieler nicht zuverlässig von NPC unterscheiden; Die Regeln für diese Unterscheidung hängen vom Server ab.

Getestetes Fragment C#:
```csharp
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 5. IsNpc

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

IsNpc und IsNPC haben denselben Namen, Groß- und Kleinschreibung wird nicht beachtet. Dieses Ergebnis kann den Spieler nicht zuverlässig von NPC unterscheiden; Die Regeln für diese Unterscheidung hängen vom Server ab.

Getestetes Fragment C#:
```csharp
public int IsNpc(int id) => Invoke(() =>
            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsNpc`.

Integer 1 – geladen, nicht gelöscht mobile. Integer 0 ist ein Element, das serial unbekannt ist, oder ein Remote-Objekt. Der Name IsNPC bedeutet nicht „nur Nicht-Spieler-Charakter“: Auch der eigene Charakter und andere Spieler geben 1.


## Beispiele

### Überprüfe deinen eigenen Charakter

```vb
# Überprüfe deinen eigenen Charakter
#
# Überprüft, ob das Objekt mobile: NPC, ein Monster oder ein Spielercharakter einschließlich self ist.
#
# Integer 1 – geladen, nicht gelöscht mobile. Integer 0 – Element unbekannt für serial oder
# entferntes Objekt. Der Name IsNPC bedeutet nicht „nur Nicht-Spieler-Charakter“: eigener Charakter
# und andere Spieler geben auch 1.

SUB Main()
    # Leere Klammern wählen self aus. mobile ist das Zeichen 1/0, nicht das Zeichen serial.
    # Dieses Team schließt seinen Charakter nicht aus.

    VAR mobile = UO.IsNpc()
    IF mobile THEN
        UO.Print('Self is a loaded mobile')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Leere Klammern wählen self aus. mobile ist das Zeichen 1/0, nicht das Zeichen serial.
- Dieses Team schließt seinen Charakter nicht aus.

### Unterscheiden Sie zwischen mobile, einem Objekt und einem unbekannten Ziel

```vb
# Unterscheiden Sie zwischen mobile, einem Objekt und einem unbekannten Ziel
#
# Überprüft, ob das Objekt mobile: NPC, ein Monster oder ein Spielercharakter einschließlich self ist.
#
# Integer 1 – geladen, nicht gelöscht mobile. Integer 0 – Element unbekannt für serial oder
# entferntes Objekt. Der Name IsNPC bedeutet nicht „nur Nicht-Spieler-Charakter“: eigener Charakter
# und andere Spieler geben auch 1.

SUB Main()
    # lasttarget muss im Voraus ausgewählt werden. Exists trennt zunächst das unbekannte Objekt.
    # Die zweite Prüfung erhält serial target. Der Spieler wird nicht als Feind eingestuft.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) = 0 THEN
        UO.Print('Target is not loaded')
    ELSE
        IF UO.IsNPC(target) THEN
            UO.Print('Mobile: NPC or player')
        ELSE
            UO.Print('Loaded item')
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- lasttarget muss im Voraus ausgewählt werden. Exists trennt zunächst das unbekannte Objekt.
- Die zweite Prüfung erhält serial target. Der Spieler wird nicht als Feind eingestuft.

### Nur Treffer von mobile lesen

```vb
# Nur Treffer von mobile lesen
#
# Überprüft, ob das Objekt mobile: NPC, ein Monster oder ein Spielercharakter einschließlich self ist.
#
# Integer 1 – geladen, nicht gelöscht mobile. Integer 0 – Element unbekannt für serial oder
# entferntes Objekt. Der Name IsNPC bedeutet nicht „nur Nicht-Spieler-Charakter“: eigener Charakter
# und andere Spieler geben auch 1.

SUB Main()
    # Zunächst wird der Objekttyp geprüft, anschließend werden die dem Client bekannten Felder HP gelesen.
    # Die Treffer anderer Personen können vom Server normalisiert werden. IsNpc fordert keinen vollständigen Status an.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR hits = UO.GetHP(target)
        VAR maximum = UO.GetMaxHP(target)
        UO.Print('Known hits: ' + STR(hits) + '/' + STR(maximum))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zunächst wird der Objekttyp geprüft, anschließend werden die dem Client bekannten Felder HP gelesen.
- Die Treffer anderer Personen können vom Server normalisiert werden. IsNpc fordert keinen vollständigen Status an.

---

[ru](API-UO-IsNpc) · [en](API-UO-IsNpc-en) · [uk](API-UO-IsNpc-uk) · [de](API-UO-IsNpc-de) · [fr](API-UO-IsNpc-fr) · [it](API-UO-IsNpc-it) · [es](API-UO-IsNpc-es) · [zh-tw](API-UO-IsNpc-zh-tw) · [ja](API-UO-IsNpc-ja) · [ko](API-UO-IsNpc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
