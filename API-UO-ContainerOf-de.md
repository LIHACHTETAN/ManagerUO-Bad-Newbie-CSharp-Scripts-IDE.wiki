# UO.ContainerOf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das unmittelbare übergeordnete Element des Elements.

## Genaue Syntax

```text
UO.ContainerOf(name:Any) -> String
```

## Parameter

- `name` — Serial/ID eines bestimmten Objekts: Integer, dezimal/hex Zeichenfolge oder etablierter Alias self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type.

## Rückgabewert

String der Form "0x40001234" – serial des Container-/Charakterbesitzers. Für einen Gegenstand am Boden ist es "0x00000000" oder "0xFFFFFFFF". Für unbekannten Namen/Objekt oder Mobile - "0x00000000". Dies ist nicht graphic des Containers, nicht ID des Elements selbst und nicht der Root-Besitzer des verschachtelten Beutels.

## Verhalten

- Das Feld Container eines lokalen Elements wird ohne rekursive Durchquerung und ohne Zugriff auf den Server gelesen. Überprüfen Sie Exists, bevor Sie ein Nullergebnis interpretieren. Ground verwendet zwei gültige Darstellungen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ContainerOf

Liest das unmittelbare übergeordnete Element des Elements. Zu diesem Zeitpunkt werden `ContainerOf` aufgerufen. Das Feld Container eines lokalen Elements wird ohne rekursive Durchquerung und ohne Zugriff auf den Server gelesen. Überprüfen Sie Exists, bevor Sie ein Nullergebnis interpretieren. Ground verwendet zwei gültige Darstellungen.

```csharp
public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ContainerOf`.

#### 2. ContainerOf

Die `ContainerOf`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ContainerOf`.

Ergebnis des externen Befehls: String der Form "0x40001234" - serial des Container-/Eigentümerzeichens. Für einen Gegenstand am Boden ist es "0x00000000" oder "0xFFFFFFFF". Für unbekannten Namen/Objekt oder Mobile - "0x00000000". Dies ist nicht graphic des Containers, nicht ID des Elements selbst und nicht der Root-Besitzer des verschachtelten Beutels.


## Beispiele

### Finden Sie den Behälter des Artikels heraus

```vb
# Finden Sie den Behälter des Artikels heraus
#
# Liest das unmittelbare übergeordnete Element des Elements.
#
# String der Form "0x40001234" – serial des Container-/Charakterbesitzers. Für einen Gegenstand
# am Boden ist es "0x00000000" oder "0xFFFFFFFF". Für unbekannten Namen/Objekt oder Mobile -
# "0x00000000". Dies ist nicht graphic des Containers, nicht ID des Elements selbst und nicht
# der Root-Besitzer des verschachtelten Beutels.

SUB Main()
    # item - serial des gefundenen Stapels. type=0x0EED wird nur von FindType übertragen.
    # parent bezeichnet den Rucksack selbst, nicht das Zeichen, das den Rucksack enthält.

    # item - serial des gefundenen Stapels. type=0x0EED wird nur von FindType übertragen.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.ContainerOf(item)
        UO.Print(CStr(parent))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- item - serial des gefundenen Stapels. type=0x0EED wird nur von FindType übertragen.
- parent bezeichnet den Rucksack selbst, nicht das Zeichen, das den Rucksack enthält.

### Finden Sie den Besitzer des Rucksacks heraus

```vb
# Finden Sie den Besitzer des Rucksacks heraus
#
# Liest das unmittelbare übergeordnete Element des Elements.
#
# String der Form "0x40001234" – serial des Container-/Charakterbesitzers. Für einen Gegenstand
# am Boden ist es "0x00000000" oder "0xFFFFFFFF". Für unbekannten Namen/Objekt oder Mobile -
# "0x00000000". Dies ist nicht graphic des Containers, nicht ID des Elements selbst und nicht
# der Root-Besitzer des verschachtelten Beutels.

SUB Main()
    # Das Argument ist der Rucksack selbst.
    # Der übergeordnete Charakter des ausgerüsteten Rucksacks ist der serial-Charakter.

    # Das Argument ist der Rucksack selbst.
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.ContainerOf(bag)))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Argument ist der Rucksack selbst.
- Der übergeordnete Charakter des ausgerüsteten Rucksacks ist der serial-Charakter.

### Überprüfen Sie den Gegenstand am Boden

```vb
# Überprüfen Sie den Gegenstand am Boden
#
# Liest das unmittelbare übergeordnete Element des Elements.
#
# String der Form "0x40001234" – serial des Container-/Charakterbesitzers. Für einen Gegenstand
# am Boden ist es "0x00000000" oder "0xFFFFFFFF". Für unbekannten Namen/Objekt oder Mobile -
# "0x00000000". Dies ist nicht graphic des Containers, nicht ID des Elements selbst und nicht
# der Root-Besitzer des verschachtelten Beutels.

SUB Main()
    # GetContent("ground") gibt ID Artikel außerhalb von Containern.
    # Beide Grundstücksdarstellungen sind gültig. Ein Null-Elternteil ohne Exists reicht nicht aus,
    # um auf die Position eines Objekts zu schließen.

    # GetContent("ground") gibt ID Artikel außerhalb von Containern.
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.ContainerOf(item)))
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetContent("ground") gibt ID Artikel außerhalb von Containern.
- Beide Grundstücksdarstellungen sind gültig. Ein Null-Elternteil ohne Exists reicht nicht aus, um auf die Position eines Objekts zu schließen.

---

[ru](API-UO-ContainerOf) · [en](API-UO-ContainerOf-en) · [uk](API-UO-ContainerOf-uk) · [de](API-UO-ContainerOf-de) · [fr](API-UO-ContainerOf-fr) · [it](API-UO-ContainerOf-it) · [es](API-UO-ContainerOf-es) · [zh-tw](API-UO-ContainerOf-zh-tw) · [ja](API-UO-ContainerOf-ja) · [ko](API-UO-ContainerOf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
