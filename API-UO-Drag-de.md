# UO.Drag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bringt ein bestimmtes Element zum Cursor; Ein separates Formular mit vier Argumenten zieht die Maus im Windows-Fenster.

## Genaue Syntax

```text
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
```

## Parameter

- `id` — Serial eines bestimmten Elements/Zeichens: Zahl, hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Dies ist nicht type. Das Objekt muss geladen sein; Bitte überprüfen Sie Exists, bevor Sie fortfahren.
- `amount` — Die Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. Wenn nicht vorhanden, gleich 0.
- `timeout` — Optionales drittes Argument: auf beobachtbares Picking warten, bis die angegebene Anzahl von Millisekunden erreicht ist; Standard 0. Ein negativer Wert ist gleich 0.
- `fromX` — Nur die Form von vier Integer: die anfänglichen X der Maus in den Pixeln des Clientfensters.
- `fromY` — Anfängliche Maus Y in den Pixeln des Clientfensters.
- `toX` — Der endgültige X der Maus in Pixel.
- `toY` — Der endgültige Y der Maus in Pixel.

## Rückgabewert

Mit 1..3-Argumenten Integer: 1 – die Lift-Anfrage wurde vom Client akzeptiert (mit timeout>0 wurde auch ein beschäftigter Cursor beobachtet); 0 – Aufzug abgelehnt oder Zeitüberschreitung abgelaufen. Bei vier Argumenten Unit: kein Rückgabewert. Dies ist kein ID-Artikel.

## Verhalten

- Für die Spielübertragung ist die bevorzugte Form id[,amount[,timeout]] und das nachfolgende DropItem oder ein einzelnes MoveItem.
- Das fromX/fromY/toX/toY-Formular verwendet die Windows-Mausereignisse: Bewegen, Drücken, Bewegen, Loslassen. Es gibt keine Serverbestätigung und hängt vom tatsächlichen Inhalt/Fokus des Fensters ab.
- Ein besetzter Cursor ist nicht gleichbedeutend mit einer erfolgreichen Übertragung zum Ziel. Erfassung und Freigabe sind separate Aktionen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Drag

Bringt ein bestimmtes Element zum Cursor; Ein separates Formular mit vier Argumenten zieht die Maus im Windows-Fenster. Für die Spielübertragung ist die bevorzugte Form id[,amount[,timeout]] und das nachfolgende DropItem oder ein einzelnes MoveItem. Das fromX/fromY/toX/toY-Formular verwendet die Windows-Mausereignisse: Bewegen, Drücken, Bewegen, Loslassen. Es gibt keine Serverbestätigung und hängt vom tatsächlichen Inhalt/Fokus des Fensters ab. Ein besetzter Cursor ist nicht gleichbedeutend mit einer erfolgreichen Übertragung zum Ziel. Erfassung und Freigabe sind separate Aktionen.

```csharp
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Drag`.

#### 2. Drag

Die `Drag`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Drag`.

#### 3. Drag

Die `Drag`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `DragItem`, `Picking` und `Wait` aufgerufen.

```csharp
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)
        {
            int serial = GetObject(id);
            if (serial == 0)
                return 0;
            int requestedAmount = NumberConversions.ToInt(amount);
            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));
            int result = bridge.DragItem(serial, requestedAmount);
            if (result == 0 || timeoutMs <= 0)
                return result;

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);
            do
            {
                if (bridge.Picking() != 0)
                    return 1;
                if (DateTime.UtcNow >= deadline)
                    break;
                bridge.Wait(10);
            }
            while (true);

            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");
            return 0;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Drag`.

#### 4. Drag

Die `Drag`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Drag` aufgerufen.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Drag`.

#### 5. DragItem

Die `DragItem`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `DragItem`.

#### 6. Picking

Die `Picking`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Picking`.

#### 7. Wait

Die `Wait`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Wait`.

#### 8. Drag

Die `Drag`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Drag`.

Ergebnis des externen Befehls: Mit 1..3-Argumenten Integer: 1 – die Lift-Anfrage wurde vom Client akzeptiert (mit timeout>0 wurde auch ein beschäftigter Cursor beobachtet); 0 – Aufzug abgelehnt oder Zeitüberschreitung abgelaufen. Bei vier Argumenten Unit: kein Rückgabewert. Dies ist kein ID-Artikel.


## Beispiele

### Nehmen Sie den gesamten Stapel auf und stecken Sie ihn in Ihren Rucksack

```vb
# Nehmen Sie den gesamten Stapel auf und stecken Sie ihn in Ihren Rucksack
#
# Bringt ein bestimmtes Element zum Cursor; Ein separates Formular mit vier Argumenten zieht die
# Maus im Windows-Fenster.
#
# Mit 1..3-Argumenten Integer: 1 – die Lift-Anfrage wurde vom Client akzeptiert (mit timeout>0
# wurde auch ein beschäftigter Cursor beobachtet); 0 – Aufzug abgelehnt oder Zeitüberschreitung
# abgelaufen. Bei vier Argumenten Unit: kein Rückgabewert. Dies ist kein ID-Artikel.

SUB Main()
    # loot - serial über AddObject. amount=0 bedeutet den gesamten Stapel; -1/-1 legt automatisch
    # einen Platz im Gump fest.
    # DropItem schließt die Erfassung desselben runtime ab. Eins bedeutet, dass die Anfrage gesendet
    # wurde, nicht die Bestätigung des Servers.

    # loot - serial über AddObject. amount=0 bedeutet den gesamten Stapel; -1/-1 legt automatisch einen Platz im Gump fest.
    IF UO.Drag('loot', 0) THEN
        VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        UO.Print('Drop request: ' + STR(dropped))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- loot - serial über AddObject. amount=0 bedeutet den gesamten Stapel; -1/-1 legt automatisch einen Platz im Gump fest.
- DropItem schließt die Erfassung desselben runtime ab. Eins bedeutet, dass die Anfrage gesendet wurde, nicht die Bestätigung des Servers.

### Nehmen Sie mit begrenzter Wartezeit am Stack teil

```vb
# Nehmen Sie mit begrenzter Wartezeit am Stack teil
#
# Bringt ein bestimmtes Element zum Cursor; Ein separates Formular mit vier Argumenten zieht die
# Maus im Windows-Fenster.
#
# Mit 1..3-Argumenten Integer: 1 – die Lift-Anfrage wurde vom Client akzeptiert (mit timeout>0
# wurde auch ein beschäftigter Cursor beobachtet); 0 – Aufzug abgelehnt oder Zeitüberschreitung
# abgelaufen. Bei vier Argumenten Unit: kein Rückgabewert. Dies ist kein ID-Artikel.

SUB Main()
    # amount=10 – bis zu zehn Einheiten eines Stapels; timeout=500 ms.
    # 44/55 – Koordinaten im Rucksack, keine Karte. Wenn der Artikel nicht übernommen werden kann,
    # wird DropItem nicht aufgerufen.

    # amount=10 – bis zu zehn Einheiten eines Stapels; timeout=500 ms.
    IF UO.Drag('loot', 10, 500) THEN
        VAR dropped = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- amount=10 – bis zu zehn Einheiten eines Stapels; timeout=500 ms.
- 44/55 – Koordinaten im Rucksack, keine Karte. Wenn der Artikel nicht übernommen werden kann, wird DropItem nicht aufgerufen.

### Überprüfen Sie vor dem Greifen die besetzten Hände

```vb
# Überprüfen Sie vor dem Greifen die besetzten Hände
#
# Bringt ein bestimmtes Element zum Cursor; Ein separates Formular mit vier Argumenten zieht die
# Maus im Windows-Fenster.
#
# Mit 1..3-Argumenten Integer: 1 – die Lift-Anfrage wurde vom Client akzeptiert (mit timeout>0
# wurde auch ein beschäftigter Cursor beobachtet); 0 – Aufzug abgelehnt oder Zeitüberschreitung
# abgelaufen. Bei vier Argumenten Unit: kein Rückgabewert. Dies ist kein ID-Artikel.

SUB Main()
    # Ein Argument Drag bedeutet den gesamten Stapel und timeout=0.
    # Picking überprüft den freigegebenen Cursor des Clients. Führen Sie nicht zwei unabhängige
    # Migrationen gleichzeitig durch.

    # Ein Argument Drag bedeutet den gesamten Stapel und timeout=0.
    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein Argument Drag bedeutet den gesamten Stapel und timeout=0.
- Picking überprüft den freigegebenen Cursor des Clients. Führen Sie nicht zwei unabhängige Migrationen gleichzeitig durch.

### Vier Mauskoordinaten

```vb
# Vier Mauskoordinaten
#
# Bringt ein bestimmtes Element zum Cursor; Ein separates Formular mit vier Argumenten zieht die
# Maus im Windows-Fenster.
#
# Mit 1..3-Argumenten Integer: 1 – die Lift-Anfrage wurde vom Client akzeptiert (mit timeout>0
# wurde auch ein beschäftigter Cursor beobachtet); 0 – Aufzug abgelehnt oder Zeitüberschreitung
# abgelaufen. Bei vier Argumenten Unit: kein Rückgabewert. Dies ist kein ID-Artikel.

SUB Main()
    # Dies sind die Fensterpixel: Start (100,120), Ende (260,180). Es gibt kein serial, amount oder
    # timeout.
    # Nur verwenden, wenn sich die erforderlichen Elemente an diesen Stellen befinden; Bei Artikeln
    # ist die Adressierung über serial zuverlässiger.

    # Dies sind die Fensterpixel: Start (100,120), Ende (260,180). Es gibt kein serial, amount oder timeout.
    UO.Drag(100, 120, 260, 180)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Dies sind die Fensterpixel: Start (100,120), Ende (260,180). Es gibt kein serial, amount oder timeout.
- Nur verwenden, wenn sich die erforderlichen Elemente an diesen Stellen befinden; Bei Artikeln ist die Adressierung über serial zuverlässiger.

---

[ru](API-UO-Drag) · [en](API-UO-Drag-en) · [uk](API-UO-Drag-uk) · [de](API-UO-Drag-de) · [fr](API-UO-Drag-fr) · [it](API-UO-Drag-it) · [es](API-UO-Drag-es) · [zh-tw](API-UO-Drag-zh-tw) · [ja](API-UO-Drag-ja) · [ko](API-UO-Drag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
