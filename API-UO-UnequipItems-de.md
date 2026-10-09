# UO.UnequipItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Legt die genannten, selbst getragenen Gegenstände in den Rucksack. Eine fremde ID entfernt keinen eigenen Gegenstand am gleichen Platz.

## Genaue Syntax

```text
UO.UnequipItems(Items:Any) -> Any
```

## Parameter

- `Items` — Pflicht: Gegenstands-ID oder Array von IDs. Arrayelemente sind Ganzzahlen oder numerische Hex-Zeichenfolgen. Ein einzelner Wert akzeptiert auch "lasttarget"/AddObject-Namen. DIM items[1] erzeugt zwei Elemente mit Indizes 0 und 1. Keine Platznummern oder types.

## Rückgabewert

Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung nach der Antwort prüfen.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Geladene Gegenstände und freie Ziehhand erforderlich. Ablegen benötigt den echten eigenen Rucksack, ohne GrabBag-Ersatz. Fehlende, zerstörte oder ungeeignete Gegenstände scheitern. UnequipItems entfernt keine fremden Sachen. Keine atomare Transaktion.
- EquipItems/UnequipItems warten nach angenommener Aktion vor dem nächsten Element um DressSpeed; Disarm/Undress nach jedem belegten Platz. Angenommenes Ablegen beachtet zusätzlich DropDelay. Andere Runtimes bleiben unverändert; kürzere Pausen umgehen keine Serverregeln.
- Falsche Argumentzahl, unbekannter Platzname oder nicht konvertierbarer Wert können statt 0 einen Skriptfehler auslösen. Ausrüstungsschnappschüsse enthalten nur geladene Daten. ChangeAndConfirm nutzt layer=1 für die rechte Hand; für andere Gegenstände den tatsächlichen Platz übergeben.
- Beim Array bedeutet 1, dass alle Aktionen angenommen wurden. Jede Ablehnung ergibt 0; weitere Elemente werden trotzdem verarbeitet, ohne Rücknahme. Leeres Array: 1 ohne Aktion. Disarm/Undress liefern auch bei bereits leeren relevanten Plätzen 1; Teilerfolg liefert 0.
- [UO.EquipItems](API-UO-EquipItems-de) · [UO.UnequipItems](API-UO-UnequipItems-de) · [UO.DressSpeed](API-UO-DressSpeed-de) · [UO.DropDelay](API-UO-DropDelay-de) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Runtime löst IDs auf und ruft die Bridge. Gegenstand, Platz, Eigentümer und Senden werden im Spielthread geprüft. EquipItem liest ItemData.Layer; GetLayer bleibt der aktuelle Platz. UnequipExpected prüft die genaue eigene ID und den Rucksack. Fehlgeschlagenes PickUp darf keinen anderen gehaltenen Gegenstand ablegen.

#### 1. ChangeEquipmentItems

Beim Array bedeutet 1, dass alle Aktionen angenommen wurden. Jede Ablehnung ergibt 0; weitere Elemente werden trotzdem verarbeitet, ohne Rücknahme. Leeres Array: 1 ohne Aktion. Disarm/Undress liefern auch bei bereits leeren relevanten Plätzen 1; Teilerfolg liefert 0.

Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung nach der Antwort prüfen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ChangeEquipmentItems`.

#### 2. UnequipExpected

Runtime löst IDs auf und ruft die Bridge. Gegenstand, Platz, Eigentümer und Senden werden im Spielthread geprüft. EquipItem liest ItemData.Layer; GetLayer bleibt der aktuelle Platz. UnequipExpected prüft die genaue eigene ID und den Rucksack. Fehlgeschlagenes PickUp darf keinen anderen gehaltenen Gegenstand ablegen.

Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung nach der Antwort prüfen.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UnequipExpected`.

#### 3. PickUp

Hier erhält PickUp die gesamte Gegenstandsmenge, prüft Ziehhand, Charakterzustand und Gegenstand und sendet die Aufnahmeanfrage. Der allgemeine Mauspfad kann auch einen Stapelteilungsdialog öffnen.

C# bool: true bedeutet lokale Annahme (im Mauspfad gegebenenfalls ein Teilungsdialog), false bedeutet Ablehnung; keine Serverbestätigung.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `PickUp`.

#### 4. DropItem

DropItem prüft gehaltene ID und Ziel, sendet die Verschiebeanfrage und setzt ItemHold.Dropped. TryMoveItemRequest prüft das Ergebnis; UnequipExpected nutzt es für seine Antwort 1/0.

C# void: kein Rückgabewert.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `DropItem`.




## Beispiele

### UnequipItems — Ein Gegenstand oder Platz

```vb
# UnequipItems — Ein Gegenstand oder Platz
#
# Legt die genannten, selbst getragenen Gegenstände in den Rucksack. Eine fremde ID entfernt
# keinen eigenen Gegenstand am gleichen Platz.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.

SUB Main()
    # Zuerst passenden Gegenstand im Spiel auswählen; lasttarget bezeichnet ihn. Platz 1 bei
    # Equip/WearItem verlangt eine Waffe der rechten Hand. Unequip(1) leert diese Hand;
    # Disarm/Undress verwenden feste Plätze. Keine automatische Wiederholung bei Ablehnung.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.UnequipItems(item)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zuerst passenden Gegenstand im Spiel auswählen; lasttarget bezeichnet ihn. Platz 1 bei Equip/WearItem verlangt eine Waffe der rechten Hand. Unequip(1) leert diese Hand; Disarm/Undress verwenden feste Plätze. Keine automatische Wiederholung bei Ablehnung.

### UnequipItems — Zwei Gegenstände und gespeicherte IDs

```vb
# UnequipItems — Zwei Gegenstände und gespeicherte IDs
#
# Legt die genannten, selbst getragenen Gegenstände in den Rucksack. Eine fremde ID entfernt
# keinen eigenen Gegenstand am gleichen Platz.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.

SUB Main()
    # 0x0F5E ist ein Beispielschwert, 0x1B76 ein Beispielschild. FindType sucht geladene
    # Rucksackgegenstände, ASC wandelt die Hex-ID um. Zum Ablegen werden eigene aktuelle Plätze
    # gelesen. Fehlt ein benötigter Gegenstand, endet das Beispiel. Das Array enthält zwei IDs;
    # Gegenstände werden vollständig bewegt.

    VAR first = UO.ObjAtLayerEx(1, UO.Self())
    VAR second = UO.ObjAtLayerEx(2, UO.Self())
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    DIM items[1]
    items[0] = first
    items[1] = second
    RETURN UO.UnequipItems(items)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0F5E ist ein Beispielschwert, 0x1B76 ein Beispielschild. FindType sucht geladene Rucksackgegenstände, ASC wandelt die Hex-ID um. Zum Ablegen werden eigene aktuelle Plätze gelesen. Fehlt ein benötigter Gegenstand, endet das Beispiel. Das Array enthält zwei IDs; Gegenstände werden vollständig bewegt.

### UnequipItems — Vollständiger Helfer mit begrenzter Bestätigung

```vb
# UnequipItems — Vollständiger Helfer mit begrenzter Bestätigung
#
# Legt die genannten, selbst getragenen Gegenstände in den Rucksack. Eine fremde ID entfernt
# keinen eigenen Gegenstand am gleichen Platz.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.

SUB Main()
    # ChangeAndConfirm ruft einmal auf und prüft den Zustand bis zu 20-mal mit 100 ms Pause. 1:
    # gewünschter Zustand beobachtet; 0: Ablehnung oder Zeitüberschreitung. Ergebnis des Helfers,
    # keine neue eingebaute Funktion. Auch der Aktionsaufruf selbst kann Zeit benötigen.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF UO.ObjAtLayerEx(layer, UO.Self()) <> item THEN
        RETURN 0
    END IF
    IF NOT UO.UnequipItems(item) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = 0 THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- ChangeAndConfirm ruft einmal auf und prüft den Zustand bis zu 20-mal mit 100 ms Pause. 1: gewünschter Zustand beobachtet; 0: Ablehnung oder Zeitüberschreitung. Ergebnis des Helfers, keine neue eingebaute Funktion. Auch der Aktionsaufruf selbst kann Zeit benötigen.

---

[ru](API-UO-UnequipItems) · [en](API-UO-UnequipItems-en) · [uk](API-UO-UnequipItems-uk) · [de](API-UO-UnequipItems-de) · [fr](API-UO-UnequipItems-fr) · [it](API-UO-UnequipItems-it) · [es](API-UO-UnequipItems-es) · [zh-tw](API-UO-UnequipItems-zh-tw) · [ja](API-UO-UnequipItems-ja) · [ko](API-UO-UnequipItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
