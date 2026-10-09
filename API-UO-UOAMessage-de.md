# UO.UOAMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Druckt eine lokale Nachricht an ClassicUO, wobei hue auf UO.FontColor gesetzt ist. Geeignet für Skriptbenachrichtigungen über Inventar, Routenstatus oder Etappenabschluss.

## Genaue Syntax

```text
UO.UOAMessage(text:Any) -> Unit
```

## Parameter

- `text` — Pflichttext; Any wird in einen String konvertiert. Für eine zusammengesetzte Nachricht verwenden Sie die Zeilen und CStr(number). Es gibt keine Ziel- oder Netzwerkkanaloptionen; Eine leere Zeile bedeutet nicht, dass der Vorgang erfolgreich war.

## Rückgabewert

Unit: Gibt keinen Text, keinen Protokollindex oder TRUE/FALSE zurück. Der Aufruf führt eine lokale Ausgabe durch; Es wird keine Anzeigebestätigung zurückgegeben.

## Verhalten

- Verwendet state.FontColor des aktuellen runtime, ursprünglich 0x03B2. Die Aufzeichnung erfolgt über den unteren Nachrichtenbereich und das Client-Protokoll sowie die IDE-Ausgabe.
- Sendet keine Sprache an den Server, verursacht kein Popup-Fenster und sendet keine Nachricht an einen anderen Spieler. Der reguläre UO.Print hat eine eigene Farbe.
- Für die Farbe einer Nachricht ohne Änderung von state.FontColor können Sie UO.Print(text,color) verwenden.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteLegacyManualAlias

FontColor speichert den numerischen Wert in state.FontColor; UOAMessage liest es und übergibt den Text an bridge.Print.

Die Einstellung gehört zum aktuellen runtime; das Ergebnis beider Befehle Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Print

Die Überladung Print(color,msg) bringt die Farbe auf 16-Bit hue.

Dies ist die lokale Ausgabe des Clients, nicht die Serversprache des Charakters.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Print`.

#### 3. PrintClientMessage

Überträgt den Text an die Standard-Endzeile/das Standardprotokoll und dupliziert die Nachricht an die IDE-Ausgabe.

Das Vorhandensein eines Eintrags in IDE allein bestätigt nicht die tatsächliche Wiedergabefarbe.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrintClientMessage`.

Für eine Nachricht ohne Statusänderung können Sie UO.Print(text,color) verwenden.


## Beispiele

### Markieren Sie den Lageralarm

```vb
SUB Main()
    # Hue wird vom folgenden UOAMessage nur in diesem Skript verwendet.
    UO.FontColor(0x0021)
    VAR first = UO.FindList("0x0EED", "backpack")
    IF first = "" THEN
        UO.UOAMessage("No gold in the loaded backpack")
    ELSE
        UO.UOAMessage("Gold units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0021 – Index hue; Der endgültige Farbton hängt von den hues-Dateien des Kunden ab. Die Nachricht ist lokal sichtbar; es wird nicht von der Figur gesprochen.

### Allgemeines Farbmeldeverfahren

```vb
SUB Main()
    Notice("Supplies checked", 0x0044)
    Notice("Restock needed", 0x0021)
END SUB

SUB Notice(text, hue)
    # hue – Farbindex, text – lokale Nachricht, keine Sprache auf dem Server.
    UO.FontColor(hue)
    UO.UOAMessage(text)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Vollständiges Notice akzeptiert Text und hue. Der zuletzt installierte hue bleibt für den nächsten UOAMessage dieses runtime erhalten. Es gibt hier kein integriertes FontColor() zum Lesen.

### Kehren Sie zu einer bekannten Grundfarbe zurück

```vb
SUB Main()
    VAR baseHue = 0x03B2
    TRY
        UO.FontColor(0x0021)
        UO.UOAMessage("Check the route before moving")
    FINALLY
        # Dies ist eine vorgegebene Grundeinstellung, kein Messwert der vorherigen Farbe.
        UO.FontColor(baseHue)
    END TRY
    UO.UOAMessage("Ready")
    UO.Print("Regular Print keeps its own color")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x03B2 ist der Anfangswert von FontColor des neuen runtime. Finally gibt bei normaler Fertigstellung/Fehlerbehandlung genau die ausgewählte Basis zurück; Der unbekannte vorherige Wert wird nicht wiederhergestellt.

---

[ru](API-UO-UOAMessage) · [en](API-UO-UOAMessage-en) · [uk](API-UO-UOAMessage-uk) · [de](API-UO-UOAMessage-de) · [fr](API-UO-UOAMessage-fr) · [it](API-UO-UOAMessage-it) · [es](API-UO-UOAMessage-es) · [zh-tw](API-UO-UOAMessage-zh-tw) · [ja](API-UO-UOAMessage-ja) · [ko](API-UO-UOAMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
