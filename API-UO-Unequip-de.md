# UO.Unequip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Legt den eigenen Gegenstand eines Platzes in den eigenen Rucksack.

## Genaue Syntax

```text
UO.Unequip(Layer:Any) -> Any
UO.Unequip(layer:String) -> Integer
```

## Parameter

- `layer` — Platznummer: 1 rechte Hand, 2 linke Hand. Equip/Unequip akzeptieren auch Namen wie "Rhand"; WearItem nutzt Zahlen. Muss zum tragbaren Platz passen, kein Graphic und keine ID.
- `Layer` — Platznummer: 1 rechte Hand, 2 linke Hand. Equip/Unequip akzeptieren auch Namen wie "Rhand"; WearItem nutzt Zahlen. Muss zum tragbaren Platz passen, kein Graphic und keine ID.

## Rückgabewert

Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung nach der Antwort prüfen.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Geladene Gegenstände und freie Ziehhand erforderlich. Ablegen benötigt den echten eigenen Rucksack, ohne GrabBag-Ersatz. Fehlende, zerstörte oder ungeeignete Gegenstände scheitern. UnequipItems entfernt keine fremden Sachen. Keine atomare Transaktion.
- EquipItems/UnequipItems warten nach angenommener Aktion vor dem nächsten Element um DressSpeed; Disarm/Undress nach jedem belegten Platz. Angenommenes Ablegen beachtet zusätzlich DropDelay. Andere Runtimes bleiben unverändert; kürzere Pausen umgehen keine Serverregeln.
- Falsche Argumentzahl, unbekannter Platzname oder nicht konvertierbarer Wert können statt 0 einen Skriptfehler auslösen. Ausrüstungsschnappschüsse enthalten nur geladene Daten. ChangeAndConfirm nutzt layer=1 für die rechte Hand; für andere Gegenstände den tatsächlichen Platz übergeben.
- [UO.EquipItems](API-UO-EquipItems-de) · [UO.UnequipItems](API-UO-UnequipItems-de) · [UO.DressSpeed](API-UO-DressSpeed-de) · [UO.DropDelay](API-UO-DropDelay-de) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Runtime löst IDs auf und ruft die Bridge. Gegenstand, Platz, Eigentümer und Senden werden im Spielthread geprüft. EquipItem liest ItemData.Layer; GetLayer bleibt der aktuelle Platz. UnequipExpected prüft die genaue eigene ID und den Rucksack. Fehlgeschlagenes PickUp darf keinen anderen gehaltenen Gegenstand ablegen.

#### 1. Unequip

Legt den eigenen Gegenstand eines Platzes in den eigenen Rucksack.

Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung nach der Antwort prüfen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Unequip`.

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

### Unequip — Ein Gegenstand oder Platz

```vb
# Unequip — Ein Gegenstand oder Platz
#
# Legt den eigenen Gegenstand eines Platzes in den eigenen Rucksack.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.

SUB Main()
    # Zuerst passenden Gegenstand im Spiel auswählen; lasttarget bezeichnet ihn. Platz 1 bei
    # Equip/WearItem verlangt eine Waffe der rechten Hand. Unequip(1) leert diese Hand;
    # Disarm/Undress verwenden feste Plätze. Keine automatische Wiederholung bei Ablehnung.

    RETURN UO.Unequip(1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zuerst passenden Gegenstand im Spiel auswählen; lasttarget bezeichnet ihn. Platz 1 bei Equip/WearItem verlangt eine Waffe der rechten Hand. Unequip(1) leert diese Hand; Disarm/Undress verwenden feste Plätze. Keine automatische Wiederholung bei Ablehnung.

### Unequip — Zwei Gegenstände und gespeicherte IDs

```vb
# Unequip — Zwei Gegenstände und gespeicherte IDs
#
# Legt den eigenen Gegenstand eines Platzes in den eigenen Rucksack.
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
    VAR firstOk = UO.Unequip(1)
    VAR secondOk = UO.Unequip(2)
    RETURN firstOk AndAlso secondOk
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0F5E ist ein Beispielschwert, 0x1B76 ein Beispielschild. FindType sucht geladene Rucksackgegenstände, ASC wandelt die Hex-ID um. Zum Ablegen werden eigene aktuelle Plätze gelesen. Fehlt ein benötigter Gegenstand, endet das Beispiel. Das Array enthält zwei IDs; Gegenstände werden vollständig bewegt.

### Unequip — Vollständiger Helfer mit begrenzter Bestätigung

```vb
# Unequip — Vollständiger Helfer mit begrenzter Bestätigung
#
# Legt den eigenen Gegenstand eines Platzes in den eigenen Rucksack.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.

SUB Main()
    # ChangeAndConfirm ruft einmal auf und prüft den Zustand bis zu 20-mal mit 100 ms Pause. 1:
    # gewünschter Zustand beobachtet; 0: Ablehnung oder Zeitüberschreitung. Ergebnis des Helfers,
    # keine neue eingebaute Funktion. Auch der Aktionsaufruf selbst kann Zeit benötigen.

    VAR item = UO.ObjAtLayerEx(1, UO.Self())
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF UO.ObjAtLayerEx(layer, UO.Self()) <> item THEN
        RETURN 0
    END IF
    IF NOT UO.Unequip(layer) THEN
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

[ru](API-UO-Unequip) · [en](API-UO-Unequip-en) · [uk](API-UO-Unequip-uk) · [de](API-UO-Unequip-de) · [fr](API-UO-Unequip-fr) · [it](API-UO-Unequip-it) · [es](API-UO-Unequip-es) · [zh-tw](API-UO-Unequip-zh-tw) · [ja](API-UO-Unequip-ja) · [ko](API-UO-Unequip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
