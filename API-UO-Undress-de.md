# UO.Undress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Leert die Kleidungsplätze 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hände, Haare, Bart, Rucksack, Reittier und Bank bleiben bestehen.

## Genaue Syntax

```text
UO.Undress() -> Integer
```

## Parameter

Keine Parameter.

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

#### 1. Unequip

Leert die Kleidungsplätze 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hände, Haare, Bart, Rucksack, Reittier und Bank bleiben bestehen.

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

### Undress — Ein Gegenstand oder Platz

```vb
# Undress — Ein Gegenstand oder Platz
#
# Leert die Kleidungsplätze 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hände, Haare, Bart,
# Rucksack, Reittier und Bank bleiben bestehen.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.

SUB Main()
    # Zuerst passenden Gegenstand im Spiel auswählen; lasttarget bezeichnet ihn. Platz 1 bei
    # Equip/WearItem verlangt eine Waffe der rechten Hand. Unequip(1) leert diese Hand;
    # Disarm/Undress verwenden feste Plätze. Keine automatische Wiederholung bei Ablehnung.

    RETURN UO.Undress()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zuerst passenden Gegenstand im Spiel auswählen; lasttarget bezeichnet ihn. Platz 1 bei Equip/WearItem verlangt eine Waffe der rechten Hand. Unequip(1) leert diese Hand; Disarm/Undress verwenden feste Plätze. Keine automatische Wiederholung bei Ablehnung.

### Undress — Zwei Gegenstände und gespeicherte IDs

```vb
# Undress — Zwei Gegenstände und gespeicherte IDs
#
# Leert die Kleidungsplätze 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hände, Haare, Bart,
# Rucksack, Reittier und Bank bleiben bestehen.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.

SUB Main()
    # 0x0F5E ist ein Beispielschwert, 0x1B76 ein Beispielschild. FindType sucht geladene
    # Rucksackgegenstände, ASC wandelt die Hex-ID um. Zum Ablegen werden eigene aktuelle Plätze
    # gelesen. Fehlt ein benötigter Gegenstand, endet das Beispiel. Das Array enthält zwei IDs;
    # Gegenstände werden vollständig bewegt.

    VAR first = UO.ObjAtLayerEx(5, UO.Self())
    VAR second = UO.ObjAtLayerEx(4, UO.Self())
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    RETURN UO.Undress()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0F5E ist ein Beispielschwert, 0x1B76 ein Beispielschild. FindType sucht geladene Rucksackgegenstände, ASC wandelt die Hex-ID um. Zum Ablegen werden eigene aktuelle Plätze gelesen. Fehlt ein benötigter Gegenstand, endet das Beispiel. Das Array enthält zwei IDs; Gegenstände werden vollständig bewegt.

### Undress — Vollständiger Helfer mit begrenzter Bestätigung

```vb
# Undress — Vollständiger Helfer mit begrenzter Bestätigung
#
# Leert die Kleidungsplätze 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hände, Haare, Bart,
# Rucksack, Reittier und Bank bleiben bestehen.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.

SUB Main()
    # ChangeAndConfirm ruft einmal auf und prüft den Zustand bis zu 20-mal mit 100 ms Pause. 1:
    # gewünschter Zustand beobachtet; 0: Ablehnung oder Zeitüberschreitung. Ergebnis des Helfers,
    # keine neue eingebaute Funktion. Auch der Aktionsaufruf selbst kann Zeit benötigen.

    RETURN ChangeAndConfirm()
END SUB

FUNCTION ChangeAndConfirm()
    IF NOT UO.Undress() THEN
        RETURN 0
    END IF
    DIM layers[16]
    layers[0] = 3
    layers[1] = 4
    layers[2] = 5
    layers[3] = 6
    layers[4] = 7
    layers[5] = 8
    layers[6] = 10
    layers[7] = 12
    layers[8] = 13
    layers[9] = 14
    layers[10] = 17
    layers[11] = 18
    layers[12] = 19
    layers[13] = 20
    layers[14] = 22
    layers[15] = 23
    layers[16] = 24
    FOR attempt = 1 TO 20
        VAR empty = TRUE
        FOR i = 0 TO GetArrayLength(layers) - 1
            IF UO.ObjAtLayerEx(layers[i], UO.Self()) <> 0 THEN
                empty = FALSE
            END IF
        NEXT
        IF empty THEN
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

[ru](API-UO-Undress) · [en](API-UO-Undress-en) · [uk](API-UO-Undress-uk) · [de](API-UO-Undress-de) · [fr](API-UO-Undress-fr) · [it](API-UO-Undress-it) · [es](API-UO-Undress-es) · [zh-tw](API-UO-Undress-zh-tw) · [ja](API-UO-Undress-ja) · [ko](API-UO-Undress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
