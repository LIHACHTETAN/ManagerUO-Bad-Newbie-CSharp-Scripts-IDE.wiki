# UO.GetQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Anzahl der Einheiten in einem Artikelstapel.

## Genaue Syntax

```text
UO.GetQuantity(ObjID:Any) -> Any
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(id:String) -> Integer
```

## Parameter

- `id` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self. Für diesen Befehl ist id erforderlich.
- `ObjID` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self. Für diesen Befehl ist id erforderlich.

## Rückgabewert

Integer – Feld Amount eines bestimmten Artikels. Ein Stapel von 1000-Einheiten gibt normalerweise 1000 zurück; Einzelstück - 1. Für den unbekannten serial und für das Zeichen wird 0 zurückgegeben. Dies ist weder die Anzahl der untergeordneten Gegenstände in der Truhe noch das items-Limit des Befehls MassMove.

## Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetQuantity

Liest die Anzahl der Einheiten in einem Artikelstapel. Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet. Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

```csharp
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetQuantity`.

#### 2. GetQuantity

Die `GetQuantity`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetQuantity` aufgerufen.

```csharp
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetQuantity`.

#### 3. ExecuteClientApiCompatibility

Die `ExecuteClientApiCompatibility`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetQuantity` aufgerufen.

```csharp
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 4. GetQuantity

Die `GetQuantity`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetQuantity`.

Ergebnis des externen Befehls: Integer – Feld Amount eines bestimmten Artikels. Ein Stapel von 1000-Einheiten gibt normalerweise 1000 zurück; Einzelstück - 1. Für den unbekannten serial und für das Zeichen wird 0 zurückgegeben. Dies ist weder die Anzahl der untergeordneten Gegenstände in der Truhe noch das items-Limit des Befehls MassMove.


## Beispiele

### Zeigen Sie die Größe des gefundenen Stapels an

```vb
# Zeigen Sie die Größe des gefundenen Stapels an
#
# Liest die Anzahl der Einheiten in einem Artikelstapel.
#
# Integer – Feld Amount eines bestimmten Artikels. Ein Stapel von 1000-Einheiten gibt
# normalerweise 1000 zurück; Einzelstück - 1. Für den unbekannten serial und für das Zeichen
# wird 0 zurückgegeben. Dies ist weder die Anzahl der untergeordneten Gegenstände in der Truhe
# noch das items-Limit des Befehls MassMove.

SUB Main()
    # FindType sucht im Rucksack nach type Gold beliebiger Farbe.
    # gold enthält einen serial, daher gilt amount nur für einen gefundenen Stapel.

    # FindType sucht im Rucksack nach type Gold beliebiger Farbe.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold <> '' THEN
        VAR amount = UO.GetQuantity(gold)
        UO.Print('Units in this stack: ' + STR(amount))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FindType sucht im Rucksack nach type Gold beliebiger Farbe.
- gold enthält einen serial, daher gilt amount nur für einen gefundenen Stapel.

### Mindestmenge prüfen

```vb
# Mindestmenge prüfen
#
# Liest die Anzahl der Einheiten in einem Artikelstapel.
#
# Integer – Feld Amount eines bestimmten Artikels. Ein Stapel von 1000-Einheiten gibt
# normalerweise 1000 zurück; Einzelstück - 1. Für den unbekannten serial und für das Zeichen
# wird 0 zurückgegeben. Dies ist weder die Anzahl der untergeordneten Gegenstände in der Truhe
# noch das items-Limit des Befehls MassMove.

SUB Main()
    # id=sample – zuletzt verwendeter Artikel.
    # 50 bedeutet diejenigen in diesem Stapel. Die 50 der einzelnen items werden hier nicht
    # mitgezählt.

    # id=sample – zuletzt verwendeter Artikel.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        IF UO.GetQuantity(sample) >= 50 THEN
            UO.Print('At least 50 units in this item')
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- id=sample – zuletzt verwendeter Artikel.
- 50 bedeutet diejenigen in diesem Stapel. Die 50 der einzelnen items werden hier nicht mitgezählt.

### Unterscheiden Sie die Anzahl der Stapel von den Einheiten

```vb
# Unterscheiden Sie die Anzahl der Stapel von den Einheiten
#
# Liest die Anzahl der Einheiten in einem Artikelstapel.
#
# Integer – Feld Amount eines bestimmten Artikels. Ein Stapel von 1000-Einheiten gibt
# normalerweise 1000 zurück; Einzelstück - 1. Für den unbekannten serial und für das Zeichen
# wird 0 zurückgegeben. Dies ist weder die Anzahl der untergeordneten Gegenstände in der Truhe
# noch das items-Limit des Befehls MassMove.

SUB Main()
    # FindCount bezieht sich auf die letzten Suchergebnisse; GetQuantity - zu einem serial.
    # Zahlen können stark variieren. MassMove quantity begrenzt den gesamten items, einschließlich
    # Stapel.

    # FindCount bezieht sich auf die letzten Suchergebnisse; GetQuantity - zu einem serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    VAR stacks = UO.FindCount()
    IF item <> '' THEN
        VAR units = UO.GetQuantity(item)
        UO.Print('Matching items: ' + STR(stacks))
        UO.Print('Units in selected item: ' + STR(units))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FindCount bezieht sich auf die letzten Suchergebnisse; GetQuantity - zu einem serial.
- Zahlen können stark variieren. MassMove quantity begrenzt den gesamten items, einschließlich Stapel.

---

[ru](API-UO-GetQuantity) · [en](API-UO-GetQuantity-en) · [uk](API-UO-GetQuantity-uk) · [de](API-UO-GetQuantity-de) · [fr](API-UO-GetQuantity-fr) · [it](API-UO-GetQuantity-it) · [es](API-UO-GetQuantity-es) · [zh-tw](API-UO-GetQuantity-zh-tw) · [ja](API-UO-GetQuantity-ja) · [ko](API-UO-GetQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
