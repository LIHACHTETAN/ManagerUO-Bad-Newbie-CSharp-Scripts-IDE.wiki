# UO.Equip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Legt einen gewählten Gegenstand am angegebenen Platz des eigenen Charakters an.

## Genaue Syntax

```text
UO.Equip(Layer:Any, ObjID:Any) -> Any
UO.Equip(layer:String, id:Integer) -> Integer
UO.Equip(layer:String, id:String) -> Integer
```

## Parameter

- `layer` — Platznummer: 1 rechte Hand, 2 linke Hand. Equip/Unequip akzeptieren auch Namen wie "Rhand"; WearItem nutzt Zahlen. Muss zum tragbaren Platz passen, kein Graphic und keine ID.
- `Layer` — Platznummer: 1 rechte Hand, 2 linke Hand. Equip/Unequip akzeptieren auch Namen wie "Rhand"; WearItem nutzt Zahlen. Muss zum tragbaren Platz passen, kein Graphic und keine ID.
- `id` — ID eines geladenen Gegenstands: Ganzzahl, Hex-Zeichenfolge, "lasttarget" oder AddObject-Name. Kein type. Das Beispiel sucht Graphic 0x0F5E und verwendet dessen ID.
- `ObjID` — ID eines geladenen Gegenstands: Ganzzahl, Hex-Zeichenfolge, "lasttarget" oder AddObject-Name. Kein type. Das Beispiel sucht Graphic 0x0F5E und verwendet dessen ID.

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

#### 1. Equip

Legt einen gewählten Gegenstand am angegebenen Platz des eigenen Charakters an.

Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung nach der Antwort prüfen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Equip`.

#### 2. TryEquipItem

Runtime löst IDs auf und ruft die Bridge. Gegenstand, Platz, Eigentümer und Senden werden im Spielthread geprüft. EquipItem liest ItemData.Layer; GetLayer bleibt der aktuelle Platz. UnequipExpected prüft die genaue eigene ID und den Rucksack. Fehlgeschlagenes PickUp darf keinen anderen gehaltenen Gegenstand ablegen.

Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung nach der Antwort prüfen.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TryEquipItem`.

#### 3. PickUp

Hier erhält PickUp die gesamte Gegenstandsmenge, prüft Ziehhand, Charakterzustand und Gegenstand und sendet die Aufnahmeanfrage. Der allgemeine Mauspfad kann auch einen Stapelteilungsdialog öffnen.

C# bool: true bedeutet lokale Annahme (im Mauspfad gegebenenfalls ein Teilungsdialog), false bedeutet Ablehnung; keine Serverbestätigung.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `PickUp`.

#### 4. Equip

Equip prüft den gehaltenen tragbaren Gegenstand, sendet die Ausrüstungsanfrage und setzt ItemHold.Dropped. TryEquipItem liest dieses Flag für das Ergebnis des UO-Befehls.

C# void: kein Rückgabewert.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `Equip`.




## Beispiele

### Equip — Ein Gegenstand oder Platz

```vb
# Equip — Ein Gegenstand oder Platz
#
# Legt einen gewählten Gegenstand am angegebenen Platz des eigenen Charakters an.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # Zuerst passenden Gegenstand im Spiel auswählen; lasttarget bezeichnet ihn. Platz 1 bei
    # Equip/WearItem verlangt eine Waffe der rechten Hand. Unequip(1) leert diese Hand;
    # Disarm/Undress verwenden feste Plätze. Keine automatische Wiederholung bei Ablehnung.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.Equip(1, item)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zuerst passenden Gegenstand im Spiel auswählen; lasttarget bezeichnet ihn. Platz 1 bei Equip/WearItem verlangt eine Waffe der rechten Hand. Unequip(1) leert diese Hand; Disarm/Undress verwenden feste Plätze. Keine automatische Wiederholung bei Ablehnung.

### Equip — Zwei Gegenstände und gespeicherte IDs

```vb
# Equip — Zwei Gegenstände und gespeicherte IDs
#
# Legt einen gewählten Gegenstand am angegebenen Platz des eigenen Charakters an.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # 0x0F5E ist ein Beispielschwert, 0x1B76 ein Beispielschild. FindType sucht geladene
    # Rucksackgegenstände, ASC wandelt die Hex-ID um. Zum Ablegen werden eigene aktuelle Plätze
    # gelesen. Fehlt ein benötigter Gegenstand, endet das Beispiel. Das Array enthält zwei IDs;
    # Gegenstände werden vollständig bewegt.

    VAR first = ASC(UO.FindType(0x0F5E, -1, "backpack"), 0)
    VAR second = ASC(UO.FindType(0x1B76, -1, "backpack"), 0)
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    VAR firstOk = UO.Equip(1, first)
    VAR secondOk = UO.Equip(2, second)
    RETURN firstOk AndAlso secondOk
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0F5E ist ein Beispielschwert, 0x1B76 ein Beispielschild. FindType sucht geladene Rucksackgegenstände, ASC wandelt die Hex-ID um. Zum Ablegen werden eigene aktuelle Plätze gelesen. Fehlt ein benötigter Gegenstand, endet das Beispiel. Das Array enthält zwei IDs; Gegenstände werden vollständig bewegt.

### Equip — Vollständiger Helfer mit begrenzter Bestätigung

```vb
# Equip — Vollständiger Helfer mit begrenzter Bestätigung
#
# Legt einen gewählten Gegenstand am angegebenen Platz des eigenen Charakters an.
#
# Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine
# Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung
# nach der Antwort prüfen.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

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
    IF NOT UO.Equip(layer, item) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = item THEN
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

[ru](API-UO-Equip) · [en](API-UO-Equip-en) · [uk](API-UO-Equip-uk) · [de](API-UO-Equip-de) · [fr](API-UO-Equip-fr) · [it](API-UO-Equip-it) · [es](API-UO-Equip-es) · [zh-tw](API-UO-Equip-zh-tw) · [ja](API-UO-Equip-ja) · [ko](API-UO-Equip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
