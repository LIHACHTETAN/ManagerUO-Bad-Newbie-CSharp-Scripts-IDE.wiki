# UO.WaitTargetObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bereitet eine oder zwei aufeinanderfolgende serial-Antworten auf Server-Antworten vor.

## Genaue Syntax

```text
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
UO.WaitTargetObject(id:String) -> Unit
```

## Parameter

- `id` — Serial/ID eines Elements oder Zeichens, einer Zahl oder hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder der gespeicherte Name AddObject. Das ist nicht type. Überprüfen Sie Exists, bevor Sie auf ein benanntes Objekt einwirken. Ein nicht aufgelöster Alias ​​ergibt serial 0. Ein einzelnes Argument spezifiziert ein Ziel. Die numerischen und Zeichenfolgenformen aktualisieren TicksTarget auf die gleiche Weise.
- `ObjID` — Serial/ID eines Elements oder Zeichens, einer Zahl oder hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder der gespeicherte Name AddObject. Das ist nicht type. Überprüfen Sie Exists, bevor Sie auf ein benanntes Objekt einwirken. Ein nicht aufgelöster Alias ​​ergibt serial 0. Ein einzelnes Argument spezifiziert ein Ziel. Die numerischen und Zeichenfolgenformen aktualisieren TicksTarget auf die gleiche Weise.
- `id1` — Serial/ID eines Elements oder Zeichens, einer Zahl oder hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder der gespeicherte Name AddObject. Das ist nicht type. Überprüfen Sie Exists, bevor Sie auf ein benanntes Objekt einwirken. Ein nicht aufgelöster Alias ​​ergibt serial 0. Das erste Ziel des Formulars besteht aus zwei Zeilen.
- `id2` — Serial/ID eines Elements oder Zeichens, einer Zahl oder hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder der gespeicherte Name AddObject. Das ist nicht type. Überprüfen Sie Exists, bevor Sie auf ein benanntes Objekt einwirken. Ein nicht aufgelöster Alias ​​ergibt serial 0. Der zweite Zweck des Formulars besteht darin, zwei Zeilen zu verwenden. gilt für den nächsten Einzelbereich.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

## Verhalten

- Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.
- Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; Lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.
- CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.
- Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WaitTargetObject

Bereitet eine oder zwei aufeinanderfolgende serial-Antworten auf Server-Antworten vor.

Eingetragene Formulare:
```text
UO.WaitTargetObject(id:String) -> Unit
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
```

Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.

Getestetes Fragment C#:
```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetObject`.

#### 2. WaitTargetObject

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; Lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.

Getestetes Fragment C#:
```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetObject`.

#### 3. WaitTargetObject

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.

Getestetes Fragment C#:
```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetObject`.

#### 4. WaitTargetObject

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

Getestetes Fragment C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetObject`.

#### 5. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

Getestetes Fragment C#:
```csharp
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 6. WaitTargetObject

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

Getestetes Fragment C#:
```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetObject`.

#### 7. WaitTargetObject

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

Getestetes Fragment C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetObject`.

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.


## Beispiele

### Wählen Sie sich selbst für eine Fertigkeit aus

```vb
# Wählen Sie sich selbst für eine Fertigkeit aus
#
# Bereitet eine oder zwei aufeinanderfolgende serial-Antworten auf Server-Antworten vor.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # id="self" - serial deines Charakters. CancelWaitTarget entfernt zuvor vorbereitete Antworten.
    # UseSkill fordert einen Skill an; Sein Servervisier erhält ein vorbereitetes Ziel.

    UO.CancelWaitTarget()
    UO.WaitTargetObject('self')
    UO.UseSkill('Anatomy')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- id="self" - serial deines Charakters. CancelWaitTarget entfernt zuvor vorbereitete Antworten.
- UseSkill fordert einen Skill an; Sein Servervisier erhält ein vorbereitetes Ziel.

### Wählen Sie ein bekanntes Objekt anhand der numerischen serial aus

```vb
# Wählen Sie ein bekanntes Objekt anhand der numerischen serial aus
#
# Bereitet eine oder zwei aufeinanderfolgende serial-Antworten auf Server-Antworten vor.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # objectId – Beispiel serial: durch Ihr eigenes ersetzen. Dies ist nicht graphic/type.
    # Hier wurde gerade das Ziel vorbereitet. Der nächste Schritt des Skripts sollte eine Aktion aufrufen
    # Ich erwarte wirklich target.

    VAR objectId = 0x40001234
    IF UO.Exists(objectId) THEN
        UO.WaitTargetObject(objectId)
        UO.Print('Object target prepared')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- objectId – Beispiel serial: durch Ihr eigenes ersetzen. Dies ist nicht graphic/type.
- Hier wurde gerade das Ziel vorbereitet. Der nächste Schritt im Skript sollte die Aktion aufrufen, die tatsächlich target erwartet.

### Zwei Sehenswürdigkeiten: erstes Objekt und zweites Objekt

```vb
# Zwei Sehenswürdigkeiten: erstes Objekt und zweites Objekt
#
# Bereitet eine oder zwei aufeinanderfolgende serial-Antworten auf Server-Antworten vor.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # source und destination sind vordefinierte Namen von AddObject. GetSerial gibt die Zeilen zurück
    # passend für Form id1/id2.
    # Der erste Server-Sicht verwendet first, der zweite - second. Nur für Action zu zweit geeignet
    # sequentielle Sehenswürdigkeiten; Löschen Sie ein unnötiges zweites Ziel, bevor Sie eine weitere Aktion ausführen.

    VAR first = UO.GetSerial('source')
    VAR second = UO.GetSerial('destination')
    IF UO.Exists(first) AND UO.Exists(second) THEN
        UO.CancelWaitTarget()
        UO.WaitTargetObject(first, second)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- source und destination sind vordefinierte Namen von AddObject. GetSerial gibt Zeilen zurück, die für die Form id1/id2 geeignet sind.
- Der erste Server-Sicht verwendet first, der zweite - second. Nur für Action mit zwei aufeinanderfolgenden Visierungen geeignet; Löschen Sie ein unnötiges zweites Ziel, bevor Sie eine weitere Aktion ausführen.

---

[ru](API-UO-WaitTargetObject) · [en](API-UO-WaitTargetObject-en) · [uk](API-UO-WaitTargetObject-uk) · [de](API-UO-WaitTargetObject-de) · [fr](API-UO-WaitTargetObject-fr) · [it](API-UO-WaitTargetObject-it) · [es](API-UO-WaitTargetObject-es) · [zh-tw](API-UO-WaitTargetObject-zh-tw) · [ja](API-UO-WaitTargetObject-ja) · [ko](API-UO-WaitTargetObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
