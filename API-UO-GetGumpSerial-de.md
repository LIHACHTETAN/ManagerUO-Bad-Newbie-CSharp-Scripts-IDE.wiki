# UO.GetGumpSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest serial der Fensterinstanz/des Fensterbesitzers anhand des Server-Gump-Index.

## Genaue Syntax

```text
UO.GetGumpSerial(GumpIndex:Any) -> Integer
```

## Parameter

- `GumpIndex` — Obligatorisch Integer ist der Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Bitte überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie fortfahren.

## Rückgabewert

Integer – 32-Bit serial der Fensterinstanz/des Fensterbesitzers. 0 ist ein ungültiger Index (serial=0 kann auch im Fenster selbst vorhanden sein). Wenn das höchstwertige Bit gesetzt ist, ist Integer negativ: Verwenden Sie Hex(value) zur Anzeige. Dies ist weder der type eines Artikels noch ein Index.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.
- Für ein übereinstimmendes Paar serial/GumpID verwenden Sie ein GetGumpInfo: Felder info[0] und info[1].

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest serial der Fensterinstanz/des Fensterbesitzers anhand des Server-Gump-Index. Zu diesem Zeitpunkt werden `GetGumpSerial` aufgerufen. Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste. Für ein übereinstimmendes serial/GumpID-Paar verwenden Sie ein GetGumpInfo: Felder info[0] und info[1].

```csharp
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetGumpSerial

Die `GetGumpSerial`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGumpSerial`.

Ergebnis des externen Befehls: Integer - 32-Bit serial der Fensterinstanz/-besitzer. 0 ist ein ungültiger Index (serial=0 kann auch im Fenster selbst vorhanden sein). Wenn das höchstwertige Bit gesetzt ist, ist Integer negativ: Verwenden Sie Hex(value) zur Anzeige. Dies ist weder der type eines Artikels noch ein Index.


## Beispiele

### Zeigen Sie ID bis hex an

```vb
# Zeigen Sie ID bis hex an
#
# Liest serial der Fensterinstanz/des Fensterbesitzers anhand des Server-Gump-Index.
#
# Integer – 32-Bit serial der Fensterinstanz/des Fensterbesitzers. 0 ist ein ungültiger Index
# (serial=0 kann auch im Fenster selbst vorhanden sein). Wenn das höchstwertige Bit gesetzt ist,
# ist Integer negativ: Verwenden Sie Hex(value) zur Anzeige. Dies ist weder der type eines
# Artikels noch ein Index.

SUB Main()
    # 0 ist der erste Index der Serverliste. Hex speichert die Bitdarstellung des negativen Integer.

    # 0 ist der erste Index der Serverliste. Hex speichert die Bitdarstellung des negativen Integer.
    VAR value = UO.GetGumpSerial(0)
    UO.Print(Hex(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 ist der erste Index der Serverliste. Hex speichert die Bitdarstellung des negativen Integer.

### Feld aus Snapshot lesen

```vb
# Feld aus Snapshot lesen
#
# Liest serial der Fensterinstanz/des Fensterbesitzers anhand des Server-Gump-Index.
#
# Integer – 32-Bit serial der Fensterinstanz/des Fensterbesitzers. 0 ist ein ungültiger Index
# (serial=0 kann auch im Fenster selbst vorhanden sein). Wenn das höchstwertige Bit gesetzt ist,
# ist Integer negativ: Verwenden Sie Hex(value) zur Anzeige. Dies ist weder der type eines
# Artikels noch ein Index.

SUB Main()
    # Das Feld [0] enthält serial der Fensterinstanz/des Fensterbesitzers; Der Snapshot enthält
    # gleichzeitig sowohl ID- als auch Fensterelemente.

    # Das Feld [0] enthält serial der Fensterinstanz/des Fensterbesitzers; Der Snapshot enthält gleichzeitig sowohl ID- als auch Fensterelemente.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[0]
        UO.Print(Hex(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Feld [0] enthält serial der Fensterinstanz/des Fensterbesitzers; Der Snapshot enthält gleichzeitig sowohl ID- als auch Fensterelemente.

### Checklistengrenze

```vb
# Checklistengrenze
#
# Liest serial der Fensterinstanz/des Fensterbesitzers anhand des Server-Gump-Index.
#
# Integer – 32-Bit serial der Fensterinstanz/des Fensterbesitzers. 0 ist ein ungültiger Index
# (serial=0 kann auch im Fenster selbst vorhanden sein). Wenn das höchstwertige Bit gesetzt ist,
# ist Integer negativ: Verwenden Sie Hex(value) zur Anzeige. Dies ist weder der type eines
# Artikels noch ein Index.

SUB Main()
    # Bei einer unveränderlichen Liste steht count nach dem letzten Index, also missing=0. Der
    # letzte gültige Index ist count-1.

    # Bei einer unveränderlichen Liste steht count nach dem letzten Index, also missing=0. Der letzte gültige Index ist count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpSerial(count)
    UO.Print(Hex(missing))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Bei einer unveränderlichen Liste steht count nach dem letzten Index, also missing=0. Der letzte gültige Index ist count-1.

---

[ru](API-UO-GetGumpSerial) · [en](API-UO-GetGumpSerial-en) · [uk](API-UO-GetGumpSerial-uk) · [de](API-UO-GetGumpSerial-de) · [fr](API-UO-GetGumpSerial-fr) · [it](API-UO-GetGumpSerial-it) · [es](API-UO-GetGumpSerial-es) · [zh-tw](API-UO-GetGumpSerial-zh-tw) · [ja](API-UO-GetGumpSerial-ja) · [ko](API-UO-GetGumpSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
