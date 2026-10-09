# UO.UseType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Findet ein Element des gewünschten graphic/type und wendet es an. Trinken Sie beispielsweise einen Trank aus einem Rucksack, öffnen Sie einen Rucksack in der Nähe oder verwenden Sie einen Gegenstand aus einem ausgewählten Behälter. Dieser Befehl sucht nicht nach dem Zeichen und verschiebt es auch nicht. Wenn für ein Element ein Umfang erforderlich ist, muss das Ziel separat vorbereitet werden.

## Genaue Syntax

```text
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseType(type:Integer) -> Integer
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
```

## Parameter

- `type` — Graphic-Element: Zahl oder hex-Zeichenfolge; Zum Beispiel ist 0x0F0C eine Art Heiltrank, 0x0E75 ist ein Rucksack. Dies ist kein serial- oder body-Charakter. Eine negative Zahl oder 0xFFFF ermöglicht jedes type; Für sinnvolle Aktionen ist der präzise graphic besser.
- `ObjType` — Graphic-Element: Zahl oder hex-Zeichenfolge; Zum Beispiel ist 0x0F0C eine Art Heiltrank, 0x0E75 ist ein Rucksack. Dies ist kein serial- oder body-Charakter. Eine negative Zahl oder 0xFFFF ermöglicht jedes type; Für sinnvolle Aktionen ist der präzise graphic besser.
- `color` — Hue-Element, Standard -1 (beliebig). Jede negative Zahl oder 0xFFFF entfernt den Filter; 0 wählt einen unbemalten Gegenstand. Nicht notoriety und nicht die Textfarbe.
- `Color` — Hue-Element, Standard -1 (beliebig). Jede negative Zahl oder 0xFFFF entfernt den Filter; 0 wählt einen unbemalten Gegenstand. Nicht notoriety und nicht die Textfarbe.
- `container` — Standard -1: Ihr Rucksack und geladene Untercontainer. "my" bedeutet dasselbe. "backpack" oder der explizite serial des Containers definiert die Wurzel der rekursiven Durchquerung. ground/"ground"/UO.Ground(), numerische 0/1 bezeichnen nur Objekte der Welt. Self ist kein Synonym für backpack; Verwenden Sie einen speziellen Rucksack. Ein unbekannter/Null-Objektalias kann als Rucksack aufgelöst werden: Überprüfen Sie zunächst den übertragenen Container über Exists.
- `distance` — Maximaler geometrischer Bereich X/Y, nicht Pfadlänge. Standardmäßig oder mit einem negativen Argument - FindDistance. 0 bedeutet dieselbe Zelle. Bei Gegenständen in einem Container berücksichtigt der Auftraggeber die Entfernung zum Eigentümer.
- `nearest` — Standardwert TRUE: Wählen Sie das nächstgelegene Element aus. Wenn es gleich ist, ist das kleinere Element serial. FALSE: der erste, der beim Durchlaufen ohne Sortieren gefunden wird. Nicht die Anzahl der Artikel oder der Laufmodus.
- `maxZ` — Der maximale absolute Unterschied zwischen der Welthöhe Z und dem Zeichen. Standardmäßig oder mit einem negativen Argument - FindVertical. Für 0 ist das gleiche Z erforderlich. Für den Gegenstand im Beutel wird die Höhe des Außenbehälters auf dem Boden oder der Charakter des Besitzers verwendet; Interne Gump-Koordinaten gelten nicht als Weltkoordinaten. Hierbei handelt es sich um einen Höhenfilter, nicht um eine Überprüfung der Gehbarkeit oder Sichtlinie.

## Rückgabewert

Integer – serial des Artikels, für den UseObject aufgerufen wird; 0, wenn es keine Übereinstimmungen gibt. Sogar die Registrierung bei ReturnKind Any gibt tatsächlich eine Nummer zurück. Dies ist nicht TRUE/FALSE oder Bestätigung der Servernutzung: Überprüfen Sie used <> 0, nicht used = TRUE. Damit der Effekt erfolgreich ist, ist eine separate Prüfung auf Status, Inhalt oder Protokoll erforderlich.

## Verhalten

- Von den Argumenten 1 bis 6. Geben Sie zum Festlegen des Bereichs auch color und container an. Um maxZ anzugeben, füllen Sie alle sechs Positionen aus. Array type, Maske über | und zusätzliche Ziele werden von diesem Befehl nicht akzeptiert.
- Regelmäßige Formen mit Integer/String und erweiterte Formen verwenden CompactUseType: nur items, Ignore, Abstand und Höhe; Container werden rekursiv über bereits geladene Inhalte durchlaufen. Der Ladebehälter öffnet sich nicht automatisch. FindItem/FindCount/GetFoundItems werden von diesem Zweig nicht aktualisiert.
- Die Höhe gemeinsam genutzter Eigentümer und Container wird einmal pro Aufruf berechnet, um zu vermeiden, dass der Durchlauf für jeden Stapel wiederholt wird. Eine kreisförmige oder übermäßig tiefe Kette von Containern (128-Links ohne gefundene Wurzel) wird nicht als Höhenübereinstimmung verwendet.
- Die gemeinsam genutzte kompatible Registrierung der beiden Any bleibt erhalten: Der Anruf wird mithilfe von FindType über den Rucksack an bridge.UseType weitergeleitet, Find* aktualisiert und das erste Ergebnis ausgewählt. Für eine vorhersehbare, kompakte Form verwenden Sie Integer/String anstelle impliziter Konvertierungen ungeeigneter Werttypen.
- UseObject sendet eine Cast-Aktion, aber der Befehl wartet nicht auf target, Heilung, Trinken, Fensteröffnung oder Serverausfall. Der Suchbereich erweitert nicht den vom Server zugelassenen Nutzungsbereich.
- Wenn es keine Übereinstimmung gibt, gibt das kompakte Formular eine Nachricht aus und gibt 0 zurück. Liegt kein Charakter/Verbindung vor, ist das Ergebnis nicht als Handlungserlaubnis zu werten. Für genaues ID verwenden Sie [UO.UseObject](API-UO-UseObject-de).

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. CompactUseType

Konvertiert Parameter, ruft Elemente ab und wendet Filter an type/hue/Ignore/distance/Z.

Wählt einen serial aus, ruft UseObject auf; Find* wird nicht ausgefüllt.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactUseType`.

#### 2. EnumerateUseTypeItems

Nimmt GetWorldItems für ground oder umgeht GetContent des Stammverzeichnisses und verschachtelter Elemente mit Wiedergabeschutz.

Nur Kundendaten; contents fordert fehlende nicht an.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EnumerateUseTypeItems`.

#### 3. ResolveUseTypeWorldHeight

Es klettert ContainerOf zum äußeren Container oder mobile und liest seine Welt Z.

Der gemeinsame Stamm wird pro Aufruf zwischengespeichert; Schlaufen und eine zu tiefe Kette sind nicht erlaubt.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveUseTypeWorldHeight`.

#### 4. UseType

Die allgemein kompatible Form Any/Any wendet das erste Ergebnis von FindType aus backpack an.

Gibt serial/0 zurück und aktualisiert Find*.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseType`.

Die Beispiele verwenden präzise numerische Argumente in kompakter Form. Die Auswahl eines Gegenstands und die Bestätigung des Spieleffekts sind verschiedene Schritte.


## Beispiele

### Benutze einen Heiltrank aus dem Rucksack

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    # Der einzige Parameter ist type; Jede Farbe, die Wurzel ist ein Rucksack.
    VAR used = UO.UseType(0x0F0C)
    IF used = 0 THEN
        UO.Print("No matching healing potion in the loaded backpack")
    ELSE
        # used – ID des verwendeten Gegenstands, nicht die Menge der wiederhergestellten Gesundheit.
        UO.Print("Potion use requested; check health and the game message")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0F0C ist ein Beispiel für einen Standard-Heiltrank. Der Server lehnt die Aktion möglicherweise aufgrund des Charakterzustands, der Latenz oder seiner eigenen Regeln ab. Farbe und Bereich werden nicht gesondert angegeben: Es gilt defaults.

### Öffne innerhalb von zwei Zellen den nächstgelegenen Rucksack auf dem Boden

```vb
SUB Main()
    # type, hue, ground, radius, nearest, maxZ.
    VAR bag = UO.UseType(0x0E75, -1, ground, 2, TRUE, 4)
    IF bag <> 0 THEN
        UO.AddObject("nearby_bag", bag)
    ELSE
        UO.Print("No suitable ground backpack within the selected bounds")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0E75 – type Rucksack, -1 – alle hue, ground – Weltobjekte. 2 – Zellen X/Y, TRUE – am nächsten, 4 – Differenz Z. Geben Sie bag - ID zurück. Der Zugriff auf Inhalte wird vom Server bestimmt; Das Team holt den Rucksack nicht ab.

### Verwenden Sie einen Artikel aus einem vorgewählten Behälter

```vb
FUNCTION UseFromNamedSupply(itemType)
    VAR source = ASC(UO.GetSerial("supply"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN 0
    END IF
    # Zum Einladen des Inhalts muss der Container vorher geöffnet werden.
    # 0 – exakt hue, 2 – Radius, FALSE – ohne Sortierung, 16 – Toleranz Z.
    RETURN UO.UseType(itemType, 0, source, 2, FALSE, 16)
END FUNCTION

SUB Main()
    # Wählen Sie vor dem Start den gewünschten Container aus und öffnen Sie ihn im Spiel.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    UO.AddObject("supply", source)
    VAR used = UseFromNamedSupply(0x0F0C)
    IF used = 0 THEN
        UO.Print("Supply item was not found with these filters")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- itemType – graphic Dinge, source – separater serial Container. Der Helfer gibt serial/0 genauso zurück wie UseType. Sogar ein gefundener Gegenstand kann vom Server daran gehindert werden, aus einem anderen oder einem entfernten Container verwendet zu werden.

---

[ru](API-UO-UseType) · [en](API-UO-UseType-en) · [uk](API-UO-UseType-uk) · [de](API-UO-UseType-de) · [fr](API-UO-UseType-fr) · [it](API-UO-UseType-it) · [es](API-UO-UseType-es) · [zh-tw](API-UO-UseType-zh-tw) · [ja](API-UO-UseType-ja) · [ko](API-UO-UseType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
