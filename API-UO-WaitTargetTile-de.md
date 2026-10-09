# UO.WaitTargetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bereitet ein Koordinatenziel mit optionalen Kachelgrafiken vor.

## Genaue Syntax

```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
```

## Parameter

- `selector` — Nur in der Form mit einem Argument: der Zeichenfolge "lasttile", die den gespeicherten Punkt wiederholt.
- `type` — Graphic/type-Kachel, 0..65535, nicht serial. Null gibt ein Koordinatenziel ohne angegebene Grafik an. Präsens in Form mit vier Argumenten; in der Form x/y/z ist gleich 0.
- `X` — Weltkoordinate X auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `x` — Weltkoordinate X auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `Y` — Weltkoordinate Y auf der aktuellen Karte, 0..65535.
- `y` — Weltkoordinate Y auf der aktuellen Karte, 0..65535.
- `Z` — Die Höhe des Spielpunkts, für das Netzwerk target verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.
- `z` — Die Höhe des Spielpunkts, für das Netzwerk target verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

## Verhalten

- Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.
- Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; Lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.
- CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.
- Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WaitTargetTile

Bereitet ein Koordinatenziel mit optionalen Kachelgrafiken vor.

Eingetragene Formulare:
```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
```

Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.

Getestetes Fragment C#:
```csharp
public void WaitTargetTile(InjectionValue selector)
        {
            string name = selector.Kind == InjectionValueKind.String
                ? (selector.String ?? string.Empty).Trim()
                : string.Empty;
            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");

            int[] tile = bridge.LastTile() ?? Array.Empty<int>();
            if (tile.Length < 4)
            {
                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");
                bridge.CancelNextTarget();
                return;
            }
            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);
            ticksTarget = Timer();
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetTile`.

#### 2. WaitTargetTile

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; Lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.

Getestetes Fragment C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetTile`.

#### 3. WaitTargetTile

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.

Getestetes Fragment C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetTile`.

#### 4. LastTile

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

Getestetes Fragment C#:
```csharp
public int[] LastTile() => Invoke(() =>
        {
            LastTargetInfo info = _world.TargetManager.LastTargetInfo;
            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `LastTile`.

#### 5. CancelNextTarget

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

Getestetes Fragment C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CancelNextTarget`.

#### 6. WaitTargetTile

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

Getestetes Fragment C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetTile`.

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.


## Beispiele

### Koordinaten ohne graphic

```vb
# Koordinaten ohne graphic
#
# Bereitet ein Koordinatenziel mit optionalen Kachelgrafiken vor.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # x=1445, y=1690, z=0; das fehlende type ist gleich 0.
    # Das ist der Sinn der Welt. Der Befehl bewegt den Charakter nicht und platziert den Gegenstand nicht im Gump.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(1445, 1690, 0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- x=1445, y=1690, z=0; das fehlende type ist gleich 0.
- Das ist der Sinn der Welt. Der Befehl bewegt den Charakter nicht und platziert den Gegenstand nicht im Gump.

### Geben Sie die Kachel graphic explizit an

```vb
# Geben Sie die Kachel graphic explizit an
#
# Bereitet ein Koordinatenziel mit optionalen Kachelgrafiken vor.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # type=0x0CCA – Beispielgrafiken; Verwenden Sie den echten type der ausgewählten Kachel. x/y/z – seine Welt
    # Position.
    # Graphic und Koordinaten müssen das gewünschte Kartenobjekt beschreiben; Der Server prüft die Gültigkeit des Ziels.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- type=0x0CCA – Beispielgrafiken; Verwenden Sie den echten type der ausgewählten Kachel. x/y/z ist seine Weltposition.
- Graphic und Koordinaten müssen das gewünschte Kartenobjekt beschreiben; Der Server prüft die Gültigkeit des Ziels.

### Wiederholen Sie den gespeicherten Punkt des letzten target

```vb
# Wiederholen Sie den gespeicherten Punkt des letzten target
#
# Bereitet ein Koordinatenziel mit optionalen Kachelgrafiken vor.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # selector lässt nur zu, dass bei der Zeichenfolge lasttile die Groß-/Kleinschreibung nicht beachtet wird. Eine andere Zeichenfolge oder Zahl in
    # Formulare mit nur einem Argument verursachen einen Fehler.
    # Es werden die letzten Felder der Kachel in TargetManager verwendet. Vor der ersten Wahl können sie null sein:
    # Wählen Sie zunächst den gewünschten Punkt im Spiel aus. Mit drei oder vier Argumenten können Sie es explizit festlegen.

    UO.WaitTargetTile('lasttile')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- selector lässt nur zu, dass bei der Zeichenfolge lasttile die Groß-/Kleinschreibung nicht beachtet wird. Eine andere Zeichenfolge oder Zahl in Ein-Argument-Form verursacht einen Fehler.
- Es werden die letzten Felder der Kachel in TargetManager verwendet. Vor der ersten Wahl können sie Null sein: Wählen Sie zunächst den gewünschten Punkt im Spiel aus. Mit drei oder vier Argumenten können Sie es explizit festlegen.

---

[ru](API-UO-WaitTargetTile) · [en](API-UO-WaitTargetTile-en) · [uk](API-UO-WaitTargetTile-uk) · [de](API-UO-WaitTargetTile-de) · [fr](API-UO-WaitTargetTile-fr) · [it](API-UO-WaitTargetTile-it) · [es](API-UO-WaitTargetTile-es) · [zh-tw](API-UO-WaitTargetTile-zh-tw) · [ja](API-UO-WaitTargetTile-ja) · [ko](API-UO-WaitTargetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
