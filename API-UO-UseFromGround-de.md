# UO.UseFromGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sucht nach einem Objekt des angegebenen graphic am Boden/in der Welt und veranlasst sofort dessen Anwendung. Wird normalerweise für in der Nähe befindliche Objekte verwendet, z. B. zum Öffnen eines Rucksacks. Wichtiges Merkmal dieses runtime: Die Suche basiert auf FindType und kann auch mobile mit solchem ​​body finden; Hierbei handelt es sich nicht unbedingt um ein item-only-Beispiel. Verwenden Sie für Elemente mit explizitem Radius und engster Auswahl UseType(..., ground, ...).

## Genaue Syntax

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```

## Parameter

- `type` — Obligatorisch graphic. Zum Beispiel ist 0x0E75 ein Rucksack. Zahl oder numerischer hex-String; negative Zahl/0xFFFF – beliebig graphic. Körperwerte wie 0x0190 (männlich) und 0x0191 (weiblich) können mobile auswählen; Ersetzen Sie sie nicht durch den Artikel type. Mit diesem Formular werden nicht zwei Typen gleichzeitig übertragen.
- `color` — Optional hue, Standard -1 (beliebig). Negative Zahl/0xFFFF – beliebig, 0 – nur hue 0. Es gibt keine weiteren Parameter: container, distance, nearest und maxZ werden diesem Befehl nicht hinzugefügt.

## Rückgabewert

Integer – serial des ersten gefundenen Objekts, übergeben an UseObject oder 0. Dies ist nicht die Anzahl der Objekte, nicht graphic und nicht TRUE/FALSE. Das Objekt wurde möglicherweise gefunden, aber der Server lässt die Verwendung möglicherweise nicht zu. Überprüfen Sie id <> 0 und separat den erwarteten Spieleffekt.

## Verhalten

- Verwendet die aktuellen FindDistance und FindVertical, berücksichtigt Ignore. Der Suchcontainer ist auf ground festgelegt, verschachtelte Inhalte werden nicht durchlaufen. Mobiles schließt self aus; Es gibt keine gesonderte Einschränkung hinsichtlich Leben/Sichtbarkeit/notoriety.
- Aktualisiert FindItem/FindCount/GetFoundItems mit allen Suchtreffern, wendet jedoch nur das erste Ergebnis an. Die nächstgelegene ist nicht garantiert; Weltartikel werden vor mobiles überprüft.
- Nimmt keinen Gegenstand im Rucksack auf, bewegt den Charakter nicht, wartet nicht auf eine Serverantwort oder das Ende von target. Wenn es keine Übereinstimmung gibt, wird eine Nachricht gedruckt. Um ohne Aktion zu suchen, verwenden Sie [UO.FindType](API-UO-FindType-de).

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. UseFromGround

Überträgt type, color, ground=1, default range und recursive=false an bridge.FindType.

Für einen Wert ungleich Null ruft serial UseObject auf und gibt diesen serial zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseFromGround`.

#### 2. FindType

Setzt Find* zurück, geht um Weltobjekte herum, dann mobiles mit demselben Filter.

Protokolliert alle Übereinstimmungen und gibt den ersten ID zurück.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

Die folgenden Helfer ändern vorübergehend die Sucheinstellungen und stellen sie auf Finally wieder her.


## Beispiele

### Öffnen Sie einen liegenden Standardrucksack

```vb
# Öffnen Sie einen liegenden Standardrucksack
#
# Sucht nach einem Objekt des angegebenen graphic am Boden/in der Welt und veranlasst sofort dessen Anwendung. Normalerweise
# Wird für in der Nähe befindliche Gegenstände verwendet, beispielsweise zum Öffnen eines Rucksacks. Wichtiges Merkmal
# dieses runtime: Die Suche basiert auf FindType und kann mit diesem body auch mobile finden; das ist es nicht
# streng genommen item-only Probe. Für Elemente mit explizitem Radius und engster Auswahl verwenden Sie
# UseType(..., ground, ...).
#
# Integer – serial des ersten gefundenen Objekts, übergeben an UseObject oder 0. Das ist keine Zahl
# Objekte, nicht graphic und nicht TRUE/FALSE. Das Objekt wird möglicherweise gefunden, aber der Server verweigert es möglicherweise
# Anwendung. Überprüfen Sie id <> 0 und separat den erwarteten Spieleffekt.

SUB Main()
    # Nur type; irgendein hue. Es werden die aktuellen FindDistance/FindVertical verwendet. bag - ID zuerst
    # Ergebnis und nicht unbedingt das nächstliegende. Der Inhalt wird nur geöffnet, wenn der Server dies zulässt.

    VAR bag = UO.UseFromGround(0x0E75)
    IF bag <> 0 THEN
        UO.AddObject("ground_bag", bag)
    ELSE
        UO.Print("No loaded ground backpack matches the search settings")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nur type; irgendein hue. Es werden die aktuellen FindDistance/FindVertical verwendet. bag - ID des ersten Ergebnisses und nicht unbedingt des nächsten. Der Inhalt wird nur geöffnet, wenn der Server dies zulässt.

### Platzieren Sie einen Rucksack der gewünschten Farbe auf gleicher Höhe daneben

```vb
SUB Main()
    VAR oldDistance = UO.FindDistance()
    VAR oldZ = UO.FindVertical()
    TRY
        UO.FindDistance(2)
        UO.FindVertical(0)
        # 0x0044 ist ein spezifischer hue, keine Menge oder Entfernung.
        VAR bag = UO.UseFromGround(0x0E75, 0x0044)
        IF bag <> 0 THEN
            UO.AddObject("colored_ground_bag", bag)
        END IF
    FINALLY
        UO.FindDistance(oldDistance)
        UO.FindVertical(oldZ)
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Suche ist auf zwei Zellen und dasselbe Z beschränkt. Als Beispiel dient die Farbe 0x0044: Ersetzen Sie diese durch hue Ihres Artikels. Die Einstellungen werden auch im Fehlerfall wiederhergestellt.

### Vollständige Funktion mit explizitem Suchradius

```vb
FUNCTION OpenGroundBagWithin(radius)
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(radius)
        RETURN UO.UseFromGround(0x0E75, -1)
    FINALLY
        UO.FindDistance(previous)
    END TRY
END FUNCTION

SUB Main()
    VAR selected = OpenGroundBagWithin(2)
    IF selected <> 0 THEN
        # Entfernen Sie nach dem Betrachten das Fenster dieses Rucksacks, nicht einen anderen Behälter.
        WAIT(3000)
        UO.CloseClientUIWindow(3, selected)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- radius gibt FindDistance an, nicht das dritte Argument UseFromGround. 3000 ms – Zeit zum Betrachten des Beispiels, keine Bestätigung des Öffnens; Fenstertyp 3 - Container. Die Ergebnisse dieser Suche verbleiben in Find*.

---

[ru](API-UO-UseFromGround) · [en](API-UO-UseFromGround-en) · [uk](API-UO-UseFromGround-uk) · [de](API-UO-UseFromGround-de) · [fr](API-UO-UseFromGround-fr) · [it](API-UO-UseFromGround-it) · [es](API-UO-UseFromGround-es) · [zh-tw](API-UO-UseFromGround-zh-tw) · [ja](API-UO-UseFromGround-ja) · [ko](API-UO-UseFromGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
