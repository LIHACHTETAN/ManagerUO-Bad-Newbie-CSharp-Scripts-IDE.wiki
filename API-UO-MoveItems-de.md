# UO.MoveItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überträgt alle geeigneten Gegenstände direkt von einem Behälter in einen anderen oder auf den Boden. Elemente werden von graphic und hue ausgewählt; Jeder Stapel wird vollständig übertragen. Dabei geht es um das Tragen von Dingen, nicht um das Gehen der Charaktere und nicht um die interaktive Einbindung von MassMove.

## Genaue Syntax

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```

## Parameter

- `Container` — Serial des Originalcontainers, z. B. backpack, "backpack", Name AddObject oder hex-ID. Der Inhalt muss bereits heruntergeladen sein. 0 ist keine gültige Quelle; ground wählt keine Dinge rund um den Charakter aus. Geben Sie für einen Rucksack backpack an, nicht self.
- `ItemsType` — Graphic eines Artikels, zum Beispiel 0x0EED – Gold. Keine ID-Dinge und nicht der Körper von mobile. Negative Zahl oder 0xFFFF – alle Typen. Array-/Typmaske wird nicht akzeptiert.
- `ItemsColor` — Hue Dinge. -1 (oder eine andere negative Zahl) und 0xFFFF – beliebig; 0 – nur hue 0. Nicht serial und nicht notoriety.
- `MoveIntoID` — Serial des Zielcontainers oder Objektalias. Für Ihren Rucksack - backpack. Für Land - die Nummer 0 (auch ground/"ground"/UO.Ground()). Quelle und Ziel müssen unterschiedlich sein. -1 ist in diesem Befehl nicht die Abkürzung für backpack. Self - serial mobile und ersetzt nicht automatisch seinen Rucksack.
- `X` — Wenn der Container ungleich Null ist, liegt die Position INNERHALB seines Gums; -1, -1 überlassen die Platzierung dem Server. Am Boden lauten die Weltkoordinaten 0..65535, beide sind erforderlich und nicht negativ. Nicht die Bildschirmpixel der Spielwelt und nicht der Endpunkt der Route.
- `Y` — Wenn der Container ungleich Null ist, liegt die Position INNERHALB seines Gums; -1, -1 überlassen die Platzierung dem Server. Am Boden lauten die Weltkoordinaten 0..65535, beide sind erforderlich und nicht negativ. Nicht die Bildschirmpixel der Spielwelt und nicht der Endpunkt der Route.
- `Z` — Die Höhe der Welt, wenn sie auf dem Boden liegt; Verwenden Sie die tatsächliche Höhe des Standorts (Protokollbereich -128..127). Im Containerbeispiel wird 0 angegeben. Dies ist kein Ausrüstungsschichtindex.
- `DelayMS` — Verzögerung zwischen akzeptierten Anfragen in Millisekunden. In Wirklichkeit ist max(GrabDelay, max(0, DelayMS)); Es gibt auch eine Wartezeit nach der letzten gesendeten Überweisung. 350 bedeutet nicht 350-Elemente und garantiert keine Bestätigung innerhalb von 350 ms.

## Rückgabewert

Die Any-Registrierung gibt tatsächlich Integer 1/TRUE zurück, wenn mindestens eine Übertragungsanforderung akzeptiert wird, andernfalls 0/FALSE. Hierbei handelt es sich nicht um eine Anzahl von Artikeln oder um eine Garantie dafür, dass ALLE Übereinstimmungen übertragen werden. Überprüfen Sie den Inhalt, nachdem der Server antwortet. Eine Notstornierung unterbricht den Vorgang und ist nicht zur Rückgabe von FALSE erforderlich.

## Verhalten

- Alle acht Argumente sind erforderlich. Es wird einmalig eine Liste direkter Kinder des Originalcontainers erstellt; Es gibt keine rekursive Durchquerung. Sobald eine Tasche in der Liste enthalten ist, wird sie zusammen mit ihrem Inhalt als ein Element verschoben und nicht ausgepackt.
- Nimmt den gesamten aktuellen Stapel jedes Spiels. Der Grenzwert für die Anzahl der Artikel oder Einheiten wird durch diesen Befehl nicht festgelegt; Für solche Szenarien siehe [UO.MassMove](API-UO-MassMove-de). Ignore wird für dieses Beispiel nicht als zusätzlicher Filter verwendet.
- Vor jeder Aktion wird erneut überprüft, ob sich der Artikel noch im Originalbehälter befindet. Das Verbot, einen Container in sich selbst/einen Nachkommen zu verschachteln, und die Nichtverfügbarkeit des Artikels können zu einem Überspringen führen. Eine Warteschlange ist keine Transaktion: Bereits übermittelte Aktionen werden nicht zurückgesetzt.
- Wenn source=0, identisches source/destination oder Masse mit negativem X/Y, wird 0 zurückgegeben und ein Fehler gemeldet. Der Server bestimmt die Auflösung, den Bereich, die Kapazität und das Endergebnis. Führen Sie keine anderen Arbeiten mit angehobenen Gegenständen gleichzeitig durch.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

In der Verzweigung konvertiert MoveItems acht Argumente und ruft bridge.MoveItems auf.

Das Skript selbst erstellt keine Route und geht nicht.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveContainerItems

Wählt direkten Inhalt nach type/hue aus; verlangt für jeden verfügbaren Artikel eine Übertragung und duldet eine Verzögerung.

Zählt ausgewählte und gesendete Artikel; nach außen MoveItems gibt nur Sent > 0 als 1/0 zurück.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveContainerItems`.

#### 3. TryMoveItemRequest

Prüft den Artikel/die Aufgabe, holt den gesamten Stapel ab und sendet DropItem.

Die Koordinaten hängen davon ab, ob der Container serial oder ground=0 ist.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TryMoveItemRequest`.

Die Beispiele geben vorhandene Container und explizite Koordinaten an; Der endgültige Inhalt wird durch Server-Updates bestätigt.


## Beispiele

### Sammle Gold aus der ausgewählten Truhe in deinen Rucksack

```vb
SUB Main()
    # Öffne vorher die Originaltruhe und wähle sie aus target.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse source = backpack OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    # source, gold type, any hue, backpack, auto X/Y, Z, delay ms.
    VAR sent = UO.MoveItems(source, 0x0EED, -1, backpack, -1, -1, 0, 350)
    IF sent = FALSE THEN
        UO.Print("No gold transfer request was accepted")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0EED - type Gold; -1 bis ItemsColor – jedes hue. -1,-1 nach backpack ist eine automatische Position im Gump, nicht im Boden. 350 ms – die minimal gewünschte Verzögerung unter Berücksichtigung von GrabDelay. Alle geraden Goldstapel werden im Ganzen genommen.

### Platzieren Sie die Bandagen an der angegebenen Stelle des Brust-Gumpas

```vb
SUB Main()
    # Öffne die Zieltruhe und wähle sie target aus, bevor du beginnst.
    VAR destination = ASC(UO.GetSerial("lasttarget"), 0)
    IF destination = 0 OrElse destination = backpack OrElse NOT UO.Exists(destination) THEN
        RETURN
    END IF
    # 30,40 – Koordinaten INNERHALB des destination-Fensters.
    VAR sent = UO.MoveItems(backpack, 0x0E21, -1, destination, 30, 40, 0, 350)
    IF sent <> 0 THEN
        UO.Print("Transfer requested; verify the destination contents")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0E21 – Bandagen, nicht der menschliche Körper. backpack – Quelle, destination – serial Truhe. Alle Übereinstimmungen werden an einen Punkt gesendet 30,40; Der Server kann die Stapel zusammenführen oder die Position anpassen.

### Legen Sie alle geraden Stapel der ausgewählten type nebeneinander auf den Boden

```vb
FUNCTION DropTypeBesideMe(itemType)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    # 0 - Erde. X/Y/Z sind die Koordinaten der Welt, nicht der Gump.
    RETURN UO.MoveItems(backpack, itemType, -1, 0, x, y, z, 350)
END FUNCTION

SUB Main()
    # Beispiel legt Gold aus. Überprüfen Sie vor dem Start die freie Zelle X+1/Y.
    IF NOT DropTypeBesideMe(0x0EED) THEN
        UO.Print("No ground drop request was accepted")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- itemType gibt den Typ an, nicht die Menge; Alle geraden Stapel werden in einem Rucksack transportiert. X+1/Y/Z ist ein Beispiel für einen benachbarten Punkt auf gleicher Höhe: Wählen Sie für eine Neigung/Wand die richtige Koordinate aus. Für den Weltmodus ist eine 0-Zuweisung erforderlich. TRUE spricht nur über die angenommene Anfrage, nicht über den freigegebenen Rucksack.

---

[ru](API-UO-MoveItems) · [en](API-UO-MoveItems-en) · [uk](API-UO-MoveItems-uk) · [de](API-UO-MoveItems-de) · [fr](API-UO-MoveItems-fr) · [it](API-UO-MoveItems-it) · [es](API-UO-MoveItems-es) · [zh-tw](API-UO-MoveItems-zh-tw) · [ja](API-UO-MoveItems-ja) · [ko](API-UO-MoveItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
