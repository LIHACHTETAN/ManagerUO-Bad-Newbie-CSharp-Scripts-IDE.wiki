# UO.EquipT

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Findet den Gegenstand des angegebenen graphic/type im Rucksack und versucht, ihn auf der angegebenen Zeichenebene abzulegen. So können Sie beispielsweise einen Dolch ohne gespeicherten serial ausrüsten. Das Team wählt den Körper des Charakters nicht aus: 0x0190/0x0191 sind hier keine geeigneten Beispiele für Waffen.

## Ebenennamen und -nummern

| Nummer | Gültige Zeichenfolgennamen |
| ---: | --- |
| 0 | `Invalid` |
| 1 | `Rhand`, `RightHand`, `OneHanded` |
| 2 | `Lhand`, `LeftHand`, `TwoHanded` |
| 3 | `Shoes` |
| 4 | `Pants` |
| 5 | `Shirt` |
| 6 | `Hat`, `Helmet` |
| 7 | `Gloves` |
| 8 | `Ring` |
| 9 | `Talisman` |
| 10 | `Neck`, `Necklace` |
| 11 | `Hair` |
| 12 | `Waist` |
| 13 | `Torso` |
| 14 | `Brace`, `Bracelet` |
| 15 | `Face` |
| 16 | `Beard` |
| 17 | `Tunic` |
| 18 | `Ear`, `Earrings` |
| 19 | `Arms` |
| 20 | `Cloak` |
| 21 | `Bpack`, `Backpack`, `BackpackLayer` |
| 22 | `Robe` |
| 23 | `Skirt` |
| 24 | `Legs` |
| 25 | `Mount` |
| 26 | `Rstk`, `ShopBuyRestock` |
| 27 | `NRstk`, `ShopBuy` |
| 28 | `Sell`, `ShopSell` |
| 29 | `Bank` |

Ein erkennbarer Name macht die Schicht nicht zum Tragen eines Kleidungsstücks geeignet. Invalid (0) wird abgelehnt; Die Magazin-, Bank-, Haar- und Reittierschichten sind keine regulären Waffenplätze. Um den Gegenstand auszurüsten, muss er über die entsprechenden Daten wearable/layer verfügen.

## Genaue Syntax

```text
UO.EquipT(layer:Any, type:Any) -> Unit
UO.EquipT(layer:Integer, type:Integer) -> Integer
```

## Parameter

- `layer` — Ausrüstungsebene. Linie "Rhand" – rechte Hand (1), "Lhand" – linke Hand (2); eine numerische Zahl ist ebenfalls akzeptabel. Alle erkannten Namen werden in der Layertabelle aufgelistet. Die Zeichenfolge "1" ersetzt nicht die Zahl 1: Ein unbekannter Zeichenfolgenname verursacht einen Fehler. Wählen Sie die tatsächliche Ebene des Dings selbst aus: Der Befehl ändert seinen gültigen Steckplatz nicht.
- `type` — Ein graphic-Gegenstand, zum Beispiel 0x0F51 – ein Dolch. Dies ist nicht serial einer bestimmten Sache und nicht graphic des Körpers mobile. Zahl oder numerische hex-Zeichenfolge. Farbe ist nicht angegeben: Es wird nach jedem hue gesucht; Die Suche umfasst rekursiv die geladenen Unterbehälter des Rucksacks. -1/0xFFFF wie wildcard-Suchen hier sind für die Waffenauswahl praktisch nutzlos: Das erste, was möglicherweise nicht mit der Ebene übereinstimmt, wird genommen.

## Rückgabewert

Das Ergebnis hängt von der Art der Argumente ab. Zwei genaue Integer (z. B. 1, 0x0F51) wählen die Form Equipt aus und geben Integer 1/TRUE zurück, wenn der Client die Ausrüstungsaktion akzeptiert hat, andernfalls 0/FALSE. Die Zeichenfolge layer oder type verwendet die allgemeine Form EquipT mit dem Ergebnis Unit: kein Wert, weisen Sie den Aufruf keiner Variablen zu. Die Schreibweise des Befehls ändert nichts an der Form. Kein Formular wartet auf Serverbestätigung; Sie können den Artikel, den Sie bereits tragen, über ObjAtLayer und GetType überprüfen.

## Verhalten

- Beide Argumente sind erforderlich. Zunächst sucht FindType nach einem Gegenstand im Rucksack, anschließend prüft Equip dessen Eignung. Die Suche aktualisiert die Gesamtergebnisse FindItem/FindCount/GetFoundItems. Bei mehreren Treffern wird das erste für die Suche geeignete Element ausgewählt; Es gibt keine separate Auswahl nach Qualität, hue oder Name.
- Der Client überprüft das wearable-Flag, die tatsächliche Ebene des Dings (1..29) und die Fähigkeit, es anzuheben. Der Artikel muss geladen sein. Darüber hinaus entscheidet der Server, ob es getragen werden darf; Eine akzeptierte lokale Anfrage ist kein Erfolg.
- Wenn kein Element vorhanden ist, zeigt das Formular Unit die Meldung No item found an; Die numerische Form gibt 0 zurück. Wenn Sie einen bestimmten Artikel nach Farbe/serial auswählen müssen, verwenden Sie separate FindType und Equip. [UO.Equip](API-UO-Equip-de) akzeptiert ID des gefundenen Artikels.
- Während Sie auf eine Antwort warten, starten Sie nicht gleichzeitig eine weitere Artikelübertragung. Überprüfen Sie die Ebenenänderungen, anstatt die Aktion endlos zu wiederholen.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. EquipT

Die allgemeine Form wandelt type um, sucht nach backpack und wandelt den Namen/die Nummer in layer um.

Der Aufruf endet mit Unit; das Ergebnis bridge.Equip wird nicht an das Skript übergeben.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EquipT`.

#### 2. ExecuteLegacyManualAlias

Das Formular Integer/Integer führt die gleiche Suche durch und gibt das Ergebnis bridge.Equip zurück.

Kein Artikel - 0; Das gefundene serial ist nicht selbst das Ergebnis dieses Befehls.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 3. Equip

Überprüft wearable, Artikelschicht, holt dann Ausrüstung ab und sendet sie.

1 bedeutet eine akzeptierte lokale Aktion, keine bestätigte Serverantwort.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Equip`.

Nachfolgend finden Sie die vollständige benutzerdefinierte Funktion mit begrenzter Wartezeit. Dies ist ein Beispielskript, kein separater integrierter Befehl.


## Beispiele

### Rüste den Dolch nach Layer-String-Name aus

```vb
SUB Main()
    IF UO.Connected() THEN
        # Rhand - Schicht 1. 0x0F51 - graphic Dolch im Rucksack.
        # Die Zeichenfolgenform gibt Unit: call als separate Zeile zurück.
        UO.EquipT("Rhand", 0x0F51)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Zeile Rhand wählt die rechte Ebene aus. Der Dolch muss in einem beladenen Rucksack erreichbar sein. Jede Farbe; die Anzahl der Argumente beträgt immer zwei.

### Fehler im Nummernformular behandeln

```vb
SUB Main()
    # Beide Argumente Integer: Das Ergebnis 1/0 liegt vor.
    VAR accepted = UO.Equipt(1, 0x0F51)
    IF accepted = FALSE THEN
        UO.Print("Dagger equip request was not accepted")
        RETURN
    END IF
    # Der Server sendet möglicherweise später eine Bestätigung.
    WAIT(300)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        UO.AddObject("equipped_dagger", worn)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1 - Ebene, 0x0F51 - type. FALSE entspricht nur in der numerischen Form des Ergebnisses 0. 300 ms – kurzes Warten auf ein Beispiel; Das Fehlen einer Sache danach ist kein Beweis für einen endgültigen Serverausfall.

### Volle Funktion: Anlegen und auf das gewünschte type warten

```vb
FUNCTION EnsureDagger(timeoutMs)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        RETURN TRUE
    END IF
    IF NOT UO.Equipt(1, 0x0F51) THEN
        RETURN FALSE
    END IF
    VAR started = Now()
    WHILE Now() - started < timeoutMs
        WAIT(50)
        worn = UO.ObjAtLayer(1)
        IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
            RETURN TRUE
        END IF
    WEND
    RETURN FALSE
END FUNCTION

SUB Main()
    # timeoutMs=2000 legt die maximale Wartezeit in Millisekunden fest. Die Überprüfung aller 50-ms sendet keine Neuausrüstung. TRUE dieser benutzerdefinierten Funktion bedeutet, dass der Client bereits das gewünschte type auf der Ebene sieht; Dies ist eine stärkere Prüfung als die Rückkehr von Equipt zur Annahme der Anfrage.
    IF UO.Connected() AndAlso NOT EnsureDagger(2000) THEN
        UO.Print("Dagger was not confirmed within the timeout")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- timeoutMs=2000 legt die maximale Wartezeit in Millisekunden fest. Die Überprüfung aller 50-ms sendet keine Neuausrüstung. TRUE dieser benutzerdefinierten Funktion bedeutet, dass der Client bereits das gewünschte type auf der Ebene sieht; Dies ist eine stärkere Prüfung als die Rückkehr von Equipt zur Annahme der Anfrage.

---

[ru](API-UO-EquipT) · [en](API-UO-EquipT-en) · [uk](API-UO-EquipT-uk) · [de](API-UO-EquipT-de) · [fr](API-UO-EquipT-fr) · [it](API-UO-EquipT-it) · [es](API-UO-EquipT-es) · [zh-tw](API-UO-EquipT-zh-tw) · [ja](API-UO-EquipT-ja) · [ko](API-UO-EquipT-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
