# UO.UnsetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht einen Kleidungseintrag, ohne Kleidung abzulegen.

## Genaue Syntax

```text
UO.UnsetDress(name:String) -> Unit
```

## Parameter

- `name` — Zeichenfolge, etwa "travel" oder "battle", ohne Beachtung der Großschreibung. Kleidung und Waffen haben getrennte Speicher. Keine ID oder Datei. Nur SetDress erlaubt keinen Namen: dann gilt das separate Standardset für DressSavedSet/EquipDressSet.

## Rückgabewert

Unit: kein Wert. Als Anweisung aufrufen, nicht zuweisen oder mit TRUE vergleichen. Speichern/Löschen ändert den Eintrag, nicht die Ausrüstung.

## Verhalten

- Kleidung: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; Waffen: 1 und 2. Haare, Bart, Rucksack, Reittier und Bank sind ausgeschlossen.
- Speichert serials geladener eigener getragener Dinge. Gleicher Name ersetzt den Eintrag. Ein leer gespeicherter Platz wird beim Wiederherstellen in den Rucksack geleert. Ein ganz leeres Set legt daher seine Ausrüstung ab.
- Das Set gehört zum Runtime-Zustand. Der Aufruf erstellt keine Datei und garantiert keinen Transfer zu anderem Profil/neuer Runtime. Persistenz des gesamten Clientzustands ist separat.
- Nur der benannte Eintrag wird gelöscht. Ausrüstung, andere Namen und andere Setart bleiben. Erneutes Löschen ist erlaubt. Beide Unset-Befehle brauchen einen Namen.
- [UO.SetDress](API-UO-SetDress-de) · [UO.Dress](API-UO-Dress-de) · [UO.DressSavedSet](API-UO-DressSavedSet-de) · [UO.SetArm](API-UO-SetArm-de) · [UO.Arm](API-UO-Arm-de) · [UO.DressSpeed](API-UO-DressSpeed-de)
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

SetEquip liest GetEquips und speichert einen Schnappschuss. Equip vergleicht Plätze, nutzt EquipSavedItem oder das exakte UnequipItem und sammelt Fehler. Senden ist keine Serverbestätigung.

#### 1. UnsetDress

Löscht einen Kleidungseintrag, ohne Kleidung abzulegen.

C# void

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UnsetDress`.




## Beispiele

### Direkter Aufruf

```vb
# Direkter Aufruf
#
# Löscht einen Kleidungseintrag, ohne Kleidung abzulegen.
#
# Unit: kein Wert. Als Anweisung aufrufen, nicht zuweisen oder mit TRUE vergleichen.
# Speichern/Löschen ändert den Eintrag, nicht die Ausrüstung.

SUB Main()
    # Löscht nur den Eintrag; Dinge bleiben getragen.

    UO.UnsetDress("travel")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Löscht nur den Eintrag; Dinge bleiben getragen.

### Namen und Anfragemodus

```vb
# Namen und Anfragemodus
#
# Löscht einen Kleidungseintrag, ohne Kleidung abzulegen.
#
# Unit: kein Wert. Als Anweisung aufrufen, nicht zuweisen oder mit TRUE vergleichen.
# Speichern/Löschen ändert den Eintrag, nicht die Ausrüstung.

SUB Main()
    # travel und battle werden einzeln gelöscht; die andere Setart bleibt.

    UO.UnsetDress("travel")
    UO.UnsetDress("battle")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- travel und battle werden einzeln gelöscht; die andere Setart bleibt.

### Vollständiger Helfer

```vb
# Vollständiger Helfer
#
# Löscht einen Kleidungseintrag, ohne Kleidung abzulegen.
#
# Unit: kein Wert. Als Anweisung aufrufen, nicht zuweisen oder mit TRUE vergleichen.
# Speichern/Löschen ändert den Eintrag, nicht die Ausrüstung.

SUB Main()
    # CleanupSets löscht zwei eigene Namen; prefix ist ein Namensbestandteil, kein Dateipfad.

    CleanupSets("mine_")
END SUB

SUB CleanupSets(prefix)
    UO.UnsetDress(prefix + "travel")
    UO.UnsetDress(prefix + "battle")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- CleanupSets löscht zwei eigene Namen; prefix ist ein Namensbestandteil, kein Dateipfad.

---

[ru](API-UO-UnsetDress) · [en](API-UO-UnsetDress-en) · [uk](API-UO-UnsetDress-uk) · [de](API-UO-UnsetDress-de) · [fr](API-UO-UnsetDress-fr) · [it](API-UO-UnsetDress-it) · [es](API-UO-UnsetDress-es) · [zh-tw](API-UO-UnsetDress-zh-tw) · [ja](API-UO-UnsetDress-ja) · [ko](API-UO-UnsetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
