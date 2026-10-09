# UO.ObjAtLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Findet einen Gegenstand auf der angegebenen Ebene der Ausrüstung Ihres eigenen Charakters.

## Genaue Syntax

```text
UO.ObjAtLayer(LayerType:Any) -> Integer
UO.ObjAtLayer(layer:String) -> Any
```

## Parameter

- `layer` — Ein erforderliches Argument: Layer-Nummer 1..29 oder ein String-Name aus der Liste unten. Die Nummer 0 und der Name Invalid ergeben 0. Groß-/Kleinschreibung und nachgestellte Leerzeichen des Namens werden ignoriert. Ein unbekannter Zeichenfolgenname verursacht einen Skriptfehler; Die Zahlenfolge "1" ersetzt nicht die Zahl 1.
- `LayerType` — Ein erforderliches Argument: Layer-Nummer 1..29 oder ein String-Name aus der Liste unten. Die Nummer 0 und der Name Invalid ergeben 0. Groß-/Kleinschreibung und nachgestellte Leerzeichen des Namens werden ignoriert. Ein unbekannter Zeichenfolgenname verursacht einen Skriptfehler; Die Zahlenfolge "1" ersetzt nicht die Zahl 1.

## Rückgabewert

Die numerische Form gibt Integer – serial für das Element oder 0 für eine leere/ungültige Ebene zurück. Die Zeichenfolgenform gibt String der Form "0x40001001" zurück, wenn das Element gefunden wird, andernfalls Integer 0. Dies ist die ID des Artikels, nicht die Schichtnummer, graphic/type oder die Menge. Die Any-Zeichenfolgenformatmetadaten spiegeln zwei mögliche Ergebnistypen wider.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Die self-Gerätedaten werden überprüft. Das Team öffnet die Tasche nicht, legt den Artikel nicht an und sendet auch keine Inspektionsanfrage.
- Zahlen außerhalb von 1..29 ergeben 0 ohne Modulo-Konvertierung in 256; Beispielsweise kann 257 nicht die rechte Hand auswählen.
- Alle unterstützten numerischen Ebenen und Zeichenfolgennamen:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ObjAtLayer

Findet einen Gegenstand auf der angegebenen Ebene der Ausrüstung Ihres eigenen Charakters.

Eingetragene Formulare:
```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
public InjectionValue ObjAtLayer(string layer)
        {
            var id = bridge.ObjAtLayer(ConvertLayer(layer));
            if (id == 0)
                return InjectionValue.Zero;

            return new InjectionValue("0x" + id.ToString("X8"));
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ObjAtLayer`.

#### 2. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
case "objatlayer":
                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String
                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 3. GetObject

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die Gerätedaten self werden überprüft. Das Team öffnet die Tasche nicht, legt den Artikel nicht an und sendet auch keine Inspektionsanfrage.

Getestetes Fragment C#:
```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetObject`.

#### 4. GetObject

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Zahlen außerhalb von 1..29 ergeben 0 ohne Modulo-Konvertierung in 256; Beispielsweise kann 257 nicht die rechte Hand auswählen.

Getestetes Fragment C#:
```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetObject`.

#### 5. GetObject

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Alle unterstützten numerischen Ebenen und Zeichenfolgennamen:

Getestetes Fragment C#:
```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetObject`.

#### 6. GetObject

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.

Getestetes Fragment C#:
```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; Funktion `GetObject`.

#### 7. ObjAtLayer

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.

Getestetes Fragment C#:
```csharp
public int ObjAtLayer(int layer) => Invoke(() =>
            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank
                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)
                : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ObjAtLayer`.

Die numerische Form gibt Integer – serial für das Element oder 0 für eine leere/ungültige Ebene zurück. Die Zeichenfolgenform gibt String der Form "0x40001001" zurück, wenn das Element gefunden wird, andernfalls Integer 0. Dies ist die ID des Artikels, nicht die Schichtnummer, graphic/type oder die Menge. Die Any-Zeichenfolgenformatmetadaten spiegeln zwei mögliche Ergebnistypen wider.


## Beispiele

### Element rechts nach Ebenenname

```vb
# Element rechts nach Ebenenname
#
# Findet einen Gegenstand auf der angegebenen Ebene der Ausrüstung Ihres eigenen Charakters.
#
# Die numerische Form gibt Integer - serial für das Element oder 0 für eine leere/ungültige Ebene zurück.
# Die Zeichenfolgenform gibt String der Form "0x40001001" zurück, wenn das Element gefunden wird, andernfalls Integer 0. Dies
# ID des Artikels, nicht die Schichtnummer, graphic/type oder Menge. Metadaten Any-Stringform
# spiegeln zwei mögliche Arten von Ergebnissen wider.

SUB Main()
    # Rhand wählt die Ebene 1 aus. Bei Erfolg, hand — hex-string; falls nicht vorhanden, die Nummer 0.
    # Mit STR können Sie beide möglichen Typen anzeigen. Das Ergebnis ist nicht mit graphic-Waffen zu verwechseln.

    VAR hand = UO.ObjAtLayer('Rhand')
    IF hand <> 0 THEN
        UO.Print('Right hand serial: ' + STR(hand))
    ELSE
        UO.Print('Right hand is empty or unavailable')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Rhand wählt die Ebene 1 aus. Bei Erfolg, hand — hex-string; falls nicht vorhanden, die Nummer 0.
- Mit STR können Sie beide möglichen Typen anzeigen. Das Ergebnis ist nicht mit graphic-Waffen zu verwechseln.

### Zahlenebene und Artikeleigenschaften

```vb
# Zahlenebene und Artikeleigenschaften
#
# Findet einen Gegenstand auf der angegebenen Ebene der Ausrüstung Ihres eigenen Charakters.
#
# Die numerische Form gibt Integer - serial für das Element oder 0 für eine leere/ungültige Ebene zurück.
# Die Zeichenfolgenform gibt String der Form "0x40001001" zurück, wenn das Element gefunden wird, andernfalls Integer 0. Dies
# ID des Artikels, nicht die Schichtnummer, graphic/type oder Menge. Metadaten Any-Stringform
# spiegeln zwei mögliche Arten von Ergebnissen wider.

SUB Main()
    # Die Nummer 2 wählt TwoHanded aus. Dieses Formular gibt immer Integer zurück.
    # Exists prüft, ob die Eigenschaften des Elements gelesen werden können. GetGraphic gibt ein separates Ergebnis zurück
    # type.

    VAR item = UO.ObjAtLayer(2)
    IF UO.Exists(item) THEN
        UO.Print('Two-handed layer serial: ' + STR(item))
        UO.Print('Graphic: ' + UO.GetGraphic(item))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Nummer 2 wählt TwoHanded aus. Dieses Formular gibt immer Integer zurück.
- Exists prüft, ob die Eigenschaften des Elements gelesen werden können. GetGraphic gibt einen separaten type zurück.

### Holen Sie sich den Rucksack und prüfen Sie, ob die Schicht ungültig ist

```vb
# Holen Sie sich den Rucksack und prüfen Sie, ob die Schicht ungültig ist
#
# Findet einen Gegenstand auf der angegebenen Ebene der Ausrüstung Ihres eigenen Charakters.
#
# Die numerische Form gibt Integer - serial für das Element oder 0 für eine leere/ungültige Ebene zurück.
# Die Zeichenfolgenform gibt String der Form "0x40001001" zurück, wenn das Element gefunden wird, andernfalls Integer 0. Dies
# ID des Artikels, nicht die Schichtnummer, graphic/type oder Menge. Metadaten Any-Stringform
# spiegeln zwei mögliche Arten von Ergebnissen wider.

SUB Main()
    # 21 - Schicht Backpack; Ergebnis 0 ist vor dem Laden der Ausrüstung möglich.
    # 257 liegt außerhalb der Liste und gibt immer 0 aus. Dies ist keine alternative Bezeichnung für die 1-Schicht.

    VAR bag = UO.ObjAtLayer(21)
    VAR invalid = UO.ObjAtLayer(257)
    UO.Print('Backpack serial: ' + STR(bag))
    UO.Print('Invalid layer: ' + STR(invalid))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 21 - Schicht Backpack; Ergebnis 0 ist vor dem Laden der Ausrüstung möglich.
- 257 liegt außerhalb der Liste und gibt immer 0 aus. Dies ist keine alternative Bezeichnung für die 1-Schicht.

---

[ru](API-UO-ObjAtLayer) · [en](API-UO-ObjAtLayer-en) · [uk](API-UO-ObjAtLayer-uk) · [de](API-UO-ObjAtLayer-de) · [fr](API-UO-ObjAtLayer-fr) · [it](API-UO-ObjAtLayer-it) · [es](API-UO-ObjAtLayer-es) · [zh-tw](API-UO-ObjAtLayer-zh-tw) · [ja](API-UO-ObjAtLayer-ja) · [ko](API-UO-ObjAtLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
