# UO.Print

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Zeigt eine lokale Fortschrittsmeldung oder Abbruchbedingung. Nur Sie sehen sie, andere Spieler nicht.

## Genaue Syntax

```text
UO.Print(msg:Any) -> Unit
UO.Print(msg:Any, color:Any) -> Unit
```

## Parameter

- `msg` — Nachrichtentext. Zahlen ausdrücklich mit CStr verknüpfen; Namen und Koordinaten werden nicht automatisch eingesetzt. Anführungszeichen begrenzen die Zeichenfolge und werden nicht mitgesendet.
- `color` — UO-Hue, kein RGB. Zahl oder Hex-Zeichenfolge; die unteren 16 Bits werden verwendet. Kein Graphic/Type. Die Beispiele wählen 0x0044. Ohne Farbe gilt Hue 0x03B2. UO.Print(text, color) erwartet zuerst den Text; UO.ColorPrint(color, text) zuerst die Farbe.

## Rückgabewert

Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

## Verhalten

- Die Zeile erscheint links unten im Spielfenster und im lokalen Journal. Eine Kopie steht in der IDE-Ausgabe. Im gemeinsamen Manager-Journal Skriptmeldungen (script) aktivieren; diese sind auch ohne Spielfenster verfügbar. Der Filter für Systemmeldungen des Servers (system) wählt sie nicht aus. Kein Sprachpaket wird gesendet. Für Text über dem Kopf dient UO.CharPrint.
- Ausgaben erweitern selbst das Journal. Suchergebnis oder letzte Zeile vor einer Diagnoseausgabe speichern. In schnellen Schleifen nur Änderungen melden, nicht jede Iteration.
- Ohne Farbe gilt Hue 0x03B2. UO.Print(text, color) erwartet zuerst den Text; UO.ColorPrint(color, text) zuerst die Farbe.
- [UO.Print](API-UO-Print-de) · [UO.CharPrint](API-UO-CharPrint-de) · [UO.Say](API-UO-Say-de) · [UO.ConColor](API-UO-ConColor-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Die Zeile erscheint links unten im Spielfenster und im lokalen Journal. Eine Kopie steht in der IDE-Ausgabe. Im gemeinsamen Manager-Journal Skriptmeldungen (script) aktivieren; diese sind auch ohne Spielfenster verfügbar. Der Filter für Systemmeldungen des Servers (system) wählt sie nicht aus. Kein Sprachpaket wird gesendet. Für Text über dem Kopf dient UO.CharPrint.

#### 1. Print

Nachrichtentext. Zahlen ausdrücklich mit CStr verknüpfen; Namen und Koordinaten werden nicht automatisch eingesetzt. Anführungszeichen begrenzen die Zeichenfolge und werden nicht mitgesendet.

Ohne Farbe gilt Hue 0x03B2. UO.Print(text, color) erwartet zuerst den Text; UO.ColorPrint(color, text) zuerst die Farbe.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Print`.

#### 2. PrintClientMessage

Zeigt eine lokale Fortschrittsmeldung oder Abbruchbedingung. Nur Sie sehen sie, andere Spieler nicht.

Die Zeile erscheint links unten im Spielfenster und im lokalen Journal. Eine Kopie steht in der IDE-Ausgabe. Im gemeinsamen Manager-Journal Skriptmeldungen (script) aktivieren; diese sind auch ohne Spielfenster verfügbar. Der Filter für Systemmeldungen des Servers (system) wählt sie nicht aus. Kein Sprachpaket wird gesendet. Für Text über dem Kopf dient UO.CharPrint.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PrintClientMessage`.

#### 3. Print

Ausgaben erweitern selbst das Journal. Suchergebnis oder letzte Zeile vor einer Diagnoseausgabe speichern. In schnellen Schleifen nur Änderungen melden, nicht jede Iteration.

Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `Print`.




## Beispiele

### Fortschrittsbericht

```vb
# Fortschrittsbericht
#
# Zeigt eine lokale Fortschrittsmeldung oder Abbruchbedingung. Nur Sie sehen sie, andere Spieler
# nicht.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # processed=12 ist eine Beispielanzahl bereits bearbeiteter Gegenstände. CStr wandelt sie in
    # Text um. Das Beispiel meldet nur die Anzahl und verschiebt keine Gegenstände.

    VAR processed = 12
    UO.Print("Processed item entries: " + CStr(processed), 0x0044)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- processed=12 ist eine Beispielanzahl bereits bearbeiteter Gegenstände. CStr wandelt sie in Text um. Das Beispiel meldet nur die Anzahl und verschiebt keine Gegenstände.

### Warnung bei Übergewicht

```vb
# Warnung bei Übergewicht
#
# Zeigt eine lokale Fortschrittsmeldung oder Abbruchbedingung. Nur Sie sehen sie, andere Spieler
# nicht.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # Liest Gewicht und Höchstgewicht. Ein unbekanntes oder null gesetztes Maximum bedeutet kein
    # Übergewicht. Bei weight >= maximum wird einmal ausgegeben und Main beendet; es wird nichts
    # abgelegt.

    VAR weight = UO.Weight()
    VAR maximum = UO.MaxWeight()
    IF maximum > 0 AND weight >= maximum THEN
        UO.Print("Too heavy: " + CStr(weight) + "/" + CStr(maximum), 0x0044)
        RETURN
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Liest Gewicht und Höchstgewicht. Ein unbekanntes oder null gesetztes Maximum bedeutet kein Übergewicht. Bei weight >= maximum wird einmal ausgegeben und Main beendet; es wird nichts abgelegt.

### Nur Gewichtsänderungen melden

```vb
# Nur Gewichtsänderungen melden
#
# Zeigt eine lokale Fortschrittsmeldung oder Abbruchbedingung. Nur Sie sehen sie, andere Spieler
# nicht.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # Main merkt sich das Gewicht, wartet 1000 Millisekunden und ruft den vollständig definierten
    # Helfer ReportWeight auf. Er meldet nur Änderungen und liefert das neue Gewicht für die nächste
    # Prüfung. Keine Endlosschleife.

    VAR previous = UO.Weight()
    UO.Wait(1000)
    previous = ReportWeight(previous, UO.Weight())
END SUB

SUB ReportWeight(previous, current)
    IF previous <> current THEN
        UO.Print("Weight changed: " + CStr(current), 0x0044)
    END IF
    RETURN current
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Main merkt sich das Gewicht, wartet 1000 Millisekunden und ruft den vollständig definierten Helfer ReportWeight auf. Er meldet nur Änderungen und liefert das neue Gewicht für die nächste Prüfung. Keine Endlosschleife.

---

[ru](API-UO-Print) · [en](API-UO-Print-en) · [uk](API-UO-Print-uk) · [de](API-UO-Print-de) · [fr](API-UO-Print-fr) · [it](API-UO-Print-it) · [es](API-UO-Print-es) · [zh-tw](API-UO-Print-zh-tw) · [ja](API-UO-Print-ja) · [ko](API-UO-Print-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
