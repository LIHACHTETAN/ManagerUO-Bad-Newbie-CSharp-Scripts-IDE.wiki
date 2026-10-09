# UO.AddType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Speichert einen benutzerfreundlichen Namen für den Grafiktyp eines Objekts oder Körpers mobile. Beispielsweise können Sie nach UO.AddType("bandage", 0x0E21) mit dem Namen "bandage" nach Bandagen suchen oder diese verwenden, ohne die Ziffer type in jeder Zeile zu wiederholen. Dies ist eine Name → Graphic-Zuordnungseinstellung, bei der kein Element erstellt oder ein bestimmtes ID gespeichert wird.

## Genaue Syntax

```text
UO.AddType(name:Any) -> Unit
UO.AddType(name:Any, type:Any) -> Unit
```

## Parameter

- `name` — Die erforderliche Zeichenfolge in Anführungszeichen ist Ihr Typname. Randräume werden entfernt, Groß- und Kleinschreibung spielt keine Rolle: "Bandage" und "bandage" sind ein Eintrag. Leere Zeichenfolge, numerischer Name, Wort any, Zeichen | und Steuerzeichen sind verboten. Dies ist ein Parameterwert, keine neue Variable oder kein UO-Befehl: Nachfolgende Aufrufe erfordern ebenfalls Anführungszeichen.
- `type` — Optional Integer 0..65535: Graphic/type, zum Beispiel 0x0E21 oder 3617. Eine Zeichenfolge mit einer Dezimal-/Hexadezimalzahl oder dem Namen eines bereits gespeicherten Typs ist akzeptabel; Letzterer kopiert seine aktuelle Nummer, stellt keine Verbindung zwischen Namen her. ID der Form 0x40001001, negative Zahlen, Brüche und unbekannte Namen werden nicht akzeptiert. Wenn kein Argument vorhanden ist, erscheint ein Auswahlcursor: Klicken Sie auf das geladene Element, auch innerhalb des Containers, oder mobile. Graphic des ausgewählten Objekts wird gespeichert; Bodenbelag und statische Fliesen sind nicht geeignet.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Schreiben Sie in eine separate Zeile, ohne VAR result = und ohne Vergleich mit True/1. Der Befehl gibt weder das ausgewählte type, serial noch ein Erfolgsflag zurück. Beim Abbrechen mit der Maus bleibt die alte Eingabe erhalten; wenn vorher kein Name vorhanden war, bleibt er undefiniert. Die nächste Skriptzeile wird nach einem normalen Abbruch ausgeführt. Lösen Sie die Aktion also nicht automatisch aus, vorausgesetzt, der Benutzer hat definitiv ein neues Element ausgewählt.

## Verhalten

- Die Form AddType(name, type) speichert die Nummer sofort, ohne Cursor und ohne Netzwerkaktion. Eine Wiederholung mit demselben Namen ersetzt ihren Typ. Ein fehlerhafter Wert zerstört den vorherigen Eintrag nicht. Das Formular AddType(name) wartet darauf, ausgewählt zu werden; Esc, das Ersetzen des Cursors durch eine andere Aktion oder ein ungeeignetes Ziel lässt den Eintrag unverändert. Durch das erzwungene Anhalten des Skripts wird die Wartezeit unterbrochen und nur der dazugehörige Cursor freigegeben.
- Typnamen werden von AddObject getrennt gehalten: Das gleiche Wort kann type in FindType und serial in UseObject darstellen. AddType("supply", 0x0E21) allein macht UseObject("supply") nicht gültig. Verwenden Sie für einen bestimmten Artikel AddObject/GetSerial; für eine Artikelfamilie - AddType und Parameter type.
- Namen werden in den Parametern type für FindType (alle Formen), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, aufgelöst. WaitTargetGround und WaitTargetObjectType. In Masken der Typen GetMobiles/FindAnyType/WaitTarget können Sie Namen über | kombinieren oder Array; Die notoriety-Regeln bleiben getrennt. Die Wörter human/near und andere FindMobile-Filter werden nicht überschrieben.
- Die Grafikoptionen MassMove, MassPriceMove, AllPrice, MoveItems, AddIgnoreList/DeleteIgnoreList, SetBadObject, WaitTargetTile, voll Target, GetStaticArt und Morph werden ebenfalls unterstützt. Dies ist kein Ersatz für numerische Argumente: Menge, Preis, Farbe, Ebene, Koordinaten, Entfernung, serial und Basic GetType lesen diese Tabelle nicht. Wildcard -1 und 0xFFFF in Suchbefehlen behalten ihre eigene Bedeutung; AddType ändert die Suchbedingungen nicht.
- Es wird nur Graphic gespeichert, keine Farbe, Menge, Behälter, Artikelname, Ebene oder Eigenschaften. Zwei Artikel des gleichen Typs mit unterschiedlichen Farben erfordern bei der Suche ein separates color. Der Eintrag bestätigt nicht, dass das Element derzeit vorhanden ist, verfügbar ist oder dass der Server die Aktion zulässt.
- Im Client bezieht sich die Tabelle auf den aktuellen Stand Basic dieses Profils und wird in die normale Speicherung des Profils einbezogen. Ein neues sauberes Profil erhält keine Namen anderer Personen. Die Namen stehen Skripten zur Verfügung, die diesen Status verwenden. Das Wörterbuch ist beim gleichzeitigen Lesen und Schreiben geschützt. Korrekte alte Einträge AddType mit Nummer werden automatisch übernommen; Der alte Nur-Name-Eintrag enthielt nicht das ausgewählte type und kann nicht wiederhergestellt werden.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteLegacyManualAlias

Verarbeitet genau eine oder zwei Positionen von AddType und übergibt sie an AddType.

Der Befehl gibt Unit zurück; Fügt nicht mehr verwendete Zeilen nicht mehr zu einer gemeinsamen Liste hinzu.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. AddType

Überprüft die Zeichenfolge name. In der zweiten Form erlaubt es eine Nummer/einen fertigen Namen; der erste fragt nach IApiTypeSelectionBridge.SelectType.

Speichert den Eintrag erst nach einem korrekten Wert oder einer korrekten Auswahl. Durch die Stornierung wird das vorherige Graphic nicht gelöscht.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddType`.

#### 3. SelectType

Verwendet SelectObject mit dem zur Anfrage gehörenden Cursor. Liest Graphic des ausgewählten Live-Objekts Entity im Spielstream.

Gibt nullable Integer: Graphic oder keine Auswahl zurück. Dies ist ein internes Ergebnis, kein UO.AddType-Ergebnis.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SelectType`.

#### 4. ResolveType

Bei bestimmten Parametern sucht type zunächst nach dem Stringnamen in state.Types, andernfalls wird eine numerische Konvertierung verwendet.

Gibt Graphic zurück. Ändert nichts an der allgemeinen Konvertierung von Zahlen, den Funktionen serial und Basic.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveType`.

#### 5. ParseTypeMask

Erlaubt Namen innerhalb von Zeichenfolgen mit | und Arrays und wendet dann die vorhandene Maskenanalyse an.

Vermischt die Typtabelle nicht mit notoriety; Die unbekannte Maske führt nicht zu einer Suche nach allen Objekten.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseTypeMask`.

Namen werden in den Grafikoptionen aufgelöst, dann gelten die normalen Regeln des entsprechenden Befehls. Durch das Erstellen eines Namens wird keine Spielaktion ausgeführt.


## Beispiele

### Sammle einen gefundenen Stapel Gold ein

```vb
SUB Main()
    # Der Name bezieht sich auf den Typ aller dieser Stacks, nicht nur auf einen ID.
    UO.AddType("gold_stack", 0x0EED)
    VAR item = UO.FindType("gold_stack", -1, "ground", 2)
    IF item = "" THEN
        UO.Print("No loaded gold stack within 2 tiles")
        RETURN
    END IF
    # 0 bedeutet den gesamten Stapel; Das Suchergebnis ist ein bestimmtes serial.
    VAR moved = UO.MoveItem(item, 0, "backpack")
    IF moved = 0 THEN
        UO.Print("Move request failed")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- gold_stack – Name; 0x0EED - Graphic Gold. FindType: -1 – jede Farbe, ground – Erde, 2 – Suchradius. Es wird die Zeichenfolge serial oder eine leere Zeichenfolge zurückgegeben.
- MoveItem erhält den gefundenen serial, 0 für den gesamten Stapel und backpack als Ziel. Dies ist ein Stapel, nicht alle Stapel im Umkreis. Die Verfügbarkeit der Übertragung und das tatsächliche Ergebnis hängen vom Server ab; Die Typdefinition selbst trägt nichts.

### Benutzen Sie den Verband nur, wenn Ihr Gesundheitszustand angeschlagen ist

```vb
SUB Main()
    UO.AddType("bandage", "0x0E21")
    IF UO.Life() >= UO.MaxHP() THEN
        RETURN
    END IF
    VAR bandage = UO.FindType("bandage", -1, "backpack", -1, TRUE)
    IF bandage = "" THEN
        UO.Print("No loaded bandages in backpack")
        RETURN
    END IF
    # Zuerst ist self an der Reihe, dann nutzt er den gefundenen Gegenstand.
    UO.WaitTargetObject("self")
    UO.UseObject(bandage)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Zeichenfolgennummer 0x0E21 wird als Integer Graphic gespeichert. Life/MaxHP vergleicht HP-Zeichen. FindType sucht rekursiv nach jeder Farbe im Rucksack; -1 bis distance verwenden das Standardsuchverhalten.
- self ist der Zweck der Anwendung, bandage nach FindType ist eine Variable mit serial. Die Warteschlange des Ziels wird vorbereitet, bevor der Gegenstand verwendet wird. Das Skript sendet die Verwendung und behauptet nicht, dass die Behandlung bereits abgeschlossen ist; Die Timer-/Behandlungsregeln hängen vom Server ab.

### Weisen Sie Ihr Werkzeug der Maus zu und wenden Sie es als separate Prozedur an

```vb
SUB Main()
    # Die einzige Einstellung besteht hier darin, auf das Werkzeug im Container zu klicken.
    # Esc behält die gleiche Zuordnung; Es gibt keine automatische Aktion.
    UO.AddType("my_tool")
END SUB

SUB UseSavedTool()
    # Nach erfolgreicher Einrichtung von my_tool separat ausführen.
    VAR used = UO.UseType("my_tool", -1, "backpack")
    IF used = 0 THEN
        UO.Print("No matching loaded tool in backpack")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Da Main nur name auflistet, öffnet sich der Cursor. Der Werkzeugtyp wird gespeichert, nicht sein ID und nicht seine Farbe. UseSavedTool ist eine normale eigenständige Prozedur BASIC, kein integrierter Befehl.
- UseType sucht im Rucksack nach einer Instanz eines gespeicherten Typs einer beliebigen Farbe und verwendet diese; gibt Integer serial oder 0 zurück, wenn es fehlt. Wenn der Name nie definiert wurde, handelt es sich um einen Argumentfehler und nicht um das Ergebnis von 0. Nach der Aufhebung der Zuweisung ruft Main UseSavedTool nicht auf.

---

[ru](API-UO-AddType) · [en](API-UO-AddType-en) · [uk](API-UO-AddType-uk) · [de](API-UO-AddType-de) · [fr](API-UO-AddType-fr) · [it](API-UO-AddType-it) · [es](API-UO-AddType-es) · [zh-tw](API-UO-AddType-zh-tw) · [ja](API-UO-AddType-ja) · [ko](API-UO-AddType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
