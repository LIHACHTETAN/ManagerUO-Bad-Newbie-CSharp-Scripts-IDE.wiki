# UO.GetColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das hue-Objekt und formatiert es als hexadezimale Zeichenfolge.

## Genaue Syntax

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```

## Parameter

- `id` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

## Rückgabewert

String der Form "0x0481" - hue/Farbcode, vier hex-Ziffern nach 0x. Für ein fehlendes Objekt wird "0x0000" zurückgegeben; Der gleiche Code tritt für einen unbemalten Artikel auf. Die Farbe ist nicht graphic/type oder einzigartig für serial.

## Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetColor

Liest das hue-Objekt und formatiert es als hexadezimale Zeichenfolge. Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet. Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

```csharp
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetColor`.

#### 2. GetColor

Die `GetColor`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetColor` aufgerufen.

```csharp
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetColor`.

#### 3. GetColor

Die `GetColor`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetColor`.

Ergebnis des externen Befehls: String der Form "0x0481" - hue/Farbcode, vier hex-Ziffern nach 0x. Für ein fehlendes Objekt wird "0x0000" zurückgegeben; Der gleiche Code tritt für einen unbemalten Artikel auf. Die Farbe ist nicht graphic/type oder einzigartig für serial.


## Beispiele

### Finden Sie die Farbe des letzten Artikels heraus

```vb
# Finden Sie die Farbe des letzten Artikels heraus
#
# Liest das hue-Objekt und formatiert es als hexadezimale Zeichenfolge.
#
# String der Form "0x0481" - hue/Farbcode, vier hex-Ziffern nach 0x. Für ein fehlendes Objekt
# wird "0x0000" zurückgegeben; Der gleiche Code tritt für einen unbemalten Artikel auf. Die
# Farbe ist nicht graphic/type oder einzigartig für serial.

SUB Main()
    # id=lastobject – zuletzt verwendetes Objekt.
    # Das Ergebnis ist bereits eine hex-Zeichenfolge und erfordert kein Int2Hex.

    # id=lastobject – zuletzt verwendetes Objekt.
    VAR hue = UO.GetColor('lastobject')
    UO.Print(hue)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- id=lastobject – zuletzt verwendetes Objekt.
- Das Ergebnis ist bereits eine hex-Zeichenfolge und erfordert kein Int2Hex.

### Suchen Sie nach einem Objekt derselben Farbe

```vb
# Suchen Sie nach einem Objekt derselben Farbe
#
# Liest das hue-Objekt und formatiert es als hexadezimale Zeichenfolge.
#
# String der Form "0x0481" - hue/Farbcode, vier hex-Ziffern nach 0x. Für ein fehlendes Objekt
# wird "0x0000" zurückgegeben; Der gleiche Code tritt für einen unbemalten Artikel auf. Die
# Farbe ist nicht graphic/type oder einzigartig für serial.

SUB Main()
    # type und hue sind unterschiedliche Merkmale der Probe; FindType akzeptiert beide
    # hex-Darstellungen.
    # match – serial oder eine leere Zeichenfolge gefunden. Farbe ersetzt nicht type.

    # type und hue sind unterschiedliche Merkmale der Probe; FindType akzeptiert beide hex-Darstellungen.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        VAR type = UO.GetGraphic(sample)
        VAR hue = UO.GetColor(sample)
        VAR match = UO.FindType(type, hue, 'backpack')
        UO.Print(match)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- type und hue sind unterschiedliche Merkmale der Probe; FindType akzeptiert beide hex-Darstellungen.
- match – serial oder eine leere Zeichenfolge gefunden. Farbe ersetzt nicht type.

### Konvertieren Sie hue zum Vergleich in eine Ganzzahl

```vb
# Konvertieren Sie hue zum Vergleich in eine Ganzzahl
#
# Liest das hue-Objekt und formatiert es als hexadezimale Zeichenfolge.
#
# String der Form "0x0481" - hue/Farbcode, vier hex-Ziffern nach 0x. Für ein fehlendes Objekt
# wird "0x0000" zurückgegeben; Der gleiche Code tritt für einen unbemalten Artikel auf. Die
# Farbe ist nicht graphic/type oder einzigartig für serial.

SUB Main()
    # GetColor liest self; Hex2Int konvertiert hex-Text in Integer.
    # Der Nullwert hue allein gibt nicht an, ob das Zeichen in der Welt vorhanden ist.

    # GetColor liest self; Hex2Int konvertiert hex-Text in Integer.
    VAR hue = UO.Hex2Int(UO.GetColor('self'))
    IF hue = 0 THEN
        UO.Print('Hue is zero')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetColor liest self; Hex2Int konvertiert hex-Text in Integer.
- Der Nullwert hue allein gibt nicht an, ob das Zeichen in der Welt vorhanden ist.

---

[ru](API-UO-GetColor) · [en](API-UO-GetColor-en) · [uk](API-UO-GetColor-uk) · [de](API-UO-GetColor-de) · [fr](API-UO-GetColor-fr) · [it](API-UO-GetColor-it) · [es](API-UO-GetColor-es) · [zh-tw](API-UO-GetColor-zh-tw) · [ja](API-UO-GetColor-ja) · [ko](API-UO-GetColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
