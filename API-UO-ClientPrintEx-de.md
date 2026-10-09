# UO.ClientPrintEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Zeigt nur für dich sichtbaren Text über einem geladenen Objekt, etwa eine Zielmarkierung oder Warnung über deinem Charakter. Das ist weder gesprochener Text noch eine Meldung unten links.

## Genaue Syntax

```text
UO.ClientPrintEx(SenderID:Any, Color:Any, Font:Any, Text:Any) -> Unit
```

## Parameter

- `SenderID` — Objekt-Serial, keine Grafik/type oder Koordinate. UO.CharPrint mit drei Argumenten löst auch self, lasttarget und gespeicherte Objektnamen auf. SenderID bei UO.ClientPrintEx benötigt eine Zahl wie UO.Hex2Int(UO.GetSerial("self")); Text-Aliase werden dort nicht als Objekte aufgelöst.
- `Color` — UO-Hue, kein RGB. Verwendet werden die unteren 16 Bit, beispielsweise 0x0044. -1 wird 0xFFFF, nicht „beliebige Farbe“. ConColor wird hier nicht benutzt.
- `Font` — UO-Schriftindex, keine Punktgröße oder Windows-Schrift. Auf 0..255 begrenzt; verfügbare Schriften hängen von den Spieldateien ab. Die Beispiele verwenden Index 3.
- `Text` — Nachrichtentext. Zahlen ausdrücklich mit CStr verknüpfen; Namen und Koordinaten werden nicht automatisch eingesetzt. Anführungszeichen begrenzen die Zeichenfolge und werden nicht mitgesendet.

## Rückgabewert

Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

## Verhalten

- Das Objekt muss in der geladenen Welt existieren und darf nicht zerstört sein. Leerer Text oder fehlende Ziele werden nicht gezeichnet. Der Befehl lädt keine Objekte vom Server. Andere Spieler und der Server erhalten den Text nicht. Ohne Grafikfenster ist kein Welttext sichtbar; für Diagnosen das Systemjournal des Managers nutzen.
- UO.CharPrint(color, msg) wählt den eigenen Charakter, UO.CharPrint(id, color, msg) das angegebene Objekt. Beide verwenden Schrift 3. UO.ClientPrintEx braucht alle vier Argumente: SenderID, Color, Font, Text.
- UO-Schriftindex, keine Punktgröße oder Windows-Schrift. Auf 0..255 begrenzt; verfügbare Schriften hängen von den Spieldateien ab. Die Beispiele verwenden Index 3.
- GetSerial liefert Hex-Text. Hex2Int wandelt ihn vor dem Vergleich mit der Zahl 0 in Integer um. Die Zeichenfolge "0x00000000" nicht direkt mit Integer 0 vergleichen.
- [UO.Print](API-UO-Print-de) · [UO.CharPrint](API-UO-CharPrint-de) · [UO.ClientPrintEx](API-UO-ClientPrintEx-de) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Zeigt nur für dich sichtbaren Text über einem geladenen Objekt, etwa eine Zielmarkierung oder Warnung über deinem Charakter. Das ist weder gesprochener Text noch eine Meldung unten links.

#### 1. ExecuteClientApiCompatibility

Objekt-Serial, keine Grafik/type oder Koordinate. UO.CharPrint mit drei Argumenten löst auch self, lasttarget und gespeicherte Objektnamen auf. SenderID bei UO.ClientPrintEx benötigt eine Zahl wie UO.Hex2Int(UO.GetSerial("self")); Text-Aliase werden dort nicht als Objekte aufgelöst.

UO.CharPrint(color, msg) wählt den eigenen Charakter, UO.CharPrint(id, color, msg) das angegebene Objekt. Beide verwenden Schrift 3. UO.ClientPrintEx braucht alle vier Argumente: SenderID, Color, Font, Text.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. CharPrintEx

UO-Hue, kein RGB. Verwendet werden die unteren 16 Bit, beispielsweise 0x0044. -1 wird 0xFFFF, nicht „beliebige Farbe“. ConColor wird hier nicht benutzt. UO-Schriftindex, keine Punktgröße oder Windows-Schrift. Auf 0..255 begrenzt; verfügbare Schriften hängen von den Spieldateien ab. Die Beispiele verwenden Index 3.

Das Objekt muss in der geladenen Welt existieren und darf nicht zerstört sein. Leerer Text oder fehlende Ziele werden nicht gezeichnet. Der Befehl lädt keine Objekte vom Server. Andere Spieler und der Server erhalten den Text nicht. Ohne Grafikfenster ist kein Welttext sichtbar; für Diagnosen das Systemjournal des Managers nutzen.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CharPrintEx`.

#### 3. Print

Nachrichtentext. Zahlen ausdrücklich mit CStr verknüpfen; Namen und Koordinaten werden nicht automatisch eingesetzt. Anführungszeichen begrenzen die Zeichenfolge und werden nicht mitgesendet.

Zeigt nur für dich sichtbaren Text über einem geladenen Objekt, etwa eine Zielmarkierung oder Warnung über deinem Charakter. Das ist weder gesprochener Text noch eine Meldung unten links.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `Print`.




## Beispiele

### UO.ClientPrintEx — 1

```vb
# UO.ClientPrintEx — 1
#
# Zeigt nur für dich sichtbaren Text über einem geladenen Objekt, etwa eine Zielmarkierung oder
# Warnung über deinem Charakter. Das ist weder gesprochener Text noch eine Meldung unten links.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # Die kurze CharPrint-Form zeigt Ready über dir. ClientPrintEx ermittelt die Serial mit
    # UO.Hex2Int(UO.GetSerial("self")) und übergibt Schrift 3 ausdrücklich. Kein Spielmodus wird
    # eingeschaltet.
    # GetSerial liefert Hex-Text. Hex2Int wandelt ihn vor dem Vergleich mit der Zahl 0 in Integer
    # um. Die Zeichenfolge "0x00000000" nicht direkt mit Integer 0 vergleichen.

    UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die kurze CharPrint-Form zeigt Ready über dir. ClientPrintEx ermittelt die Serial mit UO.Hex2Int(UO.GetSerial("self")) und übergibt Schrift 3 ausdrücklich. Kein Spielmodus wird eingeschaltet.
- GetSerial liefert Hex-Text. Hex2Int wandelt ihn vor dem Vergleich mit der Zahl 0 in Integer um. Die Zeichenfolge "0x00000000" nicht direkt mit Integer 0 vergleichen.

### UO.ClientPrintEx — 2

```vb
# UO.ClientPrintEx — 2
#
# Zeigt nur für dich sichtbaren Text über einem geladenen Objekt, etwa eine Zielmarkierung oder
# Warnung über deinem Charakter. Das ist weder gesprochener Text noch eine Meldung unten links.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # target enthält die Serial des letzten Ziels. Bei null gibt es in diesem Beispiel nichts zu
    # markieren. Selected target ist nur eine lokale Beschriftung; sie greift nicht an und
    # beantwortet keinen Server-Zielcursor.
    # GetSerial liefert Hex-Text. Hex2Int wandelt ihn vor dem Vergleich mit der Zahl 0 in Integer
    # um. Die Zeichenfolge "0x00000000" nicht direkt mit Integer 0 vergleichen.

    VAR target = UO.Hex2Int(UO.GetSerial("lasttarget"))
    IF target <> 0 THEN
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- target enthält die Serial des letzten Ziels. Bei null gibt es in diesem Beispiel nichts zu markieren. Selected target ist nur eine lokale Beschriftung; sie greift nicht an und beantwortet keinen Server-Zielcursor.
- GetSerial liefert Hex-Text. Hex2Int wandelt ihn vor dem Vergleich mit der Zahl 0 in Integer um. Die Zeichenfolge "0x00000000" nicht direkt mit Integer 0 vergleichen.

### UO.ClientPrintEx — 3

```vb
# UO.ClientPrintEx — 3
#
# Zeigt nur für dich sichtbaren Text über einem geladenen Objekt, etwa eine Zielmarkierung oder
# Warnung über deinem Charakter. Das ist weder gesprochener Text noch eine Meldung unten links.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # ShowWeightWarning ist unten vollständig definiert. Sie vergleicht Gewicht und bekannte
    # positive Grenze und warnt nur bei Überlast über deinem Charakter. Nichts wird abgelegt; CStr
    # erzeugt den Gewichtstext.
    # GetSerial liefert Hex-Text. Hex2Int wandelt ihn vor dem Vergleich mit der Zahl 0 in Integer
    # um. Die Zeichenfolge "0x00000000" nicht direkt mit Integer 0 vergleichen.

    ShowWeightWarning(UO.Weight(), UO.MaxWeight())
END SUB

SUB ShowWeightWarning(weight, maximum)
    IF maximum > 0 AND weight >= maximum THEN
        UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + CStr(weight))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ShowWeightWarning ist unten vollständig definiert. Sie vergleicht Gewicht und bekannte positive Grenze und warnt nur bei Überlast über deinem Charakter. Nichts wird abgelegt; CStr erzeugt den Gewichtstext.
- GetSerial liefert Hex-Text. Hex2Int wandelt ihn vor dem Vergleich mit der Zahl 0 in Integer um. Die Zeichenfolge "0x00000000" nicht direkt mit Integer 0 vergleichen.

---

[ru](API-UO-ClientPrintEx) · [en](API-UO-ClientPrintEx-en) · [uk](API-UO-ClientPrintEx-uk) · [de](API-UO-ClientPrintEx-de) · [fr](API-UO-ClientPrintEx-fr) · [it](API-UO-ClientPrintEx-it) · [es](API-UO-ClientPrintEx-es) · [zh-tw](API-UO-ClientPrintEx-zh-tw) · [ja](API-UO-ClientPrintEx-ja) · [ko](API-UO-ClientPrintEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
