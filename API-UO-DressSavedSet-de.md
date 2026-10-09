# UO.DressSavedSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Stellt das mit UO.SetDress() ohne Namen gespeicherte Set wieder her.

## Genaue Syntax

```text
UO.DressSavedSet() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Tatsächlich Integer Boolean: 1 = TRUE, alle nötigen Anfragen lokal angenommen oder Plätze bereits passend; 0 = FALSE bei fehlendem Set, fehlender Verbindung oder Ablehnung. Any erlaubt diesen Integer. Keine ID, Anzahl oder Serverbestätigung.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Kleidung: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; Waffen: 1 und 2. Haare, Bart, Rucksack, Reittier und Bank sind ausgeschlossen.
- Speichert serials geladener eigener getragener Dinge. Gleicher Name ersetzt den Eintrag. Ein leer gespeicherter Platz wird beim Wiederherstellen in den Rucksack geleert. Ein ganz leeres Set legt daher seine Ausrüstung ab.
- Das Set gehört zum Runtime-Zustand. Der Aufruf erstellt keine Datei und garantiert keinen Transfer zu anderem Profil/neuer Runtime. Persistenz des gesamten Clientzustands ist separat.
- Passende IDs werden ohne use/pickup übersprungen. Fehlende Dinge werden nicht durch ähnliche types ersetzt. Fehler stoppen weitere Versuche nicht und rollen nichts zurück. Verbindung, geladene Dinge und echter Rucksack beim Ablegen nötig.
- UO.Set("equipfordress", 0) nutzt Gegenstandsbenutzung (anfangs); ungleich null nutzt pickup/equip. Beide prüfen den tragbaren Platz. Bereits Getragenes wird nicht erneut umgeschaltet. DressSpeed nach Annahme, zusätzlich DropDelay beim Ablegen.
- Dress/Arm liefern auch bei Ablehnung Unit. Annahmemeldungen bestätigen keinen Serverzustand. Reale Plätze mit begrenzter Wartezeit prüfen.
- [UO.SetDress](API-UO-SetDress-de) · [UO.Dress](API-UO-Dress-de) · [UO.DressSavedSet](API-UO-DressSavedSet-de) · [UO.SetArm](API-UO-SetArm-de) · [UO.Arm](API-UO-Arm-de) · [UO.DressSpeed](API-UO-DressSpeed-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

SetEquip liest GetEquips und speichert einen Schnappschuss. Equip vergleicht Plätze, nutzt EquipSavedItem oder das exakte UnequipItem und sammelt Fehler. Senden ist keine Serverbestätigung.

#### 1. Equip

Stellt das mit UO.SetDress() ohne Namen gespeicherte Set wieder her.

Tatsächlich Integer Boolean: 1 = TRUE, alle nötigen Anfragen lokal angenommen oder Plätze bereits passend; 0 = FALSE bei fehlendem Set, fehlender Verbindung oder Ablehnung. Any erlaubt diesen Integer. Keine ID, Anzahl oder Serverbestätigung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Equip`.

#### 2. EquipSavedItem

UO.Set("equipfordress", 0) nutzt Gegenstandsbenutzung (anfangs); ungleich null nutzt pickup/equip. Beide prüfen den tragbaren Platz. Bereits Getragenes wird nicht erneut umgeschaltet. DressSpeed nach Annahme, zusätzlich DropDelay beim Ablegen.

Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung nach der Antwort prüfen.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `EquipSavedItem`.

#### 3. UnequipItem

Passende IDs werden ohne use/pickup übersprungen. Fehlende Dinge werden nicht durch ähnliche types ersetzt. Fehler stoppen weitere Versuche nicht und rollen nichts zurück. Verbindung, geladene Dinge und echter Rucksack beim Ablegen nötig.

Integer Boolean: 1 = TRUE bedeutet lokal angenommen, 0 = FALSE abgelehnt. Keine Serverbestätigung, ID oder Anzahl. Der Server kann später ablehnen; tatsächliche Ausrüstung nach der Antwort prüfen.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UnequipItem`.




## Beispiele

### Direkter Aufruf

```vb
# Direkter Aufruf
#
# Stellt das mit UO.SetDress() ohne Namen gespeicherte Set wieder her.
#
# Tatsächlich Integer Boolean: 1 = TRUE, alle nötigen Anfragen lokal angenommen oder Plätze
# bereits passend; 0 = FALSE bei fehlendem Set, fehlender Verbindung oder Ablehnung. Any erlaubt
# diesen Integer. Keine ID, Anzahl oder Serverbestätigung.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # Das Set vorher in derselben Runtime speichern. Speichern vor jeder Wiederherstellung würde das
    # Ziel durch aktuelle Dinge ersetzen.

    RETURN UO.DressSavedSet()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Set vorher in derselben Runtime speichern. Speichern vor jeder Wiederherstellung würde das Ziel durch aktuelle Dinge ersetzen.

### Namen und Anfragemodus

```vb
# Namen und Anfragemodus
#
# Stellt das mit UO.SetDress() ohne Namen gespeicherte Set wieder her.
#
# Tatsächlich Integer Boolean: 1 = TRUE, alle nötigen Anfragen lokal angenommen oder Plätze
# bereits passend; 0 = FALSE bei fehlendem Set, fehlender Verbindung oder Ablehnung. Any erlaubt
# diesen Integer. Keine ID, Anzahl oder Serverbestätigung.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # equipfordress ungleich null: pickup/equip; 350: DressSpeed in ms. Einstellungen bleiben
    # erhalten. Der Server entscheidet.

    UO.Set("equipfordress", 1)
    UO.DressSpeed(350)
    RETURN UO.DressSavedSet()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- equipfordress ungleich null: pickup/equip; 350: DressSpeed in ms. Einstellungen bleiben erhalten. Der Server entscheidet.

### Vollständiger Helfer

```vb
# Vollständiger Helfer
#
# Stellt das mit UO.SetDress() ohne Namen gespeicherte Set wieder her.
#
# Tatsächlich Integer Boolean: 1 = TRUE, alle nötigen Anfragen lokal angenommen oder Plätze
# bereits passend; 0 = FALSE bei fehlendem Set, fehlender Verbindung oder Ablehnung. Any erlaubt
# diesen Integer. Keine ID, Anzahl oder Serverbestätigung.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # lasttarget muss zum gespeicherten Set gehören. Platz 3: Schuhe, 1: rechte Hand. AwaitSlot
    # prüft bis zu 20-mal mit 100 ms Pause ohne Wiederholung der Anfrage. Bestätigt nur diesen
    # Gegenstand.

    VAR expected = ASC(UO.GetSerial("lasttarget"), 0)
    IF expected = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.DressSavedSet() THEN
        RETURN 0
    END IF
    RETURN AwaitSlot(3, expected)
END SUB

FUNCTION AwaitSlot(layer, expected)
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = expected THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- lasttarget muss zum gespeicherten Set gehören. Platz 3: Schuhe, 1: rechte Hand. AwaitSlot prüft bis zu 20-mal mit 100 ms Pause ohne Wiederholung der Anfrage. Bestätigt nur diesen Gegenstand.

---

[ru](API-UO-DressSavedSet) · [en](API-UO-DressSavedSet-en) · [uk](API-UO-DressSavedSet-uk) · [de](API-UO-DressSavedSet-de) · [fr](API-UO-DressSavedSet-fr) · [it](API-UO-DressSavedSet-it) · [es](API-UO-DressSavedSet-es) · [zh-tw](API-UO-DressSavedSet-zh-tw) · [ja](API-UO-DressSavedSet-ja) · [ko](API-UO-DressSavedSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
