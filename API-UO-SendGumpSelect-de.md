# UO.SendGumpSelect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet ButtonID für den ausgewählten Server-Gump.

## Genaue Syntax

```text
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
```

## Parameter

- `triggerId` — Integer oder numerische Zeichenfolge – Server ButtonID. 0 bedeutet normalerweise „Schließen/Fehler“, die genaue Aktion wird jedoch vom Server bestimmt. Ein sichtbares ButtonID im Baum ist nicht erforderlich.
- `gumpIndex` — Obligatorisch Integer ist der Index des aktiven Servers, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Bitte überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie fortfahren. Wird nur in der Form mit zwei Argumenten verwendet (gumpIndex, triggerId).
- `serial` — In Formen aus 3/4-Argumenten – numerisches 32-Bit serial. 0 oder -1 deaktiviert den serial-Filter; die restlichen Zahlen, auch die negativen mit dem höchstwertigen Bit, werden exakt verglichen.
- `gumpId` — In Formen aus 3/4-Argumenten – numerisches 32-Bit GumpID. 0 oder -1 deaktiviert den GumpID-Filter. Hex-Zeichenfolgen sind zulässig; Namen AddObject sind hier nicht erlaubt.
- `timeout` — Optionales viertes Argument, Integer Millisekunden, um auf ein passendes ID-Paar zu warten. Standardmäßig ist 0 ein sofortiger Versuch; negativ ist auf 0 beschränkt. Wiederholungstestintervall 20 ms.

## Rückgabewert

Integer – 1, wenn ein Live-Server-Gump gefunden wird und die Antwort aufgerufen wird; 0, wenn das Fenster nicht vor Ablauf des Timeouts gefunden wird. Gibt das ausgewählte ID nicht zurück und wartet nicht darauf, dass der Server das Ergebnis bestätigt.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ein Argument wählt den Gump aus, der zuvor von diesem Skript ausgewählt wurde; wenn es geschlossen/nicht ausgewählt ist – das letzte Element der aktuellen Liste. Zwei Argumente geben einen strikten Index an. Drei/Vier – ein Paar ID mit Filtern.
- Das Auswählen und Aufrufen einer Antwort erfolgt in einer Game-Thread-Anfrage. Das Warten wird durch Stoppen des Vorgangs abgebrochen. Verwechseln Sie eine direkte Serverantwort nicht mit einem Seitenwechsel: Für die Schaltfläche SwitchPage ist NumGumpButton erforderlich.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. SendGumpSelect

Sendet ButtonID für den ausgewählten Server-Gump.

Eingetragene Formulare:
```text
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
```

Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

Getestetes Fragment C#:
```csharp
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SendGumpSelect`.

#### 2. SendGumpSelect

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Ein Argument wählt den Gump aus, der zuvor von diesem Skript ausgewählt wurde; wenn es geschlossen/nicht ausgewählt ist – das letzte Element der aktuellen Liste. Zwei Argumente geben einen strikten Index an. Drei/vier – ein Paar ID mit Filtern.

Getestetes Fragment C#:
```csharp
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SendGumpSelect`.

#### 3. SendGumpSelect

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Auswählen und Aufrufen einer Antwort erfolgt in einer Game-Thread-Anfrage. Das Warten wird durch Stoppen des Vorgangs abgebrochen. Verwechseln Sie eine direkte Serverantwort nicht mit einem Seitenwechsel: Für die Schaltfläche SwitchPage ist NumGumpButton erforderlich.

Getestetes Fragment C#:
```csharp
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SendGumpSelect`.

#### 4. SendGumpSelect

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Auswählen und Aufrufen einer Antwort erfolgt in einer Game-Thread-Anfrage. Das Warten wird durch Stoppen des Vorgangs abgebrochen. Verwechseln Sie eine direkte Serverantwort nicht mit einem Seitenwechsel: Für die Schaltfläche SwitchPage ist NumGumpButton erforderlich.

Getestetes Fragment C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SendGumpSelect`.

#### 5. SendGumpSelect

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Auswählen und Aufrufen einer Antwort erfolgt in einer Game-Thread-Anfrage. Das Warten wird durch Stoppen des Vorgangs abgebrochen. Verwechseln Sie eine direkte Serverantwort nicht mit einem Seitenwechsel: Für die Schaltfläche SwitchPage ist NumGumpButton erforderlich.

Getestetes Fragment C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),
                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SendGumpSelect`.

#### 6. SendGumpSelect

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Auswählen und Aufrufen einer Antwort erfolgt in einer Game-Thread-Anfrage. Das Warten wird durch Stoppen des Vorgangs abgebrochen. Verwechseln Sie eine direkte Serverantwort nicht mit einem Seitenwechsel: Für die Schaltfläche SwitchPage ist NumGumpButton erforderlich.

Getestetes Fragment C#:
```csharp
public int SendGumpSelect(int triggerId) => Invoke(() =>
        {
            Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed
                ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault();
            return SendGumpButtonUnsafe(gump, triggerId, "no active server gump");
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SendGumpSelect`.

#### 7. SendGumpSelect

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Auswählen und Aufrufen einer Antwort erfolgt in einer Game-Thread-Anfrage. Das Warten wird durch Stoppen des Vorgangs abgebrochen. Verwechseln Sie eine direkte Serverantwort nicht mit einem Seitenwechsel: Für die Schaltfläche SwitchPage ist NumGumpButton erforderlich.

Getestetes Fragment C#:
```csharp
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);
            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SendGumpSelect`.

#### 8. SendGumpSelect

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Auswählen und Aufrufen einer Antwort erfolgt in einer Game-Thread-Anfrage. Das Warten wird durch Stoppen des Vorgangs abgebrochen. Verwechseln Sie eine direkte Serverantwort nicht mit einem Seitenwechsel: Für die Schaltfläche SwitchPage ist NumGumpButton erforderlich.

Getestetes Fragment C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId)
            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SendGumpSelect`.

#### 9. SendGumpSelect

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Auswählen und Aufrufen einer Antwort erfolgt in einer Game-Thread-Anfrage. Das Warten wird durch Stoppen des Vorgangs abgebrochen. Verwechseln Sie eine direkte Serverantwort nicht mit einem Seitenwechsel: Für die Schaltfläche SwitchPage ist NumGumpButton erforderlich.

Getestetes Fragment C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item =>
                    (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial))
                    && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty));
                if (sent != 0)
                    return sent;
                if (DateTime.UtcNow >= deadline)
                    break;
                Wait(20);
            }
            while (true);

            Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found");
            return 0;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SendGumpSelect`.

Integer – 1, wenn ein Live-Server-Gump gefunden wird und die Antwort aufgerufen wird; 0, wenn das Fenster nicht vor Ablauf des Timeouts gefunden wird. Gibt das ausgewählte ID nicht zurück und wartet nicht darauf, dass der Server das Ergebnis bestätigt.


## Beispiele

### Auf ausgewähltes Fenster antworten

```vb
# Auf ausgewähltes Fenster antworten
#
# Sendet ButtonID für den ausgewählten Server-Gump.
#
# Integer – 1, wenn ein Live-Server-Gump gefunden wird und die Antwort aufgerufen wird; 0, wenn das Fenster nicht gefunden wurde
# bevor die Wartezeit abläuft. Gibt das ausgewählte ID nicht zurück und wartet nicht darauf, dass der Server das Ergebnis bestätigt.

SUB Main()
    # SelectGump wählt Typ/serial 0x12345678 oder meldet Abwesenheit; 100 - ButtonID.
    # Wenn kein ausgewähltes Fenster mehr vorhanden ist, verwendet das Ein-Argument-Formular das letzte verfügbare Fenster. Für
    # Für eine strikte Identität verwenden Sie das Formular mit zwei ID.

    UO.SelectGump(0x12345678)
    VAR sent = UO.SendGumpSelect(100)
    UO.Print(STR(sent))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- SelectGump wählt Typ/serial 0x12345678 oder meldet Abwesenheit; 100 - ButtonID.
- Wenn kein ausgewähltes Fenster mehr vorhanden ist, verwendet das Ein-Argument-Formular das letzte verfügbare Fenster. Für eine strikte Identität verwenden Sie ein Formular mit zwei ID.

### Auf den ersten Eintrag in der Liste antworten

```vb
# Auf den ersten Eintrag in der Liste antworten
#
# Sendet ButtonID für den ausgewählten Server-Gump.
#
# Integer – 1, wenn ein Live-Server-Gump gefunden wird und die Antwort aufgerufen wird; 0, wenn das Fenster nicht gefunden wurde
# bevor die Wartezeit abläuft. Gibt das ausgewählte ID nicht zurück und wartet nicht darauf, dass der Server das Ergebnis bestätigt.

SUB Main()
    # 0 - Index, 100 - ButtonID. Dies ist nicht serial=0 und nicht GumpID=100.

    VAR sent = UO.SendGumpSelect(0, 100)
    IF sent = 0 THEN
        UO.Print('No gump at index zero')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 - Index, 100 - ButtonID. Dies ist nicht serial=0 und nicht GumpID=100.

### Antworten Sie speziell auf das Fenster vom Foto

```vb
# Antworten Sie speziell auf das Fenster vom Foto
#
# Sendet ButtonID für den ausgewählten Server-Gump.
#
# Integer – 1, wenn ein Live-Server-Gump gefunden wird und die Antwort aufgerufen wird; 0, wenn das Fenster nicht gefunden wurde
# bevor die Wartezeit abläuft. Gibt das ausgewählte ID nicht zurück und wartet nicht darauf, dass der Server das Ergebnis bestätigt.

SUB Main()
    # info[0] - serial, info[1] - GumpID, 100 - ButtonID. Durch Ändern des Index wird die Antwort nicht umgeleitet
    # an einen anderen Typ/Besitzer.
    # Serial/GumpID mit den Werten 0/-1 sind Filter ohne Einschränkung; identische Paare sind es nicht
    # zwischen wiedereröffneten Instanzen unterscheiden.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR sent = UO.SendGumpSelect(info[0], info[1], 100)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. Durch Ändern des Index wird die Antwort nicht an einen anderen Typ/Besitzer umgeleitet.
- Serial/GumpID mit den Werten 0/-1 sind Filter ohne Einschränkung; Identische Paare unterscheiden nicht erneut geöffnete Instanzen.

### Erwarten Sie einen bestimmten Typ

```vb
# Erwarten Sie einen bestimmten Typ
#
# Sendet ButtonID für den ausgewählten Server-Gump.
#
# Integer – 1, wenn ein Live-Server-Gump gefunden wird und die Antwort aufgerufen wird; 0, wenn das Fenster nicht gefunden wurde
# bevor die Wartezeit abläuft. Gibt das ausgewählte ID nicht zurück und wartet nicht darauf, dass der Server das Ergebnis bestätigt.

SUB Main()
    # 0 deaktiviert den serial-Filter; 0x87654321 – exaktes ID mit dem höchstwertigen Bit; 100 - Taste; 2000 —
    # maximale Wartezeit in ms. Wird nicht als unbedingtes wildcard verwendet.

    VAR sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000)
    UO.Print(STR(sent))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 deaktiviert den Filter serial; 0x87654321 – exaktes ID mit dem höchstwertigen Bit; 100 - Taste; 2000 – maximale Wartezeit in ms. Wird nicht als unbedingtes wildcard verwendet.

---

[ru](API-UO-SendGumpSelect) · [en](API-UO-SendGumpSelect-en) · [uk](API-UO-SendGumpSelect-uk) · [de](API-UO-SendGumpSelect-de) · [fr](API-UO-SendGumpSelect-fr) · [it](API-UO-SendGumpSelect-it) · [es](API-UO-SendGumpSelect-es) · [zh-tw](API-UO-SendGumpSelect-zh-tw) · [ja](API-UO-SendGumpSelect-ja) · [ko](API-UO-SendGumpSelect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
