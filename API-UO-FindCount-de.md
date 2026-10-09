# UO.FindCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Zählt Suchobjekte oder liest die Menge eines Stapels anhand seiner ID.

## Genaue Syntax

```text
UO.FindCount() -> Integer
UO.FindCount(id:Any) -> Integer
```

## Parameter

- `id` — Nur bei FindCount optional. serial eines Gegenstands: Integer, dezimale/hexadezimale Zeichenfolge, lasttarget, lastobject, backpack oder AddObject-Name. ID verwenden, keinen graphic/type. Unbekannter Name: 0. self bezeichnet die Figur und ergibt hier 0. Ohne Argument wird die Zahl der Suchobjekte gelesen.

## Rückgabewert

Integer — FindCount() zählt gefundene Objekte: jeder Stapel ist ein item. FindCount(id) liest den aktuellen Amount dieses Gegenstands; unbekannte/gelöschte IDs und Figuren liefern 0. Ein nicht stapelbarer Gegenstand hat normalerweise Amount=1. Kein ID-, type- oder Boolean-Ergebnis.

## Verhalten

- FindType mit 1–5 Argumenten, FindTypeEx und Count/CountEx/CountGround ersetzen die Suchergebnisse dieses Skripts. Eine erfolglose Suche leert den Stand. Benötigte Werte vor der nächsten Suche speichern.
- Diese Aufrufe suchen nicht neu, öffnen keine Behälter, bewegen nichts und senden keine Pakete. Sie lesen geladene Clientdaten. FindCount(id) braucht keine vorherige Suche und verändert deren Ergebnisse nicht.
- FindItem/FindCount()/FindFullQuantity sind gespeicherte Suchstände. FindQuantity und FindCount(id) lesen die aktuelle Menge; ein Objekt kann sich nach der Suche ändern oder verschwinden.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. FindCount

Liest die Anzahl der Einsen im angegebenen Stapel, wenn ID übergeben wird. Die Form ohne Argumente behält eine eigene Bedeutung: die Anzahl der Objekte der letzten Suche. Zu diesem Zeitpunkt werden `FindCount` aufgerufen. FindCount(id) entspricht dem Lesen von GetQuantity(id), löst keine Suche aus und ändert FindItem/FindCount()/FindFullQuantity/GetFoundItems nicht. ID bedeutet serial eines bestimmten Artikels, nicht type. Die Mengenänderung spiegelt sich im nächsten Aufruf von FindCount(id) wider. Die Menge im entfernten Artikel ist 0; Es wird nicht automatisch nach einem anderen Stapel gesucht. Die ursprüngliche Kompatibilität ohne Argumente bleibt erhalten: FindCount() zählt Objekte. Hilfe Stealth:  ; FindQuantity() liest einen gefundenen Stapel, FindFullQuantity() summiert die Stapel aus der letzten Suche. Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich. Eine neue Suche ohne Übereinstimmungen setzt FindItem, FindCount und FindFullQuantity zurück und löscht GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

```csharp
public int FindCount() => bridge.FindCount();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindCount`.

#### 2. FindCount

Die `FindCount`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetQuantity` aufgerufen.

```csharp
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindCount`.

#### 3. FindCount

Die `FindCount`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int FindCount() => _findCount;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `FindCount`.

#### 4. GetQuantity

Die `GetQuantity`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetQuantity`.

Ergebnis des externen Befehls: Integer: FindCount(id) – die Anzahl der Einheiten im angegebenen Stapel (Amount); Ein normales Einzelelement ergibt 1, ein unbekanntes/entferntes Element, ein fehlerhafter Alias ​​oder Mobile ergibt 0. FindCount() ohne ID ist die Anzahl der Objekte in der letzten Suche: Ein Stapel wird unabhängig von Amount als ein Objekt betrachtet. Zum Beispiel drei Stapel von 20, 50 und 100: FindCount()=3, FindCount(ID des zweiten Stapels)=50, FindFullQuantity()=170.


## Beispiele

### Eine Goldsuche auslesen

```vb
# Eine Goldsuche auslesen
#
# Zählt Suchobjekte oder liest die Menge eines Stapels anhand seiner ID.
#
# Integer — FindCount() zählt gefundene Objekte: jeder Stapel ist ein item. FindCount(id) liest
# den aktuellen Amount dieses Gegenstands; unbekannte/gelöschte IDs und Figuren liefern 0. Ein
# nicht stapelbarer Gegenstand hat normalerweise Amount=1. Kein ID-, type- oder
# Boolean-Ergebnis.

SUB Main()
    # type=0x0EED bedeutet Gold; color=-1 erlaubt jede Farbe; backpack wählt in dieser FindType-Form
    # den direkten Rucksackinhalt. value speichert das Ergebnis; STR zeigt es als Text.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindCount()
    UO.Print(STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- type=0x0EED bedeutet Gold; color=-1 erlaubt jede Farbe; backpack wählt in dieser FindType-Form den direkten Rucksackinhalt. value speichert das Ergebnis; STR zeigt es als Text.

### Objekte, Stapel und Gesamtmenge vergleichen

```vb
# Objekte, Stapel und Gesamtmenge vergleichen
#
# Zählt Suchobjekte oder liest die Menge eines Stapels anhand seiner ID.
#
# Integer — FindCount() zählt gefundene Objekte: jeder Stapel ist ein item. FindCount(id) liest
# den aktuellen Amount dieses Gegenstands; unbekannte/gelöschte IDs und Figuren liefern 0. Ein
# nicht stapelbarer Gegenstand hat normalerweise Amount=1. Kein ID-, type- oder
# Boolean-Ergebnis.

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
# Zählt Suchobjekte oder liest die Menge eines Stapels anhand seiner ID.
#
# Integer — FindCount() zählt gefundene Objekte: jeder Stapel ist ein item. FindCount(id) liest
# den aktuellen Amount dieses Gegenstands; unbekannte/gelöschte IDs und Figuren liefern 0. Ein
# nicht stapelbarer Gegenstand hat normalerweise Amount=1. Kein ID-, type- oder
# Boolean-Ergebnis.

SUB Main()
    # Der erste type ist Gold; 0x0F7A ist ein anderer Reagenztyp. Das zweite FindType ersetzt den
    # Suchstand. saved behält den früheren Wert; der letzte Aufruf liest das neue Ergebnis.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindCount()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindCount()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der erste type ist Gold; 0x0F7A ist ein anderer Reagenztyp. Das zweite FindType ersetzt den Suchstand. saved behält den früheren Wert; der letzte Aufruf liest das neue Ergebnis.

### Einen Gegenstand direkt per ID lesen

```vb
# Einen Gegenstand direkt per ID lesen
#
# Zählt Suchobjekte oder liest die Menge eines Stapels anhand seiner ID.
#
# Integer — FindCount() zählt gefundene Objekte: jeder Stapel ist ein item. FindCount(id) liest
# den aktuellen Amount dieses Gegenstands; unbekannte/gelöschte IDs und Figuren liefern 0. Ein
# nicht stapelbarer Gegenstand hat normalerweise Amount=1. Kein ID-, type- oder
# Boolean-Ergebnis.

SUB Main()
    # lasttarget muss einen bereits im Spiel gewählten Gegenstand bezeichnen. Es erscheint kein
    # neuer Zielcursor. FindCount(id) liest dessen aktuellen Stapel, liefert bei fehlendem Objekt 0
    # und lässt den Suchstand unverändert.

    VAR id = lasttarget
    VAR amount = UO.FindCount(id)
    UO.Print(STR(amount))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- lasttarget muss einen bereits im Spiel gewählten Gegenstand bezeichnen. Es erscheint kein neuer Zielcursor. FindCount(id) liest dessen aktuellen Stapel, liefert bei fehlendem Objekt 0 und lässt den Suchstand unverändert.

---

[ru](API-UO-FindCount) · [en](API-UO-FindCount-en) · [uk](API-UO-FindCount-uk) · [de](API-UO-FindCount-de) · [fr](API-UO-FindCount-fr) · [it](API-UO-FindCount-it) · [es](API-UO-FindCount-es) · [zh-tw](API-UO-FindCount-zh-tw) · [ja](API-UO-FindCount-ja) · [ko](API-UO-FindCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
