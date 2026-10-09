# UO.MoveItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Transportiert einen bestimmten Gegenstand/Stapel entlang serial: Erfassen und in einen Behälter oder auf den Boden fallen lassen.

## Genaue Syntax

```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

## Parameter

- `id` — Serial eines bestimmten Elements/Zeichens: Zahl, hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Dies ist nicht type. Das Objekt muss geladen sein; Bitte überprüfen Sie Exists, bevor Sie fortfahren.
- `item` — Serial eines bestimmten Elements/Zeichens: Zahl, hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Dies ist nicht type. Das Objekt muss geladen sein; Bitte überprüfen Sie Exists, bevor Sie fortfahren.
- `amount` — Die Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. Standard 0.
- `targetContainer` — Serial Container- oder Setname AddObject; backpack/self/my wählen Sie einen Rucksack, receiving/catchbag - SetCatchBag und ohne Rucksack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in den richtigen Container aufgelöst werden. ground oder 0 wählt eindeutig Land aus; -1 ist der bisherige Rucksackselektor. Ein unbekannter oder nicht angegebener Name verursacht einen Fehler, bevor das Element erfasst wird. Ohne Zielargument wird der Rucksack verwendet.
- `container` — Serial Container- oder Setname AddObject; backpack/self/my wählen Sie einen Rucksack, receiving/catchbag - SetCatchBag und ohne Rucksack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in den richtigen Container aufgelöst werden. ground oder 0 wählt eindeutig Land aus; -1 ist der bisherige Rucksackselektor. Ein unbekannter oder nicht angegebener Name verursacht einen Fehler, bevor das Element erfasst wird. Ohne Zielargument wird der Rucksack verwendet.
- `x` — Mit einem Container - X in Gump, standardmäßig 65535 (automatisch). Am Boden - Welt X, Standardcharakter X.
- `y` — Y in einem Gump oder einer Welt Y; Standardzeichen 65535 für Container oder Y-Zeichen für Land.
- `z` — Größe, standardmäßig 0 in einem Container oder Z eines Charakters auf dem Boden.
- `timeout` — Siebtes Argument: maximale Wartezeit in ms, Standard 1000; ein negativer Wert ist gleich 0. Wird nur mit dem achten waitConfirmation=true verwendet.
- `waitConfirmation` — Das achte Argument: true/1 beinhaltet die Erwartung einer beobachteten Veränderung in der Welt; false/0 (Standard) gibt das Ergebnis des Sendens einer Anfrage zurück.

## Rückgabewert

Integer 1 – der Client hat die Erfassungs- und Rücksetzanforderung akzeptiert; 0 – Die Anfrage konnte nicht abgeschlossen werden. Bei waitConfirmation=true erfordert die Einheit zusätzlich eine beobachtbare Änderung des Containers/der Koordinaten oder eine Verringerung des ursprünglichen Stapels. Dabei handelt es sich nicht um die serial des neuen Stacks und nicht um die Anzahl der übertragenen items. Der Server kann den Betrieb verweigern.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Alle Argumentlängen von 1 bis 8 werden unterstützt. Wenn x angegeben ist, können Sie y/z weglassen: Für sie gelten die beschriebenen Standardwerte.
- Der bekannte Zielname wird vor der Erfassung aufgelöst. Für Landnutzung ground/0 explizit; Ein Tippfehler im Namen sollte den Artikel nicht auf den Boden werfen.
- Der Gegenstand kann sich in einer Truhe, einer Tasche oder einem Rucksack befinden: ground legt den Zielort auf dem Boden fest, unabhängig vom Originalbehälter. Das erste Argument gibt serial des Gegenstands selbst an, nicht die Truhe oder type. Das Team führt den Tackling selbst aus; Es ist nicht erforderlich, das Element zuerst mit der Maus anzufassen.
- Wenn DropCheckCoord aktiviert ist, wird das Abladen auf den Boden über zwei Zellen hinaus abgelehnt. Der Server prüft zusätzlich die Verfügbarkeit von Speicherplatz. X/Y – Zellen zuordnen, keine Gump-Pixel; Z – Höhe der ausgewählten Oberfläche, einschließlich Negativ. Für einen Container bedeutet X/Y immer noch einen Platz in seinem Gum.
- Beim Warten auf Bestätigung wird der Zustand der Welt des Kunden verwendet: für einen Teilstapel eine Mengenreduzierung, für einen Ganzen einen Container und für den Boden einen weiteren X/Y/Z. Die genaue Lage des Kaugummis im Inneren des Behälters wird durch diese Erwartung nicht bestätigt; Das Verschwinden/Zusammenführen von Stapeln kann die Überprüfung erschweren.
- Dies ist keine Bestätigung einzelner transaction ID. Wenn sich der Artikel bereits im selben Container befand, beweist die Zuordnung des Containers nicht, dass es sich um eine neue Bewegung innerhalb des Gumps handelt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. MoveItem

Transportiert einen bestimmten Gegenstand/Stapel entlang serial: Erfassen und in einen Behälter oder auf den Boden fallen lassen.

Eingetragene Formulare:
```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

Alle Argumentlängen von 1 bis 8 werden unterstützt. Wenn x angegeben ist, können Sie y/z weglassen: Für sie gelten die beschriebenen Standardwerte.

Getestetes Fragment C#:
```csharp
public int MoveItem(InjectionValue id)
            => CompactMoveItem(new[] { id });
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `MoveItem`.

#### 2. MoveItem

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der bekannte Zielname wird vor der Erfassung aufgelöst. Für Landnutzung ground/0 explizit; Ein Tippfehler im Namen sollte den Artikel nicht auf den Boden werfen.

Getestetes Fragment C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount)
            => CompactMoveItem(new[] { id, amount });
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `MoveItem`.

#### 3. MoveItem

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der Gegenstand kann sich in einer Truhe, einer Tasche oder einem Rucksack befinden: ground legt das Ziel auf dem Boden fest, unabhängig vom Originalbehälter. Das erste Argument gibt serial des Gegenstands selbst an, nicht die Truhe oder type. Das Team führt den Tackling selbst aus; Es ist nicht erforderlich, das Element zuerst mit der Maus anzufassen.

Getestetes Fragment C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)
            => CompactMoveItem(new[] { id, amount, targetContainer });
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `MoveItem`.

#### 4. MoveItem

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Wenn DropCheckCoord eingeschaltet ist, wird das Abladen auf den Boden über zwei Zellen hinaus abgelehnt. Zusätzlich prüft der Server die Verfügbarkeit von Speicherplatz. X/Y – Zellen zuordnen, keine Gump-Pixel; Z – Höhe der ausgewählten Oberfläche, einschließlich Negativ. Für einen Container bedeutet X/Y immer noch einen Platz in seinem Gum.

Getestetes Fragment C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)
            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `MoveItem`.

#### 5. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Beim Warten auf Bestätigung wird der Zustand der Welt des Kunden verwendet: für einen Teilstapel eine Mengenreduzierung, für einen Ganzen einen Container und für den Boden einen weiteren X/Y/Z. Die genaue Lage des Kaugummis im Inneren des Behälters wird durch diese Erwartung nicht bestätigt; Das Verschwinden/Zusammenführen von Stapeln kann die Überprüfung erschweren.

Getestetes Fragment C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 6. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dies ist keine Bestätigung einzelner transaction ID. Wenn sich der Artikel bereits im selben Container befand, beweist die Zuordnung des Containers nicht, dass es sich um eine neue Bewegung innerhalb des Gumps handelt.

Getestetes Fragment C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 7. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dies ist keine Bestätigung einzelner transaction ID. Wenn sich der Artikel bereits im selben Container befand, beweist die Zuordnung des Containers nicht, dass es sich um eine neue Bewegung innerhalb des Gumps handelt.

Getestetes Fragment C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 8. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dies ist keine Bestätigung einzelner transaction ID. Wenn sich der Artikel bereits im selben Container befand, beweist die Zuordnung des Containers nicht, dass es sich um eine neue Bewegung innerhalb des Gumps handelt.

Getestetes Fragment C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
            foreach (int arity in new[] { 4, 5, 7, 8 })
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 9. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dies ist keine Bestätigung einzelner transaction ID. Wenn sich der Artikel bereits im selben Container befand, beweist die Zuordnung des Containers nicht, dass es sich um eine neue Bewegung innerhalb des Gumps handelt.

Getestetes Fragment C#:
```csharp
                string[] names = { "item", "amount", "container", "x", "y", "z", "timeout", "waitConfirmation" };
                metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", capturedArity,
                    values => new InjectionValue(CompactMoveItem(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactMoveItem", names, capturedArity,
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

Integer 1 – der Client hat die Erfassungs- und Rücksetzanforderung akzeptiert; 0 – Die Anfrage konnte nicht abgeschlossen werden. Bei waitConfirmation=true erfordert die Einheit zusätzlich eine beobachtbare Änderung des Containers/der Koordinaten oder eine Verringerung des ursprünglichen Stapels. Dabei handelt es sich nicht um die serial des neuen Stacks und nicht um die Anzahl der übertragenen items. Der Server kann den Betrieb verweigern.


## Beispiele

### Der ganze Artikel im Rucksack

```vb
# Der ganze Artikel im Rucksack
#
# Transportiert einen bestimmten Gegenstand/Stapel entlang serial: Erfassen und in einen Behälter oder auf den Boden fallen lassen.
#
# Integer 1 – der Client hat die Erfassungs- und Rücksetzanforderung akzeptiert; 0 – Die Anfrage konnte nicht abgeschlossen werden. Wann
# Für die Einheit waitConfirmation=true ist zusätzlich eine beobachtbare Änderung erforderlich
# Container/Koordinaten oder Reduzierung des ursprünglichen Stapels. Dies ist nicht serial des neuen Stapels und keine Zahl
# übertragen items. Der Server kann den Betrieb verweigern.

SUB Main()
    # loot – Name AddObject; amount fehlt und ist gleich 0, Zweck – Rucksack.
    # Es wird ein Artikel/Stapel übertragen, nicht alle Artikel eines bestimmten Typs.

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- loot – Name AddObject; amount fehlt und ist gleich 0, Zweck – Rucksack.
- Es wird ein Artikel/Stapel übertragen, nicht alle Artikel eines bestimmten Typs.

### Ein Teil des Stapels wird an einen bestimmten Ort in der Truhe verschoben

```vb
# Ein Teil des Stapels wird an einen bestimmten Ort in der Truhe verschoben
#
# Transportiert einen bestimmten Gegenstand/Stapel entlang serial: Erfassen und in einen Behälter oder auf den Boden fallen lassen.
#
# Integer 1 – der Client hat die Erfassungs- und Rücksetzanforderung akzeptiert; 0 – Die Anfrage konnte nicht abgeschlossen werden. Wann
# Für die Einheit waitConfirmation=true ist zusätzlich eine beobachtbare Änderung erforderlich
# Container/Koordinaten oder Reduzierung des ursprünglichen Stapels. Dies ist nicht serial des neuen Stapels und keine Zahl
# übertragen items. Der Server kann den Betrieb verweigern.

SUB Main()
    # amount=10 Einheiten eines Stapels, chest – Containername, x/y=60/70 innerhalb eines Gumps, z=0.
    # Die Menge hat nicht den von MassMove übernommenen Wert „zehn Stapel“.

    VAR ok = UO.MoveItem('loot', 10, 'chest', 60, 70, 0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- amount=10 Einheiten eines Stapels, chest – Containername, x/y=60/70 innerhalb eines Gumps, z=0.
- Die Menge hat nicht den von MassMove übernommenen Wert „zehn Stapel“.

### Der Boden unter der Figur

```vb
# Der Boden unter der Figur
#
# Transportiert einen bestimmten Gegenstand/Stapel entlang serial: Erfassen und in einen Behälter oder auf den Boden fallen lassen.
#
# Integer 1 – der Client hat die Erfassungs- und Rücksetzanforderung akzeptiert; 0 – Die Anfrage konnte nicht abgeschlossen werden. Wann
# Für die Einheit waitConfirmation=true ist zusätzlich eine beobachtbare Änderung erforderlich
# Container/Koordinaten oder Reduzierung des ursprünglichen Stapels. Dies ist nicht serial des neuen Stapels und keine Zahl
# übertragen items. Der Server kann den Betrieb verweigern.

SUB Main()
    # ground entscheidet sich eindeutig für Land; fehlende X/Y/Z werden aus dem Zeichen übernommen.
    # Übergeben Sie für einen anderen Punkt seine Weltkoordinaten unter Berücksichtigung der Entfernung und DropCheckCoord.

    VAR ok = UO.MoveItem('loot', 0, 'ground')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ground entscheidet sich eindeutig für Land; fehlende X/Y/Z werden aus dem Zeichen übernommen.
- Übergeben Sie für einen anderen Punkt seine Weltkoordinaten unter Berücksichtigung der Entfernung und DropCheckCoord.

### Von der Truhe bis zum Boden neben der Figur

```vb
# Von der Truhe bis zum Boden neben der Figur
#
# Transportiert einen bestimmten Gegenstand/Stapel entlang serial: Erfassen und in einen Behälter oder auf den Boden fallen lassen.
#
# Integer 1 – der Client hat die Erfassungs- und Rücksetzanforderung akzeptiert; 0 – Die Anfrage konnte nicht abgeschlossen werden. Wann
# Für die Einheit waitConfirmation=true ist zusätzlich eine beobachtbare Änderung erforderlich
# Container/Koordinaten oder Reduzierung des ursprünglichen Stapels. Dies ist nicht serial des neuen Stapels und keine Zahl
# übertragen items. Der Server kann den Betrieb verweigern.

SUB Main()
    # ground_item – serial des ausgewählten Gegenstands in einer offenen Truhe gespeichert. Originale Truhe
    # wird nicht als separater Parameter übergeben. amount=0 nimmt den gesamten Stapel; Beispielsweise dauert 10 bis zu zehn
    # Einheiten dieses Stapels.
    # ground entscheidet sich eindeutig für Land. x/y – absolute Zellkoordinaten pro Zelle entlang X von
    # Charakter; z wird aus dem Zeichen übernommen und ist geeignet, wenn die angrenzende Fläche auf gleicher Höhe liegt. Auf
    # B. auf einer Treppe, einem Tisch oder einem anderen Boden, stellen Sie die tatsächliche Z der gewünschten Oberfläche ein.
    # sent=1 bedeutet das Senden einer Anfrage durch den Client; Ohne den achten Parameter ist keine Serverbestätigung möglich
    # erwartet. Der Wert 0 bedeutet, dass die Anfrage fehlgeschlagen ist. Dies ist eine Prüfung von 1/0, also
    # gültig sent = TRUE und sent = FALSE.
    # Zum Zurücksetzen direkt unter Ihren Füßen reicht UO.MoveItem('ground_item', 0, 'ground') aus: alle
    # Dem Charakter werden drei Koordinaten entnommen. Um es in einer Truhe zu platzieren, geben Sie anstelle von ground an
    # serial/Truhenname und Zahnkoordinaten.

    ' Select the item inside the open chest, not the chest itself.
    UO.AddObject('ground_item')
    ' World tile coordinates; use the actual height of the destination surface.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    ' amount=0 moves the complete stack. No preceding Drag is needed.
    VAR sent = UO.MoveItem('ground_item', 0, 'ground', x, y, z)
    IF sent = 1 THEN
        UO.Print('Ground move request sent')
    ELSE
        UO.Print('Ground move request was not sent')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ground_item – serial des ausgewählten Gegenstands in einer offenen Truhe gespeichert. Die ursprüngliche Truhe wird nicht als separater Parameter übergeben. amount=0 nimmt den gesamten Stapel; Beispielsweise nimmt 10 bis zu zehn Einheiten dieses Stapels auf.
- ground entscheidet sich eindeutig für Land. x/y – absolute Zellkoordinaten eine Zelle entlang X vom Zeichen aus; z wird aus dem Zeichen übernommen und ist geeignet, wenn die angrenzende Fläche auf gleicher Höhe liegt. Stellen Sie auf einer Treppe, einem Tisch oder einem anderen Boden den tatsächlichen Z der gewünschten Oberfläche auf.
- sent=1 bedeutet das Senden einer Anfrage durch den Client; Ohne den achten Parameter wird keine Serverbestätigung erwartet. Der Wert 0 bedeutet, dass die Anfrage fehlgeschlagen ist. Dies ist eine 1/0-Prüfung, daher sind sent = TRUE und sent = FALSE gültig.
- Um direkt zu Ihren Füßen zu fallen, reicht UO.MoveItem('ground_item', 0, 'ground') aus: Alle drei Koordinaten werden vom Charakter übernommen. Um es in einer Truhe zu platzieren, geben Sie anstelle von ground serial/den Namen der Truhe und die Koordinaten ihres Zahnfleisches ein.

### Fordern Sie eine beobachtbare Bestätigung an

```vb
# Fordern Sie eine beobachtbare Bestätigung an
#
# Transportiert einen bestimmten Gegenstand/Stapel entlang serial: Erfassen und in einen Behälter oder auf den Boden fallen lassen.
#
# Integer 1 – der Client hat die Erfassungs- und Rücksetzanforderung akzeptiert; 0 – Die Anfrage konnte nicht abgeschlossen werden. Wann
# Für die Einheit waitConfirmation=true ist zusätzlich eine beobachtbare Änderung erforderlich
# Container/Koordinaten oder Reduzierung des ursprünglichen Stapels. Dies ist nicht serial des neuen Stapels und keine Zahl
# übertragen items. Der Server kann den Betrieb verweigern.

SUB Main()
    # timeout=1500 ms wird verwendet, weil waitConfirmation=TRUE. x/y=-1 – automatischer Ort.
    # 0 könnte bedeuten, dass eine bereits gesendete Anfrage abgelaufen ist. Wiederholen Sie die Übertragung nicht blind; zuerst
    # Überprüfen Sie den aktuellen Zustand des Artikels.

    VAR ok = UO.MoveItem('loot', 0, 'backpack', -1, -1, 0, 1500, TRUE)
    IF ok = 0 THEN
        UO.Print('Move was rejected or not confirmed')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- timeout=1500 ms wird verwendet, weil waitConfirmation=TRUE. x/y=-1 – automatischer Ort.
- 0 könnte bedeuten, dass eine bereits gesendete Anfrage abgelaufen ist. Wiederholen Sie die Übertragung nicht blind; Bitte überprüfen Sie zunächst den aktuellen Zustand des Artikels.

---

[ru](API-UO-MoveItem) · [en](API-UO-MoveItem-en) · [uk](API-UO-MoveItem-uk) · [de](API-UO-MoveItem-de) · [fr](API-UO-MoveItem-fr) · [it](API-UO-MoveItem-it) · [es](API-UO-MoveItem-es) · [zh-tw](API-UO-MoveItem-zh-tw) · [ja](API-UO-MoveItem-ja) · [ko](API-UO-MoveItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
