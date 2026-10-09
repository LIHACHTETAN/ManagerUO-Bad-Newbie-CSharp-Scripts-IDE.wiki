# UO.Info

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Zeigt Informationen zum geladenen Gegenstand oder Charakter an: serial, graphic/type, Farbe, Koordinaten und Eigenschaften des Objekts.

## Genaue Syntax

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

## Parameter

- `object` — Serial eines bestimmten Elements/Zeichens: Zahl, hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Dies ist nicht type. Das Objekt muss geladen sein; Bitte überprüfen Sie Exists, bevor Sie fortfahren. In der Form ohne Argumente verwendet das normale Verfahren lasttarget; Der interaktive Befehl fordert Sie auf, ein Objekt mit der Maus auszuwählen.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type, Menge oder true/false zugeordnet werden. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

## Verhalten

- In der Befehlszeile/im Befehlsmakro öffnet info das Fadenkreuz ohne Argument, dann das Fenster Basic Object Information und die Meldung. info serial öffnet sofort ein Fenster und zeigt Informationen ohne Sichtweite an.
- Im normalen SUB/FUNCTION, einschließlich von AutoLoad, gibt Info Text in das Protokoll aus und erstellt kein Fenster oder manuelle Sicht. Um einzelne Werte programmgesteuert zu lesen, verwenden Sie GetSerial/GetGraphic/GetX/GetQuantity und andere getters.
- Der Objekttyp bestimmt zusätzliche Felder: Das Objekt hat Container, Layer, Amount; Der Charakter hat HP/Mana/Stamina, notoriety und andere Zustände. Ein unzugängliches Objekt gibt eine Nachricht aus, keine Informationen über ein anderes Objekt.
- Info bezieht sich auf Objekte; InfoGump/InfoGumps – zu Serverfenstern, InfoTile – zu Erde/statisch.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Zeigt Informationen zum geladenen Gegenstand oder Charakter an: serial, graphic/type, Farbe, Koordinaten und Eigenschaften des Objekts.

Eingetragene Formulare:
```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

Auf der Befehlszeile/im Befehlsmakro öffnet info das Fadenkreuz ohne Argument, dann das Fenster Basic Object Information und die Meldung. info serial öffnet sofort ein Fenster und zeigt Informationen ohne Sichtweite an.

Getestetes Fragment C#:
```csharp
case "info":
                {
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
                        break;
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage(bridge.GetObjectInfoText(id));
                    break;
                }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveObjectInfoTarget

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Im normalen SUB/FUNCTION, einschließlich von AutoLoad, gibt Info Text in das Protokoll aus und erstellt kein Fenster oder manuelle Sicht. Um einzelne Werte programmgesteuert zu lesen, verwenden Sie GetSerial/GetGraphic/GetX/GetQuantity und andere getters.

Getestetes Fragment C#:
```csharp
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected is Entity;
                    string result = valid
                        ? FormatObjectInfo((Entity)selected)
                        : "UO.Info: select an item or mobile; the selected target is not an object.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Object Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Info: target an item or mobile.");
                return 1;
            });
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequestInteractiveObjectInfoTarget`.

#### 3. GetObjectInfoText

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der Objekttyp bestimmt zusätzliche Felder: Das Objekt hat Container, Layer, Amount; Der Charakter hat HP/Mana/Stamina, notoriety und andere Zustände. Ein unzugängliches Objekt gibt eine Nachricht aus, keine Informationen über ein anderes Objekt.

Getestetes Fragment C#:
```csharp
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return $"UO.Info: object is unavailable: 0x{serial:X8}";

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("Basic Object Information", result);
            return result;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetObjectInfoText`.

Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type, Menge oder true/false zugeordnet werden. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.


## Beispiele

### Angaben zu Ihrer Person aus dem Drehbuch

```vb
# Angaben zu Ihrer Person aus dem Drehbuch
#
# Zeigt Informationen zum geladenen Gegenstand oder Charakter an: serial, graphic/type, Farbe,
# Objektkoordinaten und Eigenschaften.
#
# Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type,
# Menge oder true/false. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

SUB Main()
    # object=self – eigener Charakter.
    # Der Text wird im Journal ausgegeben. Info verfügt über keine Rückgabezeichenfolge.

    UO.Info('self')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- object=self – eigener Charakter.
- Der Text wird im Journal ausgegeben. Info verfügt über keine Rückgabezeichenfolge.

### Überprüfen Sie ein benanntes Objekt

```vb
# Überprüfen Sie ein benanntes Objekt
#
# Zeigt Informationen zum geladenen Gegenstand oder Charakter an: serial, graphic/type, Farbe,
# Objektkoordinaten und Eigenschaften.
#
# Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type,
# Menge oder true/false. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

SUB Main()
    # chest muss über AddObject angegeben werden; das ist serial der Truhe.
    # Exists verhindert das Anfordern von Informationen zu einem fehlenden Objekt.

    IF UO.Exists('chest') THEN
        UO.Info('chest')
    ELSE
        UO.Print('Chest is not loaded')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- chest muss über AddObject angegeben werden; das ist serial der Truhe.
- Exists verhindert das Anfordern von Informationen zu einem fehlenden Objekt.

### Letztes Ziel und separater Messwert type

```vb
# Letztes Ziel und separater Messwert type
#
# Zeigt Informationen zum geladenen Gegenstand oder Charakter an: serial, graphic/type, Farbe,
# Objektkoordinaten und Eigenschaften.
#
# Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type,
# Menge oder true/false. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

SUB Main()
    # Info() wählt in dieser Prozedur lasttarget aus.
    # GetGraphic gibt separat die numerischen Werte graphic/type zurück. Info selbst gibt nichts zurück.

    IF UO.Exists('lasttarget') THEN
        UO.Info()
        VAR graphic = UO.GetGraphic('lasttarget')
        UO.Print(UO.Int2Hex(graphic))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Info() wählt in dieser Prozedur lasttarget aus.
- GetGraphic gibt separat die numerischen Werte graphic/type zurück. Info selbst gibt nichts zurück.

---

[ru](API-UO-Info) · [en](API-UO-Info-en) · [uk](API-UO-Info-uk) · [de](API-UO-Info-de) · [fr](API-UO-Info-fr) · [it](API-UO-Info-it) · [es](API-UO-Info-es) · [zh-tw](API-UO-Info-zh-tw) · [ja](API-UO-Info-ja) · [ko](API-UO-Info-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
