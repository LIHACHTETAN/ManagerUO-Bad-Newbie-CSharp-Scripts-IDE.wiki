# UO.FontColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Legt hue des nachfolgenden lokalen UO.UOAMessage dieses Skripts fest. Ändert nicht die Sprachfarbe des Charakters, das reguläre UO.Print-, InfoFindList- oder IDE-Thema.

## Genaue Syntax

```text
UO.FontColor(color:Any) -> Unit
```

## Parameter

- `color` — Obligatorischer numerischer Index hue 0..65535, zum Beispiel 0x0044. Dies ist nicht RGB. Integer wird im Inneren gespeichert und wenn die Ausgabe in ushort konvertiert wird; -1 bedeutet NICHT Zurücksetzen und wird zu 65535. Der Startwert des neuen runtime ist 0x03B2. Es gibt keine Form ohne Argument.

## Rückgabewert

Unit: kein Ergebnis, alte Farbe oder Erfolgszeichen. Um Ihre Einstellung später zurückzusetzen, speichern Sie den ausgewählten hue in einer Skriptvariablen.

## Verhalten

- Ändert nur state.FontColor, druckt keine Nachricht und sendet kein Netzwerkpaket.
- Gültig bis zum nächsten FontColor im selben runtime. Ein anderes unabhängiges Skript hat seinen eigenen Status. UO.Print(text,color) legt die Farbe direkt fest und liest FontColor nicht.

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

[ru](API-UO-FontColor) · [en](API-UO-FontColor-en) · [uk](API-UO-FontColor-uk) · [de](API-UO-FontColor-de) · [fr](API-UO-FontColor-fr) · [it](API-UO-FontColor-it) · [es](API-UO-FontColor-es) · [zh-tw](API-UO-FontColor-zh-tw) · [ja](API-UO-FontColor-ja) · [ko](API-UO-FontColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
