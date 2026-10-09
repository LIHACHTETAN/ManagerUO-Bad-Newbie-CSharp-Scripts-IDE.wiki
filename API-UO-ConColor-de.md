# UO.ConColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Setzt den UO-Hue nachfolgender Systemmeldungen dieser Skriptlaufzeit.

## Genaue Syntax

```text
UO.ConColor(color:Any) -> Unit
```

## Parameter

- `color` — UO-Hue, kein RGB. Zahl oder Hex-Zeichenfolge; die unteren 16 Bits werden verwendet. Kein Graphic/Type. Die Beispiele wählen 0x0044.

## Rückgabewert

Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

## Verhalten

- Wirkt auf spätere UO.ClientPrint, UO.AddToJournal und UO.AddToSystemJournal. Ändert weder alte Zeilen noch SpeechHue des Profils oder UO.Print ohne Farbargument. Es gibt hier keinen Getter für die bisherige Farbe: den gewählten normalen Hue in einer Variablen speichern.
- [UO.Print](API-UO-Print-de) · [UO.CharPrint](API-UO-CharPrint-de) · [UO.Say](API-UO-Say-de) · [UO.ConColor](API-UO-ConColor-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Setzt den UO-Hue nachfolgender Systemmeldungen dieser Skriptlaufzeit.

#### 1. ConColor

UO-Hue, kein RGB. Zahl oder Hex-Zeichenfolge; die unteren 16 Bits werden verwendet. Kein Graphic/Type. Die Beispiele wählen 0x0044.

Wirkt auf spätere UO.ClientPrint, UO.AddToJournal und UO.AddToSystemJournal. Ändert weder alte Zeilen noch SpeechHue des Profils oder UO.Print ohne Farbargument. Es gibt hier keinen Getter für die bisherige Farbe: den gewählten normalen Hue in einer Variablen speichern.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ConColor`.

#### 2. SystemMessage

Wirkt auf spätere UO.ClientPrint, UO.AddToJournal und UO.AddToSystemJournal. Ändert weder alte Zeilen noch SpeechHue des Profils oder UO.Print ohne Farbargument. Es gibt hier keinen Getter für die bisherige Farbe: den gewählten normalen Hue in einer Variablen speichern.

Verwendet die Systemmeldungsfarbe dieser Skriptlaufzeit: anfangs 0x0440, änderbar mit UO.ConColor. Der Eintrag bleibt lokal; der Name bedeutet keine Serverübertragung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SystemMessage`.




## Beispiele

### UO.ConColor — 1

```vb
# UO.ConColor — 1
#
# Setzt den UO-Hue nachfolgender Systemmeldungen dieser Skriptlaufzeit.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # 0x0044 wird die Farbe der nächsten Systemzeile. ConColor selbst gibt nichts aus.

    UO.ConColor(0x0044)
    UO.AddToSystemJournal("Notice")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0044 wird die Farbe der nächsten Systemzeile. ConColor selbst gibt nichts aus.

### UO.ConColor — 2

```vb
# UO.ConColor — 2
#
# Setzt den UO-Hue nachfolgender Systemmeldungen dieser Skriptlaufzeit.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # Einfaches Print behält 0x03B2, während AddToJournal 0x0044 verwendet. Beide Meldungen sind
    # lokal.

    UO.ConColor(0x0044)
    UO.Print("Normal Print color")
    UO.AddToJournal("System color")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Einfaches Print behält 0x03B2, während AddToJournal 0x0044 verwendet. Beide Meldungen sind lokal.

### UO.ConColor — 3

```vb
# UO.ConColor — 3
#
# Setzt den UO-Hue nachfolgender Systemmeldungen dieser Skriptlaufzeit.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # usualHue=0x0440 ist eine bewusst gewählte Normalfarbe, kein ausgelesener alter Wert. TRY
    # verwendet vorübergehend 0x0035; FINALLY stellt usualHue wieder her. Die nächste Zeile
    # verwendet wieder die Normalfarbe.

    VAR usualHue = 0x0440
    UO.ConColor(usualHue)
    TRY
        UO.ConColor(0x0035)
        UO.AddToSystemJournal("Temporary warning")
    FINALLY
        UO.ConColor(usualHue)
    END TRY
    UO.AddToSystemJournal("Normal messages again")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- usualHue=0x0440 ist eine bewusst gewählte Normalfarbe, kein ausgelesener alter Wert. TRY verwendet vorübergehend 0x0035; FINALLY stellt usualHue wieder her. Die nächste Zeile verwendet wieder die Normalfarbe.

---

[ru](API-UO-ConColor) · [en](API-UO-ConColor-en) · [uk](API-UO-ConColor-uk) · [de](API-UO-ConColor-de) · [fr](API-UO-ConColor-fr) · [it](API-UO-ConColor-it) · [es](API-UO-ConColor-es) · [zh-tw](API-UO-ConColor-zh-tw) · [ja](API-UO-ConColor-ja) · [ko](API-UO-ConColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
