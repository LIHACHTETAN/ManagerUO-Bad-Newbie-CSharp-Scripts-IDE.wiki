# UO.GetGraphic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den graphic eines Gegenstands oder den body eines Charakters und gibt ihn in hexadezimalem Text zurück.

## Genaue Syntax

```text
UO.GetGraphic() -> String
UO.GetGraphic(id:Integer) -> String
UO.GetGraphic(id:String) -> String
```

## Parameter

- `id` — Serial eines bestimmten Objekts oder eines auflösbaren Alias, z. B. "self", "backpack", "lasttarget" oder der gespeicherte Name AddObject. Graphic/type wird hier nicht übertragen. Das Formular ohne Argumente verwendet self.

## Rückgabewert

String der Form "0x0EED" – grafisches type/body-Objekt. Dies ist kein einzigartiger ID/serial. Für ein unbekanntes Objekt gibt bridge graphic 0 zurück, das als "0x0000" formatiert ist. Der Befehl gibt kein true/false zurück.

## Verhalten

- Der Befehl liest die lokalen Daten des Clients. Es sendet kein target und ändert das Objekt auf dem Server nicht.
- Die Zahl 0 kann ein gültiger Datenwert sein. Überprüfen Sie die Abwesenheit eines Objekts anhand von Exists(serial) und nicht nur anhand des Werts seiner Eigenschaft.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetGraphics

Liest den graphic eines Gegenstands oder den body eines Charakters und gibt ihn in hexadezimalem Text zurück. Der Befehl liest die lokalen Daten des Clients. Es sendet kein target und ändert das Objekt auf dem Server nicht. Die Zahl 0 kann ein gültiger Datenwert sein. Überprüfen Sie die Abwesenheit eines Objekts anhand von Exists(serial) und nicht nur anhand des Werts seiner Eigenschaft.

```csharp
public string GetGraphics() => GetGraphics(bridge.Self);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetGraphics`.

#### 2. GetGraphics

Die `GetGraphics`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetGraphics`.

#### 3. GetGraphics

Die `GetGraphics`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetGraphics` aufgerufen.

```csharp
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetGraphics`.

#### 4. GetGraphics

Die `GetGraphics`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGraphics`.

Ergebnis des externen Befehls: String der Form "0x0EED" - grafisches type/body des Objekts. Dies ist kein einzigartiger ID/serial. Für ein unbekanntes Objekt gibt bridge graphic 0 zurück, das als "0x0000" formatiert ist. Der Befehl gibt kein true/false zurück.


## Beispiele

### Überprüfen Sie type des gefundenen Artikels

```vb
# Überprüfen Sie type des gefundenen Artikels
#
# Liest den graphic eines Gegenstands oder den body eines Charakters und gibt ihn in
# hexadezimalem Text zurück.
#
# String der Form "0x0EED" – grafisches type/body-Objekt. Dies ist kein einzigartiger ID/serial.
# Für ein unbekanntes Objekt gibt bridge graphic 0 zurück, das als "0x0000" formatiert ist. Der
# Befehl gibt kein true/false zurück.

SUB Main()
    # FindType erhält type Gold und gibt serial zurück.
    # GetGraphic(serial) gibt den Text "0x0EED" zurück; Die Variablen item und graphic haben
    # unterschiedliche Bedeutungen.

    # FindType erhält type Gold und gibt serial zurück.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetGraphic(item)
        UO.Print('Graphic: ' + graphic)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FindType erhält type Gold und gibt serial zurück.
- GetGraphic(serial) gibt den Text "0x0EED" zurück; Die Variablen item und graphic haben unterschiedliche Bedeutungen.

### Lesen Sie body Ihren Charakter

```vb
# Lesen Sie body Ihren Charakter
#
# Liest den graphic eines Gegenstands oder den body eines Charakters und gibt ihn in
# hexadezimalem Text zurück.
#
# String der Form "0x0EED" – grafisches type/body-Objekt. Dies ist kein einzigartiger ID/serial.
# Für ein unbekanntes Objekt gibt bridge graphic 0 zurück, das als "0x0000" formatiert ist. Der
# Befehl gibt kein true/false zurück.

SUB Main()
    # Das Formular ohne Argument verwendet self.
    # body ist der Erscheinungscode des Charakters, nicht sein serial.

    # Das Formular ohne Argument verwendet self.
    VAR body = UO.GetGraphic()
    UO.Print('Body graphic: ' + body)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Formular ohne Argument verwendet self.
- body ist der Erscheinungscode des Charakters, nicht sein serial.

### Übergeben Sie den gelesenen Wert graphic an die neue Suche

```vb
# Übergeben Sie den gelesenen Wert graphic an die neue Suche
#
# Liest den graphic eines Gegenstands oder den body eines Charakters und gibt ihn in
# hexadezimalem Text zurück.
#
# String der Form "0x0EED" – grafisches type/body-Objekt. Dies ist kein einzigartiger ID/serial.
# Für ein unbekanntes Objekt gibt bridge graphic 0 zurück, das als "0x0000" formatiert ist. Der
# Befehl gibt kein true/false zurück.

SUB Main()
    # lastobject – Beispiel; graphic ist die Zeichenfolge hex, die FindType als type akzeptiert.
    # -1 erlaubt jede Farbe, backpack gibt den Suchbereich an. sameType ist wieder serial.

    # lastobject – Beispiel; graphic ist die Zeichenfolge hex, die FindType als type akzeptiert.
    VAR graphic = UO.GetGraphic('lastobject')
    VAR sameType = UO.FindType(graphic, -1, 'backpack')
    IF sameType <> '' THEN
        UO.Print('Matching serial: ' + sameType)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- lastobject – Beispiel; graphic ist die Zeichenfolge hex, die FindType als type akzeptiert.
- -1 erlaubt jede Farbe, backpack gibt den Suchbereich an. sameType ist wieder serial.

---

[ru](API-UO-GetGraphic) · [en](API-UO-GetGraphic-en) · [uk](API-UO-GetGraphic-uk) · [de](API-UO-GetGraphic-de) · [fr](API-UO-GetGraphic-fr) · [it](API-UO-GetGraphic-it) · [es](API-UO-GetGraphic-es) · [zh-tw](API-UO-GetGraphic-zh-tw) · [ja](API-UO-GetGraphic-ja) · [ko](API-UO-GetGraphic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
