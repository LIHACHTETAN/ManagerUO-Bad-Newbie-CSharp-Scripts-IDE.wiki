# UO.AddFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt die Regel type/hue zum benannten Satz für UO.FindList hinzu. Mit dem Set können Sie wiederholt nach mehreren Objekt- oder Körpertypen mobiles suchen und die Priorität der Typen anhand der Reihenfolge der Hinzufügung festlegen.

## Genaue Syntax

```text
UO.AddFindList(list:Any, type:Any) -> Unit
UO.AddFindList(list:Any, type:Any, color:Any) -> Unit
```

## Parameter

- `list` — Der Name des Regelsatzes, zum Beispiel "loot". Übergeben Sie die Zeichenfolge ohne |: Dieses Zeichen wird als Trennzeichen innerhalb des Datensatzes verwendet. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist kein serial-Container oder ein Array gefundener Elemente.
- `type` — Der Graphic/type eines Artikels ist entweder body mobile und nicht sein serial. Normalerweise Integer 0..65535, einschließlich 0x0EED; -1 oder 0xFFFF bedeutet bei der Suche ein beliebiges type. Geben Sie einen Wert pro Eintrag an. Mehrere Typen werden durch separate Aufrufe hinzugefügt.
- `color` — Hue eines Objekts/Körpers, nicht RGB. Integer 0..65535; 0 – normal hue 0, -1 oder 0xFFFF – beliebig. In AddFindList bedeutet das Weglassen von color, dass bei der Suche ein beliebiges hue vorhanden ist.

## Rückgabewert

Unit: Kein Rückgabewert. Weisen Sie den Aufruf keiner Variablen zu und testen Sie ihn nicht gegen TRUE/1. Der Status der Definitionen kann durch UO.InfoFindList() abgeleitet werden; die Suche selbst wird separat über UO.FindList() gestartet.

## Verhalten

- Die Definitionen liegen im angegebenen Skriptzustand runtime vor. Unabhängig davon verfügt runtime über ein eigenes Set. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Set erneut bereitzustellen, rufen Sie zunächst ClearFindList("name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als "3821" gespeichert, die Zeichenfolge "0x0EED" wird als "0x0EED" gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht genau den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.
- Die Argumente werden sofort gespeichert; der numerische Wert type/hue wird bei FindList geprüft. AddFindList sucht nicht nach Artikeln, trägt sie nicht und fügt serial nicht zu Ignore hinzu.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. RegisterLegacyManualAliases

Registriert den Namen und die gültige Anzahl von Argumenten.

Alle Formen dieses Befehls geben Unit zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

Im Zweig addfindlist werden die übertragenen Felder über | verbunden und fügt den Eintrag am Ende der Liste hinzu.

Funktioniert mit der AddFindList-Gruppe im state.LegacyLists des aktuellen runtime; sendet keine Spielpakete.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Die folgenden Beispiele zeigen die tatsächliche Verwendung der Definitionen. Interne Namen C# werden nicht von BASIC aufgerufen.


## Beispiele

### Bereiten Sie Ihr eigenes Beuteset vor und erzielen Sie Ergebnisse

```vb
SUB BuildLoot()
    # Das Löschen nur unseres Sets verhindert Duplikate bei einem erneuten Aufruf.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # ground: geladene Weltobjekte; 2: Radius, -1: beliebig notoriety.
    # FALSE: zuerst Gold, dann zweites type; maxZ=5; Ignore ist gültig.
    VAR first = UO.FindList("loot", ground, 2, -1, FALSE, 5, FALSE)
    IF first = "" THEN
        UO.Print("No matching loot nearby")
        RETURN
    END IF
    VAR items = UO.GetFoundItems()
    FOR EACH item IN items
        UO.Print(UO.GetName(item) + " | stack: " + CStr(UO.FindCount(item)))
    NEXT
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0EED – Gold, 0x0F7A – zweiter graphic des Sets. Wenn die Serverdaten unterschiedlich sind, ersetzen Sie graphics. Das vollständige BuildLoot-Verfahren ist oben angegeben.
- FindCount(item) liest die Anzahl der Einheiten eines bestimmten Stapels; GetFoundItems enthält distinct serial. In diesem Beispiel wird keine Übertragung durchgeführt.

### Suchen Sie im Rucksack nur nach einem Artikel der gewünschten Farbe

```vb
SUB Main()
    UO.ClearFindList("colored")
    # Ersetzen Sie type und hue durch die Werte Ihres Artikels.
    UO.AddFindList("colored", 0x0EED, 0x0044)
    VAR first = UO.FindList("colored", "backpack")
    IF first <> "" THEN
        UO.AddObject("colored_item", first)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0044 Filter hue; das ist nicht serial. backpack sucht nach dem direkten Inhalt des Rucksacks. AddObject speichert das ausgewählte Objekt unter einem Namen in diesem runtime.

### Körpertypen und mehrere Werte notoriety

```vb
SUB Main()
    UO.ClearFindList("watch")
    UO.AddFindList("watch", 0x0190)
    UO.AddFindList("watch", 0x0191)
    # TRUE: Abstand ist wichtiger als die Reihenfolge von zwei body.
    VAR nearby = UO.FindList("watch", ground, 12, "5|6", TRUE, 10)
    IF nearby <> "" THEN
        UO.AddObject("watched_mobile", nearby)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- In jedem Eintrag bedeutet das fehlende color ein beliebiges hue. Die Zeile "5|6" erlaubt zwei Codes notoriety; Dieser Filter schließt den üblichen Item aus. Die Suche greift Follow nicht an und startet es auch nicht.

---

[ru](API-UO-AddFindList) · [en](API-UO-AddFindList-en) · [uk](API-UO-AddFindList-uk) · [de](API-UO-AddFindList-de) · [fr](API-UO-AddFindList-fr) · [it](API-UO-AddFindList-it) · [es](API-UO-AddFindList-es) · [zh-tw](API-UO-AddFindList-zh-tw) · [ja](API-UO-AddFindList-ja) · [ko](API-UO-AddFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
