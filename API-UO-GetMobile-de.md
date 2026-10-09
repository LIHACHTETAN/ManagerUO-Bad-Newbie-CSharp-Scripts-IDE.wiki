# UO.GetMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sammelt einen kompakten Datensatz der Eigenschaften eins ID.

## Genaue Syntax

```text
UO.GetMobile(ID:Any) -> Any
```

## Parameter

- `ID` — Serial/ID eines bestimmten Objekts: Integer, dezimal/hex Zeichenfolge oder etablierter Alias self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type.

## Rückgabewert

Array aus 9-Feldern: [0] Integer serial, [1] String Name, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer Richtung 0..7. Für das unbekannte ID verfügt das Array auch über 9-Felder: Das übergebene ID wird gespeichert, der Name ist leer, nicht verfügbare numerische Eigenschaften sind gleich 0. Dies ist kein vollständiger Pascal record TMobile.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen.
- Das Vorhandensein von neun Feldern bestätigt nicht die Existenz des Charakters; Verwenden Sie Exists. Der Befehl selbst prüft nicht, ob ID zu Mobile gehört. Der Name/die Koordinaten und die Nullzeicheneigenschaften des Elements können zurückgegeben werden.
- HP/MaxHP eines anderen Zeichens hängen von der vom Server gesendeten Skala ab. Z – Höhe, keine Ausrüstungsschicht.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Sammelt eine kompakte Aufzeichnung der Eigenschaften eines ID. Zu diesem Zeitpunkt werden `GetName`, `GetX`, `GetY`, `GetZ`, `GetHP`, `GetMaxHP`, `GetNotoriety`, `GetDir` aufgerufen. Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter. Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen. Das Vorhandensein von neun Feldern bestätigt nicht die Existenz des Charakters; Verwenden Sie Exists. Das Team selbst überprüft nicht, ob ID zu Mobile gehört. Der Name/die Koordinaten und die Nullzeicheneigenschaften des Elements können zurückgegeben werden. HP/MaxHP eines anderen Zeichens hängen von der vom Server gesendeten Skala ab. Z – Höhe, keine Ausrüstungsschicht.

```csharp
case "getmobile":
                {
                    int id = Arg(0);
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),
                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),
                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))
                    });
                }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetName

Die `GetName`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetName`.

#### 3. GetX

Die `GetX`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetX`.

#### 4. GetY

Die `GetY`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetY`.

#### 5. GetZ

Die `GetZ`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetZ`.

#### 6. GetHP

Die `GetHP`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetHP`.

#### 7. GetMaxHP

Die `GetMaxHP`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetMaxHP`.

#### 8. GetNotoriety

Die `GetNotoriety`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetNotoriety`.

#### 9. GetDir

Die `GetDir`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetDir`.

Ergebnis des externen Befehls: Array aus 9 Felder: [0] Integer serial, [1] String Name, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer Richtung 0..7. Für das unbekannte ID verfügt das Array auch über 9-Felder: Das übergebene ID wird gespeichert, der Name ist leer, nicht verfügbare numerische Eigenschaften sind gleich 0. Dies ist kein vollständiger Pascal record TMobile.


## Beispiele

### Lesen Sie den Namen und die Gesundheit Ihres Charakters

```vb
# Lesen Sie den Namen und die Gesundheit Ihres Charakters
#
# Sammelt einen kompakten Datensatz der Eigenschaften eins ID.
#
# Array aus 9-Feldern: [0] Integer serial, [1] String Name, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer Richtung
# 0..7. Für das unbekannte ID verfügt das Array auch über 9-Felder: Das übergebene ID wird
# gespeichert, der Name ist leer, nicht verfügbare numerische Eigenschaften sind gleich 0. Dies
# ist kein vollständiger Pascal record TMobile.

SUB Main()
    # ID=self. [1] ist der Name, [5]/[6] ist der aktuelle und maximale HP, nicht Mana.
    # Das Array verfügt über feste neun Felder. Leerer Name und 0/0 sind vor Eintritt in die Welt
    # möglich.

    # ID=self. [1] ist der Name, [5]/[6] ist der aktuelle und maximale HP, nicht Mana.
    VAR mobile = UO.GetMobile('self')
    UO.Print(mobile[1] + ': ' + STR(mobile[5]) + '/' + STR(mobile[6]))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ID=self. [1] ist der Name, [5]/[6] ist der aktuelle und maximale HP, nicht Mana.
- Das Array verfügt über feste neun Felder. Leerer Name und 0/0 sind vor Eintritt in die Welt möglich.

### Lesen Sie die Koordinaten des ausgewählten Zeichens

```vb
# Lesen Sie die Koordinaten des ausgewählten Zeichens
#
# Sammelt einen kompakten Datensatz der Eigenschaften eins ID.
#
# Array aus 9-Feldern: [0] Integer serial, [1] String Name, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer Richtung
# 0..7. Für das unbekannte ID verfügt das Array auch über 9-Felder: Das übergebene ID wird
# gespeichert, der Name ist leer, nicht verfügbare numerische Eigenschaften sind gleich 0. Dies
# ist kein vollständiger Pascal record TMobile.

SUB Main()
    # lasttarget sollte auf ein Zeichen verweisen. [2]/[3]/[4] - X/Y/Z der Welt.
    # Zunächst wird die Anwesenheit des Objekts überprüft. Wenn target ein Artikel in der Tasche
    # ist, beziehen sich die Koordinaten auf seinen Gump.

    # lasttarget sollte auf ein Zeichen verweisen. [2]/[3]/[4] - X/Y/Z der Welt.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print(STR(mobile[2]) + ',' + STR(mobile[3]) + ',' + STR(mobile[4]))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- lasttarget sollte auf ein Zeichen verweisen. [2]/[3]/[4] - X/Y/Z der Welt.
- Zunächst wird die Anwesenheit des Objekts überprüft. Wenn target ein Artikel in der Tasche ist, beziehen sich die Koordinaten auf seinen Gump.

### Überprüfen Sie den Status des ausgewählten Mobile

```vb
# Überprüfen Sie den Status des ausgewählten Mobile
#
# Sammelt einen kompakten Datensatz der Eigenschaften eins ID.
#
# Array aus 9-Feldern: [0] Integer serial, [1] String Name, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer Richtung
# 0..7. Für das unbekannte ID verfügt das Array auch über 9-Felder: Das übergebene ID wird
# gespeichert, der Name ist leer, nicht verfügbare numerische Eigenschaften sind gleich 0. Dies
# ist kein vollständiger Pascal record TMobile.

SUB Main()
    # [7] ist der Wert von notoriety, [8] ist die Richtung von 0..7. Kein Feld ist type.
    # Der Befehl liest bekannte Daten, steuert den Charakter nicht und wechselt nicht den
    # Kampfmodus.

    # [7] ist der Wert von notoriety, [8] ist die Richtung von 0..7. Kein Feld ist type.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print('Notoriety: ' + STR(mobile[7]))
        UO.Print('Direction: ' + STR(mobile[8]))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- [7] ist der Wert von notoriety, [8] ist die Richtung von 0..7. Kein Feld ist type.
- Der Befehl liest bekannte Daten, steuert den Charakter nicht und wechselt nicht den Kampfmodus.

---

[ru](API-UO-GetMobile) · [en](API-UO-GetMobile-en) · [uk](API-UO-GetMobile-uk) · [de](API-UO-GetMobile-de) · [fr](API-UO-GetMobile-fr) · [it](API-UO-GetMobile-it) · [es](API-UO-GetMobile-es) · [zh-tw](API-UO-GetMobile-zh-tw) · [ja](API-UO-GetMobile-ja) · [ko](API-UO-GetMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
