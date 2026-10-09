# UO.FindQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die aktuelle Menge des ersten Suchergebnisses.

## Genaue Syntax

```text
UO.FindQuantity() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer — aktueller Amount des Gegenstands mit ID FindItem(); bei einer vorhandenen Figur 1, bei fehlendem/gelöschtem Objekt 0. Andere Stapel werden nicht addiert. Der Wert wird beim Aufruf gelesen.

## Verhalten

- FindType mit 1–5 Argumenten, FindTypeEx und Count/CountEx/CountGround ersetzen die Suchergebnisse dieses Skripts. Eine erfolglose Suche leert den Stand. Benötigte Werte vor der nächsten Suche speichern.
- Diese Aufrufe suchen nicht neu, öffnen keine Behälter, bewegen nichts und senden keine Pakete. Sie lesen geladene Clientdaten. FindCount(id) braucht keine vorherige Suche und verändert deren Ergebnisse nicht.
- FindItem/FindCount()/FindFullQuantity sind gespeicherte Suchstände. FindQuantity und FindCount(id) lesen die aktuelle Menge; ein Objekt kann sich nach der Suche ändern oder verschwinden.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest die aktuelle Menge im ersten Suchergebnis. Zu diesem Zeitpunkt werden `FindQuantity` aufgerufen. Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich. Eine neue Suche ohne Treffer setzt FindItem, FindCount und FindFullQuantity zurück und löscht GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

```csharp
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. FindQuantity

Die `FindQuantity`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int FindQuantity() => Invoke(() =>
        {
            Item item = _world.Items.Get(unchecked((uint)_findItem));
            if (item != null && !item.IsDestroyed)
            {
                return item.Amount;
            }

            Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem));
            return mobile != null && !mobile.IsDestroyed ? 1 : 0;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `FindQuantity`.

Zusammenfassung der externen Befehle: Integer – aktuelles Amount eines Elements mit serial FindItem, 1 für ein vorhandenes Zeichen, 0 für ein fehlendes/gelöschtes Objekt. Andere gefundene Stapel sind nicht kumulativ. Im Gegensatz zu FindFullQuantity wird beim Aufruf die Menge aus dem aktuellen Objekt gelesen.


## Beispiele

### Eine Goldsuche auslesen

```vb
# Eine Goldsuche auslesen
#
# Liest die aktuelle Menge des ersten Suchergebnisses.
#
# Integer — aktueller Amount des Gegenstands mit ID FindItem(); bei einer vorhandenen Figur 1,
# bei fehlendem/gelöschtem Objekt 0. Andere Stapel werden nicht addiert. Der Wert wird beim
# Aufruf gelesen.

SUB Main()
    # type=0x0EED bedeutet Gold; color=-1 erlaubt jede Farbe; backpack wählt in dieser FindType-Form
    # den direkten Rucksackinhalt. value speichert das Ergebnis; STR zeigt es als Text.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindQuantity()
    UO.Print(STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- type=0x0EED bedeutet Gold; color=-1 erlaubt jede Farbe; backpack wählt in dieser FindType-Form den direkten Rucksackinhalt. value speichert das Ergebnis; STR zeigt es als Text.

### Objekte, Stapel und Gesamtmenge vergleichen

```vb
# Objekte, Stapel und Gesamtmenge vergleichen
#
# Liest die aktuelle Menge des ersten Suchergebnisses.
#
# Integer — aktueller Amount des Gegenstands mit ID FindItem(); bei einer vorhandenen Figur 1,
# bei fehlendem/gelöschtem Objekt 0. Andere Stapel werden nicht addiert. Der Wert wird beim
# Aufruf gelesen.

SUB Main()
    # Alle vier Werte gehören zur selben Suche. Zwei Stapel mit je 50: Objekte=2, erster Stapel=50,
    # Gesamtmenge=100. FindItem ist die eindeutige ID des ersten Stapels, nicht sein type.

    UO.FindType(0x0EED, -1, 'backpack')
    UO.Print(STR(UO.FindCount()))
    UO.Print(STR(UO.FindQuantity()))
    UO.Print(STR(UO.FindFullQuantity()))
    UO.Print('0x' + Hex(UO.FindItem()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Alle vier Werte gehören zur selben Suche. Zwei Stapel mit je 50: Objekte=2, erster Stapel=50, Gesamtmenge=100. FindItem ist die eindeutige ID des ersten Stapels, nicht sein type.

### Einen Wert vor der nächsten Suche sichern

```vb
# Einen Wert vor der nächsten Suche sichern
#
# Liest die aktuelle Menge des ersten Suchergebnisses.
#
# Integer — aktueller Amount des Gegenstands mit ID FindItem(); bei einer vorhandenen Figur 1,
# bei fehlendem/gelöschtem Objekt 0. Andere Stapel werden nicht addiert. Der Wert wird beim
# Aufruf gelesen.

SUB Main()
    # Der erste type ist Gold; 0x0F7A ist ein anderer Reagenztyp. Das zweite FindType ersetzt den
    # Suchstand. saved behält den früheren Wert; der letzte Aufruf liest das neue Ergebnis.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindQuantity()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindQuantity()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der erste type ist Gold; 0x0F7A ist ein anderer Reagenztyp. Das zweite FindType ersetzt den Suchstand. saved behält den früheren Wert; der letzte Aufruf liest das neue Ergebnis.

---

[ru](API-UO-FindQuantity) · [en](API-UO-FindQuantity-en) · [uk](API-UO-FindQuantity-uk) · [de](API-UO-FindQuantity-de) · [fr](API-UO-FindQuantity-fr) · [it](API-UO-FindQuantity-it) · [es](API-UO-FindQuantity-es) · [zh-tw](API-UO-FindQuantity-zh-tw) · [ja](API-UO-FindQuantity-ja) · [ko](API-UO-FindQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
