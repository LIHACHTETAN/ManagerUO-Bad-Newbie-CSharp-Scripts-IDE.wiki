# UO.SetArm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Speichert aktuelle Waffe und Schild unter einem Namen.

## Genaue Syntax

```text
UO.SetArm(name:String) -> Unit
```

## Parameter

- `name` — Zeichenfolge, etwa "travel" oder "battle", ohne Beachtung der Großschreibung. Kleidung und Waffen haben getrennte Speicher. Keine ID oder Datei. Nur SetDress erlaubt keinen Namen: dann gilt das separate Standardset für DressSavedSet/EquipDressSet.

## Rückgabewert

Unit: kein Wert. Als Anweisung aufrufen, nicht zuweisen oder mit TRUE vergleichen. Speichern/Löschen ändert den Eintrag, nicht die Ausrüstung.

## Verhalten

- Kleidung: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; Waffen: 1 und 2. Haare, Bart, Rucksack, Reittier und Bank sind ausgeschlossen.
- Speichert serials geladener eigener getragener Dinge. Gleicher Name ersetzt den Eintrag. Ein leer gespeicherter Platz wird beim Wiederherstellen in den Rucksack geleert. Ein ganz leeres Set legt daher seine Ausrüstung ab.
- Das Set gehört zum Runtime-Zustand. Der Aufruf erstellt keine Datei und garantiert keinen Transfer zu anderem Profil/neuer Runtime. Persistenz des gesamten Clientzustands ist separat.
- [UO.SetDress](API-UO-SetDress-de) · [UO.Dress](API-UO-Dress-de) · [UO.DressSavedSet](API-UO-DressSavedSet-de) · [UO.SetArm](API-UO-SetArm-de) · [UO.Arm](API-UO-Arm-de) · [UO.DressSpeed](API-UO-DressSpeed-de)
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

SetEquip liest GetEquips und speichert einen Schnappschuss. Equip vergleicht Plätze, nutzt EquipSavedItem oder das exakte UnequipItem und sammelt Fehler. Senden ist keine Serverbestätigung.

#### 1. SetEquip

Speichert aktuelle Waffe und Schild unter einem Namen.

C# void

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetEquip`.




## Beispiele

### Direkter Aufruf

```vb
# Direkter Aufruf
#
# Speichert aktuelle Waffe und Schild unter einem Namen.
#
# Unit: kein Wert. Als Anweisung aufrufen, nicht zuweisen oder mit TRUE vergleichen.
# Speichern/Löschen ändert den Eintrag, nicht die Ausrüstung.

SUB Main()
    # Die gewünschten Dinge müssen jetzt getragen sein; nichts wird aus dem Rucksack angelegt.

    UO.SetArm("battle")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die gewünschten Dinge müssen jetzt getragen sein; nichts wird aus dem Rucksack angelegt.

### Namen und Anfragemodus

```vb
# Namen und Anfragemodus
#
# Speichert aktuelle Waffe und Schild unter einem Namen.
#
# Unit: kein Wert. Als Anweisung aufrufen, nicht zuweisen oder mit TRUE vergleichen.
# Speichern/Löschen ändert den Eintrag, nicht die Ausrüstung.

SUB Main()
    # Gleicher Name in getrennten Speichern. SetDress() speichert zusätzlich das Standardset, statt
    # einen Namen auszuwählen.

    UO.SetArm("battle")
    UO.SetDress("battle")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Gleicher Name in getrennten Speichern. SetDress() speichert zusätzlich das Standardset, statt einen Namen auszuwählen.

### Vollständiger Helfer

```vb
# Vollständiger Helfer
#
# Speichert aktuelle Waffe und Schild unter einem Namen.
#
# Unit: kein Wert. Als Anweisung aufrufen, nicht zuweisen oder mit TRUE vergleichen.
# Speichern/Löschen ändert den Eintrag, nicht die Ausrüstung.

SUB Main()
    # SaveIfReady prüft Platz 3 (Schuhe) oder 1 (rechte Hand); bei leerem Platz keine
    # Überschreibung. 1/0 ist das Helferergebnis.

    RETURN SaveIfReady("battle")
END SUB

FUNCTION SaveIfReady(name)
    IF UO.ObjAtLayerEx(1, UO.Self()) = 0 THEN
        RETURN 0
    END IF
    UO.SetArm(name)
    RETURN 1
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- SaveIfReady prüft Platz 3 (Schuhe) oder 1 (rechte Hand); bei leerem Platz keine Überschreibung. 1/0 ist das Helferergebnis.

---

[ru](API-UO-SetArm) · [en](API-UO-SetArm-en) · [uk](API-UO-SetArm-uk) · [de](API-UO-SetArm-de) · [fr](API-UO-SetArm-fr) · [it](API-UO-SetArm-it) · [es](API-UO-SetArm-es) · [zh-tw](API-UO-SetArm-zh-tw) · [ja](API-UO-SetArm-ja) · [ko](API-UO-SetArm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
