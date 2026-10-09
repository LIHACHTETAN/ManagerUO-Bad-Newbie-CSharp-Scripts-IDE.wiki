# UO.GetLayerCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Zählt Nicht-Erdgeometrie-Datensätze in einer Zelle.

## Genaue Syntax

```text
UO.GetLayerCount(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parameter

- `X` — Weltkoordinate X der aktuellen Kartenzelle, nicht die Position im Gump.
- `Y` — Weltkoordinate Y der aktuellen Kartenzelle.
- `WorldNum` — Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.

## Rückgabewert

Integer – die Anzahl der von GetStaticTiles empfangenen Triplets graphic/Z/hue. Im aktuellen Mandanten werden Static, Multi und Item berücksichtigt: Mehrere Datensätze gleicher Höhe werden separat gezählt. Ein leeres Feld/eine andere Karte ergibt 0. Dabei handelt es sich nicht um die Nummer der Ausstattungsschicht, nicht um die Anzahl der Stockwerke, nicht um die Anzahl der eindeutigen Höhen und nicht um Boolean.

## Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder target aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flags und die Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.
- Die Zusammensetzung entspricht ReadStaticsXY, nicht GetLayer oder ObjAtLayer. Dieser Client umfasst dynamische Elemente und Teile Multi; Das Original-Nachschlagewerk Stealth beschreibt den statischen Zähler.

### Interne Funktionen: vom Aufruf zum Ergebnis

Dies ist eine Kette echter C#-Clientmethoden. Die Namen interner Methoden sind keine zusätzlichen UO-Befehle. Der auszuführende Code und alle unterstützenden Verfahren werden unten angezeigt.

#### 1. ExecuteClientApiCompatibility

Der GetLayerCount-Zweig übergibt X/Y/WorldNum an GetStaticTiles.

Dividiert die Länge des flachen int[] durch 3 und gibt Integer zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Ruft X/Y/map im Spielthread ab und durchläuft dann die Liste der Zellobjekte über Map.GetTile.

Gibt die flachen Tripel graphic/Z/hue für Static, Multi und Item zurück. Dies ist eine Erweiterung des aktuellen Clients: Das Beispiel umfasst beladene Teile von Häusern und Gegenstände auf dem Boden, jedoch nicht Land und nicht Mobile. Eine Karteninkongruenz führt zu einem leeren Array.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticTiles`.

#### 3. GetChunk2

Ruft X/Y des Kartenblocks und das load-Flag ab. Überprüft beide Achsen vor der Berechnung des linearen Index; negative und zu große Koordinaten ergeben null.

Gibt den geladenen/wiederverwendeten Chunk oder null zurück. Wenn load=true einen Block von Ressourcen lesen kann; Beim Kaltlesen gibt es keine strikte Zeitgarantie.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

Beim Lesen wird der Charakter nicht bewegt und keine Befehle an den Server gesendet. Die Geometrie ändert sich zwischen Anfragen; Das resultierende Array ist das Ergebnis dieses Lesens und kein Abonnement für Änderungen.


## Beispiele

### Datensätze unter Zeichen zählen

```vb
# Datensätze unter Zeichen zählen
#
# Zählt Nicht-Erdgeometrie-Datensätze in einer Zelle.
#
# Integer – die Anzahl der von GetStaticTiles empfangenen Triplets graphic/Z/hue. Im aktuellen
# Mandanten werden Static, Multi und Item berücksichtigt: Mehrere Datensätze gleicher Höhe
# werden separat gezählt. Ein leeres Feld/eine andere Karte ergibt 0. Dabei handelt es sich
# nicht um die Nummer der Ausstattungsschicht, nicht um die Anzahl der Stockwerke, nicht um die
# Anzahl der eindeutigen Höhen und nicht um Boolean.

SUB Main()
    # count – Anzahl der Zelldatensätze; 1 bedeutet einen Eintrag, keinen logischen Erfolg.

    # count – Anzahl der Zelldatensätze; 1 bedeutet einen Eintrag, keinen logischen Erfolg.
    VAR count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- count – Anzahl der Zelldatensätze; 1 bedeutet einen Eintrag, keinen logischen Erfolg.

### Lesen Sie Drillinge und zählen Sie von einem Bild aus

```vb
# Lesen Sie Drillinge und zählen Sie von einem Bild aus
#
# Zählt Nicht-Erdgeometrie-Datensätze in einer Zelle.
#
# Integer – die Anzahl der von GetStaticTiles empfangenen Triplets graphic/Z/hue. Im aktuellen
# Mandanten werden Static, Multi und Item berücksichtigt: Mehrere Datensätze gleicher Höhe
# werden separat gezählt. Ein leeres Feld/eine andere Karte ergibt 0. Dabei handelt es sich
# nicht um die Nummer der Ausstattungsschicht, nicht um die Anzahl der Stockwerke, nicht um die
# Anzahl der eindeutigen Höhen und nicht um Boolean.

SUB Main()
    # ReadStaticsXY gibt ein flaches Array zurück: graphic, Z, hue, dann die nächsten drei.
    # Durch Teilen der Länge durch 3 werden die Datensätze eines Snapshots gezählt. Ein separater
    # GetLayerCount kann später eine andere Nummer ergeben, wenn sich die Welt verändert hat.

    # ReadStaticsXY gibt ein flaches Array zurück: graphic, Z, hue, dann die nächsten drei.
    VAR tiles = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = CInt(GetArrayLength(tiles) / 3)
    UO.Print('Records in this snapshot: ' + CStr(count))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ReadStaticsXY gibt ein flaches Array zurück: graphic, Z, hue, dann die nächsten drei.
- Durch Teilen der Länge durch 3 werden die Datensätze eines Snapshots gezählt. Ein separater GetLayerCount kann später eine andere Nummer ergeben, wenn sich die Welt verändert hat.

### Überprüfen Sie die angrenzende Zelle

```vb
# Überprüfen Sie die angrenzende Zelle
#
# Zählt Nicht-Erdgeometrie-Datensätze in einer Zelle.
#
# Integer – die Anzahl der von GetStaticTiles empfangenen Triplets graphic/Z/hue. Im aktuellen
# Mandanten werden Static, Multi und Item berücksichtigt: Mehrere Datensätze gleicher Höhe
# werden separat gezählt. Ein leeres Feld/eine andere Karte ergibt 0. Dabei handelt es sich
# nicht um die Nummer der Ausstattungsschicht, nicht um die Anzahl der Stockwerke, nicht um die
# Anzahl der eindeutigen Höhen und nicht um Boolean.

SUB Main()
    # Das Fehlen von Aufzeichnungen ist kein Beweis für den Landübergang. Auch das Vorhandensein
    # einer Aufnahme beweist nicht, dass es sich um eine Wand handelt.

    # Das Fehlen von Aufzeichnungen ist kein Beweis für den Landübergang. Auch das Vorhandensein einer Aufnahme beweist nicht, dass es sich um eine Wand handelt.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR count = UO.GetLayerCount(x, y, UO.WorldNum())
    IF count > 0 THEN
        UO.Print('Non-land geometry exists: ' + CStr(count))
    ELSE
        UO.Print('No loaded non-land records')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Fehlen von Aufzeichnungen ist kein Beweis für den Landübergang. Auch das Vorhandensein einer Aufnahme beweist nicht, dass es sich um eine Wand handelt.

---

[ru](API-UO-GetLayerCount) · [en](API-UO-GetLayerCount-en) · [uk](API-UO-GetLayerCount-uk) · [de](API-UO-GetLayerCount-de) · [fr](API-UO-GetLayerCount-fr) · [it](API-UO-GetLayerCount-it) · [es](API-UO-GetLayerCount-es) · [zh-tw](API-UO-GetLayerCount-zh-tw) · [ja](API-UO-GetLayerCount-ja) · [ko](API-UO-GetLayerCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
