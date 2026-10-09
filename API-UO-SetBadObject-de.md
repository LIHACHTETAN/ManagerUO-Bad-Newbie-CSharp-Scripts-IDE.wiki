# UO.SetBadObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schließt die folgenden Routen aus und fragt die Pfade von Zellen um geladene Weltobjekte ab, die von graphic und hue ausgewählt wurden.

## Genaue Syntax

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

## Parameter

- `ObjType` — Graphic/type Artikel, 0..65535. 0xFFFF oder -1 erlaubt jeden Typ. Dies ist kein serial einer bestimmten Instanz.
- `Color` — Hue-Artikel, 0..65535. 0xFFFF oder -1 erlaubt jede Farbe; 0 bedeutet genau hue 0.
- `Radius` — Radius in Zellen, einschließlich 0..255. 0 schließt eine Artikelzelle aus. R schließt das Quadrat max(abs(dx),abs(dy)) <= R um ihn herum aus, einschließlich der diagonalen Quadrate.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.

## Verhalten

- Parameter sind erforderlich. Ein ungeeigneter Bereich führt eher zu einem Skriptfehler als zu einer stillen Abschneidung der Zahl.
- Die Regeln werden im aktuellen runtime zusammengefasst. Matching-Regeln werden kombiniert: Der größte Radius wird auf ein Element angewendet. ClearBadObjectList entfernt alle diese Regeln.
- Berücksichtigt werden geladene dynamische Elemente mit Container=0, einschließlich der für den Kunden verfügbaren Türen. Elemente in Containern, NPC und Kartenstatiken werden von diesem Filter nicht ausgewählt. Für Zeichen verwenden Sie avoidMobiles, für einzelne Zellen - SetBadLocation.
- Wenn Sie MoveXY/NewMoveXY/MoveXYZ/PMove oder GetPathArray/GetPathArray3D starten, wird ein Snapshot der Regeln und Artikelpositionen erstellt. Weitere Änderungen an der Welt und der Liste ändern diesen Schnappschuss nicht; Ein neuer Start erhält neue Daten.
- Der Filter sendet nichts an den Server, zwingt den geschlossenen Container nicht zum Laden von Inhalten und verändert die manuelle Bewegung nicht. Die Regeln X/Y haben keine separate Einschränkung für Z.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Schließt die folgenden Routen aus und fragt die Pfade von Zellen um geladene Weltobjekte ab, die von graphic und hue ausgewählt wurden.

Eingetragene Formulare:
```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

Parameter sind erforderlich. Ein ungeeigneter Bereich führt eher zu einem Skriptfehler als zu einer stillen Abschneidung der Zahl.

Getestetes Fragment C#:
```csharp
case "setbadobject":
                {
                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);
                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");
                    state.BadObjects.Add(type + "," + hue + "," + radius);
                    return InjectionValue.Unit;
                }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ResolveType

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die Regeln sind im aktuellen runtime zusammengefasst. Matching-Regeln werden kombiniert: Der größte Radius wird auf ein Element angewendet. ClearBadObjectList entfernt alle diese Regeln.

Getestetes Fragment C#:
```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ResolveType`.

#### 3. ResolveType

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Es werden geladene dynamische Elemente mit Container=0 berücksichtigt, darunter auch für den Kunden zugängliche Türen. Elemente in Containern, NPC und Kartenstatiken werden von diesem Filter nicht ausgewählt. Für Zeichen verwenden Sie avoidMobiles, für einzelne Zellen - SetBadLocation.

Getestetes Fragment C#:
```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ResolveType`.

#### 4. ResolveType

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Wenn Sie MoveXY/NewMoveXY/MoveXYZ/PMove oder GetPathArray/GetPathArray3D starten, wird ein Snapshot der Regeln und Artikelpositionen erstellt. Weitere Änderungen an der Welt und der Liste ändern diesen Schnappschuss nicht; Ein neuer Start erhält neue Daten.

Getestetes Fragment C#:
```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ResolveType`.

#### 5. IsTargeting

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der Filter sendet nichts an den Server, zwingt den geschlossenen Container nicht zum Laden von Inhalten und verändert die manuelle Bewegung nicht. Die Regeln X/Y haben keine separate Einschränkung für Z.

Getestetes Fragment C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsTargeting`.

#### 6. GetWaitTargetQueue

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der Filter sendet nichts an den Server, zwingt den geschlossenen Container nicht zum Laden von Inhalten und verändert die manuelle Bewegung nicht. Die Regeln X/Y haben keine separate Einschränkung für Z.

Getestetes Fragment C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetWaitTargetQueue`.

#### 7. CancelTarget

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der Filter sendet nichts an den Server, zwingt den geschlossenen Container nicht zum Laden von Inhalten und verändert die manuelle Bewegung nicht. Die Regeln X/Y haben keine separate Einschränkung für Z.

Getestetes Fragment C#:
```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CancelTarget`.

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.


## Beispiele

### Objekte eines bestimmten Typs umgehen

```vb
# Objekte eines bestimmten Typs umgehen
#
# Schließt die folgenden Routen aus und fragt die Pfade von Zellen um geladene Weltobjekte ab,
# ausgewählt durch graphic und hue.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # ObjType=0x398C – Beispiel graphic: Ersetzen Sie es durch die Art des Hindernisses auf Ihrem Server. Color=0xFFFF
    # wählt eine beliebige Farbe; Radius=1 eliminiert das Quadrat 3×3 um jedes passende Element.
    # NewMoveXY geht fünf Zellen nach Osten, mit exaktem X/Y, zu Fuß, ohne callback und mit timeout=5000
    # Frau. ok=1 bedeutet das Erreichen des Ziels; 0 bestätigt die Umgehung nicht.

    UO.SetBadObject(0x398C, 0xFFFF, 1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 0, 5000)
    UO.Print(STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjType=0x398C – Beispiel graphic: Ersetzen Sie es durch die Art des Hindernisses auf Ihrem Server. Color=0xFFFF wählt eine beliebige Farbe aus; Radius=1 eliminiert das Quadrat 3×3 um jedes passende Element.
- NewMoveXY geht fünf Zellen nach Osten, mit exaktem X/Y, zu Fuß, ohne callback und mit timeout=5000 ms. ok=1 bedeutet das Erreichen des Ziels; 0 bestätigt die Umgehung nicht.

### Überprüfen Sie den Pfad mit exakter Farbe ohne Bewegung

```vb
# Überprüfen Sie den Pfad mit exakter Farbe ohne Bewegung
#
# Schließt die folgenden Routen aus und fragt die Pfade von Zellen um geladene Weltobjekte ab,
# ausgewählt durch graphic und hue.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # Color=0x0044 wählt nur dieses hue aus und Radius=0 schließt nur die Zelle aus, die vom Element belegt ist.
    # ClearBadObjectList entfernt die vorherigen Typ- und Farbregeln.
    # GetPathArray gibt die Datensätze [x,y,z] zurück, einschließlich der Herkunft. Ein leeres Array bedeutet
    # Fehlen eines vollständigen Pfads unter den aktuellen Einschränkungen. Der Charakter bleibt an Ort und Stelle.

    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, 0x0044, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    UO.Print("Path records: " + STR(GetArrayLength(path)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Color=0x0044 wählt nur dieses hue aus und Radius=0 schließt nur die Zelle aus, die vom Element belegt ist. ClearBadObjectList entfernt die bisherigen Typ- und Farbregeln.
- GetPathArray gibt die Datensätze [x,y,z] zurück, einschließlich der Herkunft. Ein leeres Array bedeutet, dass angesichts der aktuellen Einschränkungen kein vollständiger Pfad vorhanden ist. Der Charakter bleibt an Ort und Stelle.

### Zellen aller Objekte in der Welt vorübergehend ausschließen

```vb
# Zellen aller Objekte in der Welt vorübergehend ausschließen
#
# Schließt die folgenden Routen aus und fragt die Pfade von Zellen um geladene Weltobjekte ab,
# ausgewählt durch graphic und hue.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # ObjType=-1 und Color=-1 – beide wildcard. Radius=0 schließt Zellen aller geladenen Elemente aus
    # Welt, aber nicht NPC und nicht der Inhalt der Taschen.
    # Die Bereinigung gilt für zukünftige Anfragen. Der bereits empfangene path wird gespeichert; Dies ist ein Array von Koordinaten und
    # nicht aktive Route.

    UO.SetBadObject(-1, -1, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.ClearBadObjectList()
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjType=-1 und Color=-1 – beide wildcard. Radius=0 schließt die Zellen aller geladenen Weltgegenstände aus, nicht jedoch NPC und nicht den Inhalt der Taschen.
- Die Bereinigung gilt für zukünftige Anfragen. Der bereits empfangene path wird gespeichert; Dies ist ein Array von Koordinaten, nicht die aktive Route.

---

[ru](API-UO-SetBadObject) · [en](API-UO-SetBadObject-en) · [uk](API-UO-SetBadObject-uk) · [de](API-UO-SetBadObject-de) · [fr](API-UO-SetBadObject-fr) · [it](API-UO-SetBadObject-it) · [es](API-UO-SetBadObject-es) · [zh-tw](API-UO-SetBadObject-zh-tw) · [ja](API-UO-SetBadObject-ja) · [ko](API-UO-SetBadObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
