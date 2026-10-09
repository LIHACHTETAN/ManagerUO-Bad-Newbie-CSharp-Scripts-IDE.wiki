# UO.GetPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den bekannten Item.Price des Clients für das serial-Element.

## Genaue Syntax

```text
UO.GetPrice(ObjID:Any) -> Any
```

## Parameter

- `ObjID` — Serial-Objekt oder unterstützter Name self/backpack/lasttarget/gespeichertes Objekt; Numerische Zeichenfolgen und 0x-Zeichenfolgen sind von runtime zulässig.

## Rückgabewert

Integer - unchecked-Konvertierung von uint Item.Price zu int. Fehlendes Element ergibt 0; Preise über 2147483647 werden als negative int angezeigt.

## Verhalten

- Das Team fordert keinen Anbietervorschlag an. Der Wert hängt von den zuvor vom Client empfangenen Daten ab. Null kann auf einen unbekannten/Null-Preis oder das Fehlen eines Artikels hinweisen; Um das Objekt zu überprüfen, verwenden Sie Exists.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest die bekannte Item.Price des Clients für das serial-Element. Zu diesem Zeitpunkt werden `GetPrice` aufgerufen. Das Team fordert keinen Anbietervorschlag an. Der Wert hängt von den zuvor vom Client empfangenen Daten ab. Null kann auf einen unbekannten/Null-Preis oder das Fehlen eines Artikels hinweisen; Um das Objekt zu überprüfen, verwenden Sie Exists.

```csharp
case "getprice":
                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetPrice

Die `GetPrice`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetPrice`.

Ergebnis des externen Befehls: Integer - unchecked-Konvertierung von uint Item.Price nach int. Fehlendes Element ergibt 0; Preise über 2147483647 werden als negative int angezeigt.


## Beispiele

### Preis des ausgewählten Artikels

```vb
# Preis des ausgewählten Artikels
#
# Liest den bekannten Item.Price des Clients für das serial-Element.
#
# Integer - unchecked-Konvertierung von uint Item.Price zu int. Fehlendes Element ergibt 0;
# Preise über 2147483647 werden als negative int angezeigt.

SUB Main()
    # Das Ergebnis wird zwischengespeichert Item.Price.

    # Das Ergebnis wird zwischengespeichert Item.Price.
    VAR item = UO.LastTarget()
    IF UO.Exists(item) THEN
        VAR price = UO.GetPrice(item)
        UO.Print(STR(price))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Ergebnis wird zwischengespeichert Item.Price.

### Null serial

```vb
# Null serial
#
# Liest den bekannten Item.Price des Clients für das serial-Element.
#
# Integer - unchecked-Konvertierung von uint Item.Price zu int. Fehlendes Element ergibt 0;
# Preise über 2147483647 werden als negative int angezeigt.

SUB Main()
    # Das fehlende Element ergibt 0.

    # Das fehlende Element ergibt 0.
    VAR price = UO.GetPrice(0)
    UO.Print(STR(price))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das fehlende Element ergibt 0.

### Preisschnappschuss

```vb
# Preisschnappschuss
#
# Liest den bekannten Item.Price des Clients für das serial-Element.
#
# Integer - unchecked-Konvertierung von uint Item.Price zu int. Fehlendes Element ergibt 0;
# Preise über 2147483647 werden als negative int angezeigt.

SUB Main()
    # Nur ein neuer Aufruf liest das Modell erneut; Die Pause selbst verlangt keinen Preis.

    # Nur ein neuer Aufruf liest das Modell erneut; Die Pause selbst verlangt keinen Preis.
    VAR item = UO.LastTarget()
    VAR before = UO.GetPrice(item)
    WAIT(500)
    VAR after = UO.GetPrice(item)
    UO.Print(STR(before)+' '+STR(after))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nur ein neuer Aufruf liest das Modell erneut; Die Pause selbst verlangt keinen Preis.

---

[ru](API-UO-GetPrice) · [en](API-UO-GetPrice-en) · [uk](API-UO-GetPrice-uk) · [de](API-UO-GetPrice-de) · [fr](API-UO-GetPrice-fr) · [it](API-UO-GetPrice-it) · [es](API-UO-GetPrice-es) · [zh-tw](API-UO-GetPrice-zh-tw) · [ja](API-UO-GetPrice-ja) · [ko](API-UO-GetPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
