# UO.TargetToTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Reagiert sofort mit Kachelkoordinaten auf ein bereits aktives Serverziel.

## Genaue Syntax

```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

## Parameter

- `Tile` — Graphic/type-Kachel, 0..65535, nicht serial. Null gibt ein Koordinatenziel ohne angegebene Grafik an.
- `X` — Weltkoordinate X auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `x` — Weltkoordinate X auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `Y` — Weltkoordinate Y auf der aktuellen Karte, 0..65535.
- `y` — Weltkoordinate Y auf der aktuellen Karte, 0..65535.
- `Z` — Die Höhe des Spielpunkts, für das Netzwerk target verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.
- `z` — Die Höhe des Spielpunkts, für das Netzwerk target verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

## Verhalten

- Ohne einen aktiven Server-Cursor erfolgt keine Aktion und es wird keine verzögerte Antwort erstellt. Zur vorbereitenden Vorbereitung verwenden Sie WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Lokale ClientRequest*- und andere callback-Visiere werden von diesem Befehl nicht verarbeitet.
- Ein Ziel mit graphic=0 erfordert ein Fadenkreuz; Das Objektvisier nimmt den Boden nicht an.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Reagiert sofort mit Kachelkoordinaten auf ein bereits aktives Serverziel.

Eingetragene Formulare:
```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

Ohne einen aktiven Server-Cursor erfolgt keine Aktion und es wird keine verzögerte Antwort erstellt. Zur vorbereitenden Vorbereitung verwenden Sie WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Getestetes Fragment C#:
```csharp
case "targettotile":
                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. TargetToTile

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Lokale ClientRequest*- und andere callback-Visiere werden von diesem Befehl nicht verarbeitet.

Getestetes Fragment C#:
```csharp
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>
        {
            if (_world.TargetManager.IsServerTarget)
                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TargetToTile`.

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.


## Beispiele

### Antwort auf offene Sicht

```vb
# Antwort auf offene Sicht
#
# Reagiert sofort mit Kachelkoordinaten auf ein bereits aktives Serverziel.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # Die Parameter stellen ein Beispiel für einen realen Punkt dar: Ersetzen Sie die Koordinaten und graphic durch die gewünschten Werte.
    # Der zukünftigen Bereichswarteschlange wird nichts hinzugefügt.

    IF UO.TargetPresent() THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Parameter stellen ein Beispiel für einen realen Punkt dar: Ersetzen Sie die Koordinaten und graphic durch die gewünschten Werte.
- Der zukünftigen Bereichswarteschlange wird nichts hinzugefügt.

### Warten Sie zunächst den Anblick ab

```vb
# Warten Sie zunächst den Anblick ab
#
# Reagiert sofort mit Kachelkoordinaten auf ein bereits aktives Serverziel.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # 3000 – maximale Wartezeit in Millisekunden; Die vom Anblick geforderte Aktion muss ausgeführt werden
    # früher.
    # Der Befehl wird erst aufgerufen, nachdem der Anblick erscheint; Die Spielaktion kann dann beendet werden
    # Serverausfall.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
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
# Reagiert sofort mit Kachelkoordinaten auf ein bereits aktives Serverziel.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # CancelTarget schließt den alten Bereich und löscht die Warteschlange.
    # In Ermangelung eines neuen Spielraums weckt die Herausforderung keine Vorfreude. Die Warteschlangenausgabe bleibt 0, wenn sie unterschiedlich ist
    # Das Skript hat daran nichts geändert.

    UO.CancelTarget()
    UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- CancelTarget schließt den alten Bereich und löscht die Warteschlange.
- In Ermangelung eines neuen Spielraums weckt die Herausforderung keine Vorfreude. Die Warteschlangenausgabe bleibt 0, es sei denn, ein anderes Skript hat sie geändert.

---

[ru](API-UO-TargetToTile) · [en](API-UO-TargetToTile-en) · [uk](API-UO-TargetToTile-uk) · [de](API-UO-TargetToTile-de) · [fr](API-UO-TargetToTile-fr) · [it](API-UO-TargetToTile-it) · [es](API-UO-TargetToTile-es) · [zh-tw](API-UO-TargetToTile-zh-tw) · [ja](API-UO-TargetToTile-ja) · [ko](API-UO-TargetToTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
