# UO.GumpExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft das Vorhandensein von Server-Gump mithilfe eines Selektors oder des genauen Paars serial/GumpID.

## Genaue Syntax

```text
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
UO.GumpExists(id:Any) -> Integer
```

## Parameter

- `id` — Form mit einem Argument: numerisch serial, GumpID oder Index mit 0. -1 wählt hier nicht den letzten Gump aus.
- `firstId` — Form mit zwei Argumenten: numerisches 32-Bit serial, einschließlich negativem Integer mit höchstwertigem Bit.
- `secondId` — Form mit zwei Argumenten: genaues 32-Bit GumpID. 0 ist die genaue Zahl, nicht wildcard. Nur -1 wechselt zurück zur Einzelargumentprüfung. firstId als serial/GumpID/index.

## Rückgabewert

Integer — 1, wenn das entsprechende Fenster jetzt existiert; Ansonsten 0. Gibt keinen Index, serial oder Anzahl der Übereinstimmungen zurück.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Die Prüfung wählt kein Fenster aus und reserviert es auch nicht. Das ID-Paar wird als Ganzes geprüft; ID mit dem höchstwertigen Bit deaktiviert den Filter nicht.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. GumpExists

Überprüft das Vorhandensein von Server-Gump mithilfe eines Selektors oder des genauen Paars serial/GumpID.

Eingetragene Formulare:
```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```

Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

Getestetes Fragment C#:
```csharp
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GumpExists`.

#### 2. GumpExists

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die Prüfung wählt kein Fenster aus und reserviert es auch nicht. Das ID-Paar wird als Ganzes geprüft; ID mit dem höchstwertigen Bit deaktiviert den Filter nicht.

Getestetes Fragment C#:
```csharp
public int GumpExists(InjectionValue firstId, InjectionValue secondId)
            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GumpExists`.

#### 3. GumpExists

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die Prüfung wählt kein Fenster aus und reserviert es auch nicht. Das ID-Paar wird als Ganzes geprüft; ID mit dem höchstwertigen Bit deaktiviert den Filter nicht.

Getestetes Fragment C#:
```csharp
public int GumpExists(int firstId, int secondId) => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (secondId != -1)
            {
                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;
            }
            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)
                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GumpExists`.

Integer — 1, wenn das entsprechende Fenster jetzt existiert; Ansonsten 0. Gibt keinen Index, serial oder Anzahl der Übereinstimmungen zurück.


## Beispiele

### Überprüfen Sie das bekannte ID

```vb
# Überprüfen Sie das bekannte ID
#
# Überprüft das Vorhandensein von Server-Gump mithilfe eines Selektors oder des genauen Paars serial/GumpID.
#
# Integer — 1, wenn das entsprechende Fenster jetzt existiert; Ansonsten 0. Gibt keinen Index zurück
# serial oder Anzahl der Übereinstimmungen.

SUB Main()
    # 0x87654321 – das gewünschte GumpID oder serial. Ein Argument unterscheidet nicht zwischen diesen ID-Räumen.

    VAR exists = UO.GumpExists(0x87654321)
    UO.Print(STR(exists))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x87654321 – das gewünschte GumpID oder serial. Ein Argument unterscheidet nicht zwischen diesen ID-Räumen.

### Überprüfen Sie das genaue Paar

```vb
# Überprüfen Sie das genaue Paar
#
# Überprüft das Vorhandensein von Server-Gump mithilfe eines Selektors oder des genauen Paars serial/GumpID.
#
# Integer — 1, wenn das entsprechende Fenster jetzt existiert; Ansonsten 0. Gibt keinen Index zurück
# serial oder Anzahl der Übereinstimmungen.

SUB Main()
    # Die erste Nummer ist serial, die zweite ist GumpID. Beides ist im signierten Integer negativ, aber der Vergleich
    # speichert alle 32-Bits.

    VAR exists = UO.GumpExists(0x87654321, 0x98765432)
    IF exists THEN
        UO.Print('Matching pair exists')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die erste Nummer ist serial, die zweite ist GumpID. Beide sind im vorzeichenbehafteten Integer negativ, aber beim Vergleich bleiben alle 32-Bits erhalten.

### Überprüfen Sie gespeicherte IDs

```vb
# Überprüfen Sie gespeicherte IDs
#
# Überprüft das Vorhandensein von Server-Gump mithilfe eines Selektors oder des genauen Paars serial/GumpID.
#
# Integer — 1, wenn das entsprechende Fenster jetzt existiert; Ansonsten 0. Gibt keinen Index zurück
# serial oder Anzahl der Übereinstimmungen.

SUB Main()
    # info[0]/info[1] gehören zum selben Bild. exists=1 bedeutet, dass das Paar jetzt verfügbar ist; wieder
    # Ein geöffnetes Fenster mit demselben Paar unterscheidet sich nicht vom vorherigen.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR exists = UO.GumpExists(info[0], info[1])
        UO.Print(STR(exists))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- info[0]/info[1] gehören zum selben Bild. exists=1 bedeutet, dass das Paar jetzt verfügbar ist; Ein erneut geöffnetes Fenster mit demselben Paar unterscheidet sich nicht vom vorherigen.

---

[ru](API-UO-GumpExists) · [en](API-UO-GumpExists-en) · [uk](API-UO-GumpExists-uk) · [de](API-UO-GumpExists-de) · [fr](API-UO-GumpExists-fr) · [it](API-UO-GumpExists-it) · [es](API-UO-GumpExists-es) · [zh-tw](API-UO-GumpExists-zh-tw) · [ja](API-UO-GumpExists-ja) · [ko](API-UO-GumpExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
