# UO.UOSayColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet normale Sprache des Charakters an den Server, etwa eine Anfrage an einen Bankier oder einen Tierbefehl.

## Genaue Syntax

```text
UO.UOSayColor(Text:Any, Color:Any) -> Unit
```

## Parameter

- `Text` — Nachrichtentext. Zahlen ausdrücklich mit CStr verknüpfen; Namen und Koordinaten werden nicht automatisch eingesetzt. Anführungszeichen begrenzen die Zeichenfolge und werden nicht mitgesendet.
- `Color` — UO-Hue, kein RGB. Zahl oder Hex-Zeichenfolge; die unteren 16 Bits werden verwendet. Kein Graphic/Type. Die Beispiele wählen 0x0044. Ab Protokollversion 2.0.0 wird Unicode-Sprache gesendet, davor ASCII. SayU erzwingt kein Unicode im alten Protokoll. Ohne Farbe gilt SpeechHue des Profils; auch 0xFFFF bei UO.UOSayColor wählt diesen Wert. Der Text wird nicht als Skriptcode ausgeführt.

## Rückgabewert

Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

## Verhalten

- Ein verbundener Charakter ist erforderlich. Text wird als normale Sprache ohne Auswertung des Basic-Befehlspräfixes gesendet. bank und Shadow follow me sind Beispielformulierungen; an Server und Tiernamen anpassen. Reichweite, Berechtigung und NPC-Reaktion bestimmt der Server. Der Aufruf wartet auf kein Gump und garantiert keine Aktion.
- Ab Protokollversion 2.0.0 wird Unicode-Sprache gesendet, davor ASCII. SayU erzwingt kein Unicode im alten Protokoll. Ohne Farbe gilt SpeechHue des Profils; auch 0xFFFF bei UO.UOSayColor wählt diesen Wert. Der Text wird nicht als Skriptcode ausgeführt.
- [UO.Print](API-UO-Print-de) · [UO.CharPrint](API-UO-CharPrint-de) · [UO.Say](API-UO-Say-de) · [UO.ConColor](API-UO-ConColor-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Ein verbundener Charakter ist erforderlich. Text wird als normale Sprache ohne Auswertung des Basic-Befehlspräfixes gesendet. bank und Shadow follow me sind Beispielformulierungen; an Server und Tiernamen anpassen. Reichweite, Berechtigung und NPC-Reaktion bestimmt der Server. Der Aufruf wartet auf kein Gump und garantiert keine Aktion.

#### 1. ExecuteClientApiCompatibility

Nachrichtentext. Zahlen ausdrücklich mit CStr verknüpfen; Namen und Koordinaten werden nicht automatisch eingesetzt. Anführungszeichen begrenzen die Zeichenfolge und werden nicht mitgesendet.

Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. Say

Sendet normale Sprache des Charakters an den Server, etwa eine Anfrage an einen Bankier oder einen Tierbefehl.

Ein verbundener Charakter ist erforderlich. Text wird als normale Sprache ohne Auswertung des Basic-Befehlspräfixes gesendet. bank und Shadow follow me sind Beispielformulierungen; an Server und Tiernamen anpassen. Reichweite, Berechtigung und NPC-Reaktion bestimmt der Server. Der Aufruf wartet auf kein Gump und garantiert keine Aktion.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Say`.

#### 3. Say

UO-Hue, kein RGB. Zahl oder Hex-Zeichenfolge; die unteren 16 Bits werden verwendet. Kein Graphic/Type. Die Beispiele wählen 0x0044.

Ab Protokollversion 2.0.0 wird Unicode-Sprache gesendet, davor ASCII. SayU erzwingt kein Unicode im alten Protokoll. Ohne Farbe gilt SpeechHue des Profils; auch 0xFFFF bei UO.UOSayColor wählt diesen Wert. Der Text wird nicht als Skriptcode ausgeführt.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `Say`.




## Beispiele

### Einen Bankier ansprechen

```vb
# Einen Bankier ansprechen
#
# Sendet normale Sprache des Charakters an den Server, etwa eine Anfrage an einen Bankier oder
# einen Tierbefehl.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # Connected wird vor dem Senden geprüft. bank ist gesprochener Text, kein API-Name.
    # Normalerweise ist ein geeigneter NPC in der Nähe nötig; die Formulierung gegebenenfalls
    # ersetzen.

    IF UO.Connected() THEN
        UO.UOSayColor("bank", 0x0044)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Connected wird vor dem Senden geprüft. bank ist gesprochener Text, kein API-Name. Normalerweise ist ein geeigneter NPC in der Nähe nötig; die Formulierung gegebenenfalls ersetzen.

### Tier über seinen Namen ansprechen

```vb
# Tier über seinen Namen ansprechen
#
# Sendet normale Sprache des Charakters an den Server, etwa eine Anfrage an einen Bankier oder
# einen Tierbefehl.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # petName ist der eigene Tiername, hier Shadow. Daraus entsteht Shadow follow me. Das Tier soll
    # Ihnen folgen; UO.Follow dagegen bewegt Ihren Charakter.

    VAR petName = "Shadow"
    IF UO.Connected() THEN
        UO.UOSayColor(petName + " follow me", 0x0044)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- petName ist der eigene Tiername, hier Shadow. Daraus entsteht Shadow follow me. Das Tier soll Ihnen folgen; UO.Follow dagegen bewegt Ihren Charakter.

### Bank nur bei Übergewicht anfordern

```vb
# Bank nur bei Übergewicht anfordern
#
# Sendet normale Sprache des Charakters an den Server, etwa eine Anfrage an einen Bankier oder
# einen Tierbefehl.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen; das Ergebnis ist weder True/False noch
# Serial oder Anzahl. Die Rückkehr bestätigt keine Serverantwort.

SUB Main()
    # RequestBankIfHeavy prüft Verbindung und ein bekanntes positives Höchstgewicht. Nur bei
    # Übergewicht sendet es bank und gibt 1 für eine gesendete Anfrage zurück, sonst 0. Dies ist der
    # Rückgabewert des Helfers, nicht des Sprachbefehls.

    RETURN RequestBankIfHeavy()
END SUB

SUB RequestBankIfHeavy()
    IF NOT UO.Connected() THEN
        RETURN 0
    END IF
    VAR maximum = UO.MaxWeight()
    IF maximum <= 0 OR UO.Weight() < maximum THEN
        RETURN 0
    END IF
    UO.UOSayColor("bank", 0x0044)
    RETURN 1
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- RequestBankIfHeavy prüft Verbindung und ein bekanntes positives Höchstgewicht. Nur bei Übergewicht sendet es bank und gibt 1 für eine gesendete Anfrage zurück, sonst 0. Dies ist der Rückgabewert des Helfers, nicht des Sprachbefehls.

---

[ru](API-UO-UOSayColor) · [en](API-UO-UOSayColor-en) · [uk](API-UO-UOSayColor-uk) · [de](API-UO-UOSayColor-de) · [fr](API-UO-UOSayColor-fr) · [it](API-UO-UOSayColor-it) · [es](API-UO-UOSayColor-es) · [zh-tw](API-UO-UOSayColor-zh-tw) · [ja](API-UO-UOSayColor-ja) · [ko](API-UO-UOSayColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
