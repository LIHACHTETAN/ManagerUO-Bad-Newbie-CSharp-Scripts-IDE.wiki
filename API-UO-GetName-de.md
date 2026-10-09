# UO.GetName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Namen eines dem Client bekannten Gegenstands oder Charakters.

## Genaue Syntax

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

## Parameter

- `id` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.
- `ObjID` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

## Rückgabewert

String ist der Name des Objekts. Ein unbekanntes Objekt oder ein noch nicht ermittelter Name führt zu der leeren Zeichenfolge "". Dies ist nicht serial, nicht type oder eine vollständige Liste der Eigenschaften von tooltip.

## Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetName

Liest den Namen eines dem Client bekannten Gegenstands oder Charakters. Zu diesem Zeitpunkt werden `GetName`, `GetGraphics`, `GetColor`, `GetLayer`, `ContainerOf` aufgerufen. Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet. Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

```csharp
return GetName("self");

            return "UNKNOWN";
        }

        public string GetName() => GetName("self");
        public string GetName(string id) => GetName(GetObject(id));
        public string GetName(int id) => bridge.GetName(id);

        public string GetGraphics() => GetGraphics(bridge.Self);
        public string GetGraphics(string id) => GetGraphics(GetObject(id));
        public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";

        public string GetColor() => GetColor(new InjectionValue(bridge.Self));
        public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
        public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
        public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));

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
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetName`.

#### 2. GetName

Die `GetName`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetName() => GetName("self");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetName`.

#### 3. GetName

Die `GetName`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetName(string id) => GetName(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetName`.

#### 4. GetName

Die `GetName`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetName` aufgerufen.

```csharp
public string GetName(int id) => bridge.GetName(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetName`.

#### 5. ExecuteClientApiCompatibility

Die `ExecuteClientApiCompatibility`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetName` aufgerufen.

```csharp
case "getname":
                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 6. GetName

Die `GetName`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetName`.

#### 7. GetGraphics

Die `GetGraphics`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGraphics`.

#### 8. GetColor

Die `GetColor`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetColor`.

#### 9. GetLayer

Die `GetLayer`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLayer`.

#### 10. ContainerOf

Die `ContainerOf`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ContainerOf`.

Ergebnis des externen Befehls: String – Objektname. Ein unbekanntes Objekt oder ein noch nicht ermittelter Name führt zu der leeren Zeichenfolge "". Dies ist nicht serial, nicht type oder eine vollständige Liste der Eigenschaften von tooltip.


## Beispiele

### Charakternamen drucken

```vb
# Charakternamen drucken
#
# Liest den Namen eines dem Client bekannten Gegenstands oder Charakters.
#
# String ist der Name des Objekts. Ein unbekanntes Objekt oder ein noch nicht ermittelter Name
# führt zu der leeren Zeichenfolge "". Dies ist nicht serial, nicht type oder eine vollständige
# Liste der Eigenschaften von tooltip.

SUB Main()
    # Ohne Argument wird self verwendet.
    # Das Ergebnis ist der Text des Namens, dieser kann direkt angezeigt werden.

    # Ohne Argument wird self verwendet.
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ohne Argument wird self verwendet.
- Das Ergebnis ist der Text des Namens, dieser kann direkt angezeigt werden.

### Prozess unbekannter Zielname

```vb
# Prozess unbekannter Zielname
#
# Liest den Namen eines dem Client bekannten Gegenstands oder Charakters.
#
# String ist der Name des Objekts. Ein unbekanntes Objekt oder ein noch nicht ermittelter Name
# führt zu der leeren Zeichenfolge "". Dies ist nicht serial, nicht type oder eine vollständige
# Liste der Eigenschaften von tooltip.

SUB Main()
    # lasttarget – Objektalias. GetName öffnet kein neues target.
    # Ein leerer Name beweist nicht die Abwesenheit eines Objekts: Erstens könnten Informationen
    # über serial auch ohne Namen vorliegen.

    # lasttarget – Objektalias. GetName öffnet kein neues target.
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- lasttarget – Objektalias. GetName öffnet kein neues target.
- Ein leerer Name beweist nicht die Abwesenheit eines Objekts: Erstens könnten Informationen über serial auch ohne Namen vorliegen.

### Vergleichen Sie Namen ohne Berücksichtigung der Groß- und Kleinschreibung

```vb
# Vergleichen Sie Namen ohne Berücksichtigung der Groß- und Kleinschreibung
#
# Liest den Namen eines dem Client bekannten Gegenstands oder Charakters.
#
# String ist der Name des Objekts. Ein unbekanntes Objekt oder ein noch nicht ermittelter Name
# führt zu der leeren Zeichenfolge "". Dies ist nicht serial, nicht type oder eine vollständige
# Liste der Eigenschaften von tooltip.

SUB Main()
    # LCASE wandelt die Zeichenfolge zum Vergleich in Kleinbuchstaben um.
    # Der Name wird vom Server festgelegt und kann lokalisiert werden. Um nach Grafiktyp
    # auszuwählen, verwenden Sie FindType/GetGraphic.

    # LCASE wandelt die Zeichenfolge zum Vergleich in Kleinbuchstaben um.
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- LCASE wandelt die Zeichenfolge zum Vergleich in Kleinbuchstaben um.
- Der Name wird vom Server festgelegt und kann lokalisiert werden. Um nach Grafiktyp auszuwählen, verwenden Sie FindType/GetGraphic.

---

[ru](API-UO-GetName) · [en](API-UO-GetName-en) · [uk](API-UO-GetName-uk) · [de](API-UO-GetName-de) · [fr](API-UO-GetName-fr) · [it](API-UO-GetName-it) · [es](API-UO-GetName-es) · [zh-tw](API-UO-GetName-zh-tw) · [ja](API-UO-GetName-ja) · [ko](API-UO-GetName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
