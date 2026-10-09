# UO.AddToSystemJournalEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schreibt eine lokale Zeile in Spielfenster und Journal mit angenäherter Formatierung. Hilfreich für unterscheidbare Skriptdiagnosen.

## Genaue Syntax

```text
UO.AddToSystemJournalEx(Text:Any, TextColor:Any, BGColor:Any, FontSize:Any, FontName:Any) -> Unit
```

## Parameter

- `Text` — Nachrichtentext. Zahlen ausdrücklich mit CStr verknüpfen; Namen und Koordinaten werden nicht automatisch eingesetzt. Anführungszeichen begrenzen die Zeichenfolge und werden nicht mitgesendet.
- `TextColor` — Textfarbe als 0xRRGGBB, kein UO-Hue. Alpha wird ignoriert. 0xFF8800 ist Orange; die Engine wählt die nächste UO-Palettenfarbe.
- `BGColor` — Negativ bedeutet Standardhintergrund, sonst RGB 0xRRGGBB. Der gewünschte Hintergrund wird in der IDE-Ausgabe protokolliert; hinter der Spielzeile wird kein eigenes farbiges Rechteck gezeichnet.
- `FontSize` — Gewünschte Punktgröße: <= 0 wird 10, danach Begrenzung auf 4..72. Der Spielschriftindex ist ganzzahlig (Größe + 1) / 3, keine genaue Desktop-Punktgröße.
- `FontName` — Schriftname für Formatierungsdetails in der IDE. Rand-Leerzeichen entfallen; leer bedeutet Consolas. Keine beliebige Windows-Schrift wird ins Spielfenster geladen.

## Rückgabewert

Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

## Verhalten

- Alle fünf Argumente sind nötig: Text, TextColor, BGColor, FontSize, FontName. Text bleibt lokal, die IDE speichert zusätzlich die gewünschte Formatierung. Hintergrund und Schriftname sind Metadaten, keine Zusage einer exakten Darstellung. ConColor überschreibt kein explizites RGB.
- Die Zeile erscheint links unten im Spielfenster und im lokalen Journal. Eine Kopie steht in der IDE-Ausgabe. Im gemeinsamen Manager-Journal Skriptmeldungen (script) aktivieren; diese sind auch ohne Spielfenster verfügbar. Der Filter für Systemmeldungen des Servers (system) wählt sie nicht aus. Kein Sprachpaket wird gesendet. Für Text über dem Kopf dient UO.CharPrint.
- [UO.Print](API-UO-Print-de) · [UO.CharPrint](API-UO-CharPrint-de) · [UO.ClientPrintEx](API-UO-ClientPrintEx-de) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Schreibt eine lokale Zeile in Spielfenster und Journal mit angenäherter Formatierung. Hilfreich für unterscheidbare Skriptdiagnosen.

#### 1. ExecuteClientApiCompatibility

Alle fünf Argumente sind nötig: Text, TextColor, BGColor, FontSize, FontName. Text bleibt lokal, die IDE speichert zusätzlich die gewünschte Formatierung. Hintergrund und Schriftname sind Metadaten, keine Zusage einer exakten Darstellung. ConColor überschreibt kein explizites RGB.

Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PrintFormattedJournal

Textfarbe als 0xRRGGBB, kein UO-Hue. Alpha wird ignoriert. 0xFF8800 ist Orange; die Engine wählt die nächste UO-Palettenfarbe. Negativ bedeutet Standardhintergrund, sonst RGB 0xRRGGBB. Der gewünschte Hintergrund wird in der IDE-Ausgabe protokolliert; hinter der Spielzeile wird kein eigenes farbiges Rechteck gezeichnet. Gewünschte Punktgröße: <= 0 wird 10, danach Begrenzung auf 4..72. Der Spielschriftindex ist ganzzahlig (Größe + 1) / 3, keine genaue Desktop-Punktgröße. Schriftname für Formatierungsdetails in der IDE. Rand-Leerzeichen entfallen; leer bedeutet Consolas. Keine beliebige Windows-Schrift wird ins Spielfenster geladen.

Alle fünf Argumente sind nötig: Text, TextColor, BGColor, FontSize, FontName. Text bleibt lokal, die IDE speichert zusätzlich die gewünschte Formatierung. Hintergrund und Schriftname sind Metadaten, keine Zusage einer exakten Darstellung. ConColor überschreibt kein explizites RGB.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PrintFormattedJournal`.

#### 3. Print

Nachrichtentext. Zahlen ausdrücklich mit CStr verknüpfen; Namen und Koordinaten werden nicht automatisch eingesetzt. Anführungszeichen begrenzen die Zeichenfolge und werden nicht mitgesendet.

Schreibt eine lokale Zeile in Spielfenster und Journal mit angenäherter Formatierung. Hilfreich für unterscheidbare Skriptdiagnosen.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `Print`.




## Beispiele

### UO.AddToSystemJournalEx — 1

```vb
# UO.AddToSystemJournalEx — 1
#
# Schreibt eine lokale Zeile in Spielfenster und Journal mit angenäherter Formatierung.
# Hilfreich für unterscheidbare Skriptdiagnosen.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # Orange, Standardhintergrund -1, Größe 12 ergibt UO-Schrift 4. Consolas steht in den
    # IDE-Details. Die Spielpalette kann vom genauen RGB abweichen.

    UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Orange, Standardhintergrund -1, Größe 12 ergibt UO-Schrift 4. Consolas steht in den IDE-Details. Die Spielpalette kann vom genauen RGB abweichen.

### UO.AddToSystemJournalEx — 2

```vb
# UO.AddToSystemJournalEx — 2
#
# Schreibt eine lokale Zeile in Spielfenster und Journal mit angenäherter Formatierung.
# Hilfreich für unterscheidbare Skriptdiagnosen.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # BGColor 0x112233 protokolliert einen Hintergrundwunsch in der IDE. FontSize=0 verwendet 10,
    # leerer FontName wird Consolas. Der Spielhintergrund wird damit nicht eingefärbt.

    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- BGColor 0x112233 protokolliert einen Hintergrundwunsch in der IDE. FontSize=0 verwendet 10, leerer FontName wird Consolas. Der Spielhintergrund wird damit nicht eingefärbt.

### UO.AddToSystemJournalEx — 3

```vb
# UO.AddToSystemJournalEx — 3
#
# Schreibt eine lokale Zeile in Spielfenster und Journal mit angenäherter Formatierung.
# Hilfreich für unterscheidbare Skriptdiagnosen.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # ReportCount ist vollständig definiert. Nur Änderungen werden gemeldet, Zunahmen grün und
    # Abnahmen rot. Die neue Anzahl wird zum nächsten Vergleich zurückgegeben; das ist das Ergebnis
    # von ReportCount, nicht AddToSystemJournalEx.

    VAR previous = 10
    previous = ReportCount(previous, 12)
END SUB

SUB ReportCount(previous, current)
    IF previous <> current THEN
        VAR textColor = 0xCC3333
        IF current > previous THEN
            textColor = 0x33AA66
        END IF
        UO.AddToSystemJournalEx("Count: " + CStr(current), textColor, -1, 10, "Consolas")
    END IF
    RETURN current
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ReportCount ist vollständig definiert. Nur Änderungen werden gemeldet, Zunahmen grün und Abnahmen rot. Die neue Anzahl wird zum nächsten Vergleich zurückgegeben; das ist das Ergebnis von ReportCount, nicht AddToSystemJournalEx.

---

[ru](API-UO-AddToSystemJournalEx) · [en](API-UO-AddToSystemJournalEx-en) · [uk](API-UO-AddToSystemJournalEx-uk) · [de](API-UO-AddToSystemJournalEx-de) · [fr](API-UO-AddToSystemJournalEx-fr) · [it](API-UO-AddToSystemJournalEx-it) · [es](API-UO-AddToSystemJournalEx-es) · [zh-tw](API-UO-AddToSystemJournalEx-zh-tw) · [ja](API-UO-AddToSystemJournalEx-ja) · [ko](API-UO-AddToSystemJournalEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
