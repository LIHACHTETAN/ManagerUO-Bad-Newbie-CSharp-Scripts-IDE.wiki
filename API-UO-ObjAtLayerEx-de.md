# UO.ObjAtLayerEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest ein Element/Container in der angegebenen Ebene für das angegebene geladene Zeichen.

## Genaue Syntax

```text
UO.ObjAtLayerEx(LayerType:Any, PlayerID:Any) -> Integer
```

## Parameter

- `LayerType` — Numerische Layernummer 1..29. Akzeptiert eine Ganzzahl oder eine numerische Zeichenfolge, z. B. 26 oder "0x1A". Die String-Namen Rhand/ShopBuyRestock und die Layer-Konstanten bare werden hier nicht in Zahlen umgewandelt. Verwenden Sie eine Zahl.
- `PlayerID` — Serial-Zeichen/mobile, eine Zahl, eine hex-Zeichenfolge oder ein auflösbarer Objektname, z. B. "self"/"lasttarget". Graphic/type des Artikels oder ID des Behälters selbst sind nicht geeignet.

## Rückgabewert

Integer: serial des Artikels/Containers auf dem Layer oder 0, wenn der Layer leer/unbekannt ist, die Nummer ungültig ist oder kein Mobile geladen ist. Dies ist nicht Boolean oder die Layer-Nummer.

## Verhalten

- Das Lesen erfolgt lokal, ohne target, Kauf, Containeröffnung und Netzwerkanfrage.
- Der Bereich 1..29 wird überprüft. Das Konvertieren eines ungeeigneten Zeichenfolgenparameters kann zu einem Fehler führen. Anstelle einer Nummer sollte kein beliebiger Layername übergeben werden.
- Für Ihren eigenen Charakter mit einem String-Layer-Namen steht ein separates UO.ObjAtLayer zur Verfügung. Verwechseln Sie layer nicht mit world Z, dem statischen Index oder der Gump-Koordinate.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Durch lokales Arg wird PlayerID und numerisches LayerType aufgelöst.

Dies ist ein allgemeiner Zahlenkonverter/serial, nicht ConvertLayer.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ObjAtLayerEx

Im Spielstream wird der Layer 1..29 überprüft und nach Mobile nach ID gesucht. FindItemByLayer liest den Slot dieses mobile.

Gibt serial vom Steckplatz zurück, andernfalls 0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ObjAtLayerEx`.

Die Beispiele zeigen verschiedene Speicherebenen und den sicheren Umgang mit einem fehlenden Ergebnis.


## Beispiele

### Erhalten Sie einen Vorratsbehälter und listen Sie die Artikel auf

```vb
SUB Main()
    # ShopBuyRestock: vendor layer 26 (0x1A). Er selbst kauft nichts.
    # lasttarget muss ID des ausgewählten NPC-Verkäufers enthalten.
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF

    # An ObjAtLayerEx wird eine numerische Zahl übertragen, nicht die Zeichenfolge ShopBuyRestock.
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("ShopBuyRestock container is not loaded")
        RETURN
    END IF
    UO.Print("Shop container ID: " + CStr(shop))

    # Nur direkt geladene Inhalte. Für die Verschachtelung fallen keine Kosten an.
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        UO.Print(UO.GetName(item) + " | ID: " + CStr(item))
        UO.Print("Graphic: " + CStr(UO.GetType(item)))
        i = i + 1
    WEND
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- LayerType=26; PlayerID=vendor; shop - serial-Container. Bei GetContent wird shop übertragen, nicht die Layer-Nummer.
- Das Array wird von 0 bis zur Länge minus 1 indiziert. Jedes Element ist serial. Ein leeres Array bedeutet, dass keine unmittelbaren Elemente geladen sind; Der Kauf wird nicht erfüllt.

### Wählen Sie die Produkte des gewünschten graphic aus und zählen Sie die Einheiten

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("Shop layer is not loaded")
        RETURN
    END IF
    # Demo graphic Stoff. Ersetzen Sie das erforderliche graphic/type.
    VAR wantedType = 0x1766
    VAR stacks = 0
    VAR units = 0
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        IF UO.GetType(item) = wantedType THEN
            stacks = stacks + 1
            # GetQuantity liest die Anzahl der Einheiten in einem bestimmten Stapel.
            units = units + UO.GetQuantity(item)
        END IF
        i = i + 1
    WEND
    UO.Print("Stacks: " + CStr(stacks) + " | Units: " + CStr(units))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- wantedType ist graphic und item ist ID eines separaten Artikels. stacks zählt Datensätze/Stapel; units addiert die darin enthaltene Menge.
- Hierbei handelt es sich um die bereits erhaltene Menge, nicht um den Restbetrag, der durch einen zukünftigen Kauf garantiert wird. Hier ist kein Preis angegeben.

### Vergleichen Sie drei Geschäftsebenen während des gesamten Verfahrens

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    # Jede Schicht wird separat gelesen. Die Namen unten sind Signaturen, die Zahlen sind Parameter API.
    ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk")
    ShowVendorLayer(vendor, 27, "ShopBuy / NRstk")
    ShowVendorLayer(vendor, 28, "ShopSell / Sell")
END SUB

SUB ShowVendorLayer(vendor, layerNumber, caption)
    VAR container = UO.ObjAtLayerEx(layerNumber, vendor)
    IF container = 0 THEN
        UO.Print(caption + ": not loaded")
        RETURN
    END IF
    VAR items = UO.GetContent(container)
    UO.Print(caption + " | Container ID: " + CStr(container))
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ShowVendorLayer wird vollständig deklariert. vendor – ID NPC, layerNumber – 26/27/28, caption – nur Signatur.
- Die Container sind dem Kunden möglicherweise unbekannt. 0 wird vor GetContent überprüft: Ein explizites GetContent(0) würde bedeuten, dass nach Gegenständen am Boden gefragt wird, was hier nicht erforderlich ist.

---

[ru](API-UO-ObjAtLayerEx) · [en](API-UO-ObjAtLayerEx-en) · [uk](API-UO-ObjAtLayerEx-uk) · [de](API-UO-ObjAtLayerEx-de) · [fr](API-UO-ObjAtLayerEx-fr) · [it](API-UO-ObjAtLayerEx-it) · [es](API-UO-ObjAtLayerEx-es) · [zh-tw](API-UO-ObjAtLayerEx-zh-tw) · [ja](API-UO-ObjAtLayerEx-ja) · [ko](API-UO-ObjAtLayerEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
