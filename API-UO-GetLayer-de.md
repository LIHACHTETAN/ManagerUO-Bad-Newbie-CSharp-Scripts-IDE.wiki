# UO.GetLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den tatsächlichen Ausrüstungslayer des Artikels und konvertiert ihn in den Layernamen Basic.

## Genaue Syntax

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```

## Parameter

- `id` — Serial eines bestimmten Objekts oder eines auflösbaren Alias, z. B. "self", "backpack", "lasttarget" oder der gespeicherte Name AddObject. Graphic/type wird hier nicht übertragen. Das Formular ohne Argumente verwendet self.

## Rückgabewert

String ist der Name der Ebene, z. B. "Rhand", "Lhand", "Hat", "Bpack" oder "Mount". Der erste kanonische Name für die Layer-Nummer wird zurückgegeben, sodass Helmet als "Hat" und Backpack als "Bpack" ausgegeben wird. Nullschicht, unbekanntes Element oder self ergibt "Invalid". Eine unbekannte Zahl ungleich Null wird als "0xNN" formatiert. Dies ist nicht die Höhe serial, nicht graphic und nicht Z.

## Verhalten

- Der Befehl liest die lokalen Daten des Clients. Es sendet kein target und ändert das Objekt auf dem Server nicht.
- Die Zahl 0 kann ein gültiger Datenwert sein. Überprüfen Sie die Abwesenheit eines Objekts anhand von Exists(serial) und nicht nur anhand des Werts seiner Eigenschaft.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetLayer

Liest den tatsächlichen Ausrüstungslayer des Artikels und konvertiert ihn in den Layernamen Basic. Der Befehl liest die lokalen Daten des Clients. Es sendet kein target und ändert das Objekt auf dem Server nicht. Die Zahl 0 kann ein gültiger Datenwert sein. Überprüfen Sie die Abwesenheit eines Objekts anhand von Exists(serial) und nicht nur anhand des Werts seiner Eigenschaft.

```csharp
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetLayer`.

#### 2. GetLayer

Die `GetLayer`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetLayer` aufgerufen.

```csharp
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetLayer`.

#### 3. GetLayer

Die `GetLayer`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLayer`.

Zusammenfassung der externen Befehle: String ist der Name der Ebene, z. B. "Rhand", "Lhand", "Hat", "Bpack" oder "Mount". Der erste kanonische Name für die Layer-Nummer wird zurückgegeben, sodass Helmet als "Hat" und Backpack als "Bpack" ausgegeben wird. Nullschicht, unbekanntes Element oder self ergibt "Invalid". Eine unbekannte Zahl ungleich Null wird als "0xNN" formatiert. Dies ist nicht die Höhe serial, nicht graphic und nicht Z.


## Beispiele

### Bestimmen Sie die Ebene des Objekts in der rechten Hand

```vb
# Bestimmen Sie die Ebene des Objekts in der rechten Hand
#
# Liest den tatsächlichen Ausrüstungslayer des Artikels und konvertiert ihn in den Layernamen
# Basic.
#
# String ist der Name der Ebene, z. B. "Rhand", "Lhand", "Hat", "Bpack" oder "Mount". Der erste
# kanonische Name für die Layer-Nummer wird zurückgegeben, sodass Helmet als "Hat" und Backpack
# als "Bpack" ausgegeben wird. Nullschicht, unbekanntes Element oder self ergibt "Invalid". Eine
# unbekannte Zahl ungleich Null wird als "0xNN" formatiert. Dies ist nicht die Höhe serial,
# nicht graphic und nicht Z.

SUB Main()
    # ObjAtLayer("Rhand") wählt ein Element auf der rechten Seite aus; 0 bedeutet leerer Steckplatz.
    # GetLayer empfängt serial des gefundenen Elements und gibt die Zeichenfolge "Rhand" zurück.

    # ObjAtLayer("Rhand") wählt ein Element auf der rechten Seite aus; 0 bedeutet leerer Steckplatz.
    VAR item = UO.ObjAtLayer('Rhand')
    IF item <> 0 THEN
        VAR layer = UO.GetLayer(item)
        UO.Print(layer)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjAtLayer("Rhand") wählt ein Element auf der rechten Seite aus; 0 bedeutet leerer Steckplatz.
- GetLayer empfängt serial des gefundenen Elements und gibt die Zeichenfolge "Rhand" zurück.

### Überprüfen Sie den Namen der Rucksackschicht

```vb
# Überprüfen Sie den Namen der Rucksackschicht
#
# Liest den tatsächlichen Ausrüstungslayer des Artikels und konvertiert ihn in den Layernamen
# Basic.
#
# String ist der Name der Ebene, z. B. "Rhand", "Lhand", "Hat", "Bpack" oder "Mount". Der erste
# kanonische Name für die Layer-Nummer wird zurückgegeben, sodass Helmet als "Hat" und Backpack
# als "Bpack" ausgegeben wird. Nullschicht, unbekanntes Element oder self ergibt "Invalid". Eine
# unbekannte Zahl ungleich Null wird als "0xNN" formatiert. Dies ist nicht die Höhe serial,
# nicht graphic und nicht Z.

SUB Main()
    # id="backpack" — serial des Rucksacks des aktuellen Charakters.
    # Es wird der kanonische Name Bpack geprüft, nicht der Alias Backpack.

    # id="backpack" — serial des Rucksacks des aktuellen Charakters.
    VAR layer = UO.GetLayer('backpack')
    IF layer = 'Bpack' THEN
        UO.Print('Player backpack layer')
    ELSE
        UO.Print('Layer: ' + layer)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- id="backpack" — serial des Rucksacks des aktuellen Charakters.
- Es wird der kanonische Name Bpack geprüft, nicht der Alias Backpack.

### Bewältigen Sie den Mangel an Ausrüstung

```vb
# Bewältigen Sie den Mangel an Ausrüstung
#
# Liest den tatsächlichen Ausrüstungslayer des Artikels und konvertiert ihn in den Layernamen
# Basic.
#
# String ist der Name der Ebene, z. B. "Rhand", "Lhand", "Hat", "Bpack" oder "Mount". Der erste
# kanonische Name für die Layer-Nummer wird zurückgegeben, sodass Helmet als "Hat" und Backpack
# als "Bpack" ausgegeben wird. Nullschicht, unbekanntes Element oder self ergibt "Invalid". Eine
# unbekannte Zahl ungleich Null wird als "0xNN" formatiert. Dies ist nicht die Höhe serial,
# nicht graphic und nicht Z.

SUB Main()
    # lastobject muss ein gültiger Artikelalias sein.
    # Invalid bedeutet Nullschicht. Dies allein beweist nicht, dass der Gegenstand fehlt: Der
    # Gegenstand in der Tasche ist ebenfalls nicht ausgerüstet.

    # lastobject muss ein gültiger Artikelalias sein.
    VAR layer = UO.GetLayer('lastobject')
    IF layer = 'Invalid' THEN
        UO.Print('No equipment layer')
    ELSE
        UO.Print('Equipment layer: ' + layer)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- lastobject muss ein gültiger Artikelalias sein.
- Invalid bedeutet Nullschicht. Dies allein beweist nicht, dass der Gegenstand fehlt: Der Gegenstand in der Tasche ist ebenfalls nicht ausgerüstet.

---

[ru](API-UO-GetLayer) · [en](API-UO-GetLayer-en) · [uk](API-UO-GetLayer-uk) · [de](API-UO-GetLayer-de) · [fr](API-UO-GetLayer-fr) · [it](API-UO-GetLayer-it) · [es](API-UO-GetLayer-es) · [zh-tw](API-UO-GetLayer-zh-tw) · [ja](API-UO-GetLayer-ja) · [ko](API-UO-GetLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
