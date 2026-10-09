# UO.TargetToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Reagiert sofort auf ein bereits aktives Serverziel serial.

## Genaue Syntax

```text
UO.TargetToObject(ObjID:Any) -> Unit
```

## Parameter

- `ObjID` — Serial/ID eines Elements oder Zeichens, einer Zahl oder hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder der gespeicherte Name AddObject. Das ist nicht type. Überprüfen Sie Exists, bevor Sie auf ein benanntes Objekt einwirken. Ein nicht aufgelöster Alias ​​ergibt serial 0.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

## Verhalten

- Ohne einen aktiven Server-Cursor erfolgt keine Aktion und es wird keine verzögerte Antwort erstellt. Zur vorbereitenden Vorbereitung verwenden Sie WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Lokale ClientRequest*- und andere callback-Visiere werden von diesem Befehl nicht verarbeitet.
- Der Server bestimmt, ob das Ziel gültig ist. Für serial, das nicht im Speicher ist, wird ID mit null Grafik-/Koordinatenfeldern gesendet.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Reagiert sofort auf ein bereits aktives Serverziel serial.

Eingetragene Formulare:
```text
UO.TargetToObject(ObjID:Any) -> Unit
```

Ohne einen aktiven Server-Cursor erfolgt keine Aktion und es wird keine verzögerte Antwort erstellt. Zur vorbereitenden Vorbereitung verwenden Sie WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Getestetes Fragment C#:
```csharp
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. TargetToObject

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Lokale ClientRequest*- und andere callback-Visiere werden von diesem Befehl nicht verarbeitet.

Getestetes Fragment C#:
```csharp
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TargetToObject`.

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.


## Beispiele

### Antwort auf offene Sicht

```vb
# Antwort auf offene Sicht
#
# Reagiert sofort auf ein bereits aktives Serverziel serial.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # Die Parameter definieren das Zeichen selbst.
    # Der zukünftigen Bereichswarteschlange wird nichts hinzugefügt.

    IF UO.TargetPresent() THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Parameter definieren das Zeichen selbst.
- Der zukünftigen Bereichswarteschlange wird nichts hinzugefügt.

### Warten Sie zunächst den Anblick ab

```vb
# Warten Sie zunächst den Anblick ab
#
# Reagiert sofort auf ein bereits aktives Serverziel serial.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # 3000 – maximale Wartezeit in Millisekunden; Die vom Anblick geforderte Aktion muss ausgeführt werden
    # früher.
    # Der Befehl wird erst aufgerufen, nachdem der Anblick erscheint; Die Spielaktion kann dann beendet werden
    # Serverausfall.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 3000 – maximale Wartezeit in Millisekunden; Die Aktion, die die Sichtung angefordert hat, muss zuvor ausgeführt werden.
- Der Befehl wird erst aufgerufen, nachdem der Anblick erscheint; Die Spielaktion kann dann mit einem Serverausfall enden.

### Überprüfen Sie, ob eine verzögerte Antwort vorliegt

```vb
# Überprüfen Sie, ob eine verzögerte Antwort vorliegt
#
# Reagiert sofort auf ein bereits aktives Serverziel serial.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # CancelTarget schließt den alten Bereich und löscht die Warteschlange.
    # In Ermangelung eines neuen Spielraums weckt die Herausforderung keine Vorfreude. Die Warteschlangenausgabe bleibt 0, wenn sie unterschiedlich ist
    # Das Skript hat daran nichts geändert.

    UO.CancelTarget()
    UO.TargetToObject('self')
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- CancelTarget schließt den alten Bereich und löscht die Warteschlange.
- In Ermangelung eines neuen Spielraums weckt die Herausforderung keine Vorfreude. Die Warteschlangenausgabe bleibt 0, es sei denn, ein anderes Skript hat sie geändert.

---

[ru](API-UO-TargetToObject) · [en](API-UO-TargetToObject-en) · [uk](API-UO-TargetToObject-uk) · [de](API-UO-TargetToObject-de) · [fr](API-UO-TargetToObject-fr) · [it](API-UO-TargetToObject-it) · [es](API-UO-TargetToObject-es) · [zh-tw](API-UO-TargetToObject-zh-tw) · [ja](API-UO-TargetToObject-ja) · [ko](API-UO-TargetToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
