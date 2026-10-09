# UO.DeleteFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt alle Definitionen, die dem angegebenen Präfix list, list/type oder list/type/color entsprechen. Ermöglicht das Entfernen eines Elementtyps oder eines bestimmten hue, während die übrigen festgelegten Regeln beibehalten werden.

## Genaue Syntax

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```

## Parameter

- `list` — Der Name des Regelsatzes, zum Beispiel "loot". Übergeben Sie die Zeichenfolge ohne |: Dieses Zeichen wird als Trennzeichen innerhalb des Datensatzes verwendet. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist kein serial-Container oder ein Array gefundener Elemente.
- `type` — Der Graphic/type eines Artikels ist entweder body mobile und nicht sein serial. Normalerweise Integer 0..65535, einschließlich 0x0EED; -1 oder 0xFFFF bedeutet bei der Suche ein beliebiges type. Geben Sie einen Wert pro Eintrag an. Mehrere Typen werden durch separate Aufrufe hinzugefügt. Zum Löschen wird der Feldtext verglichen; Durch Überspringen werden alle Namenseinträge gelöscht.
- `color` — Hue eines Objekts/Körpers, nicht RGB. Integer 0..65535; 0 – normal hue 0, -1 oder 0xFFFF – beliebig. In AddFindList bedeutet das Weglassen von color, dass bei der Suche ein beliebiges hue vorhanden ist. Beim Löschen handelt es sich um ein Literalfeld, nicht um wildcard: -1 löscht nur Datensätze, bei denen -1 explizit gespeichert wurde. Durch das Überspringen von color werden alle list/type-Einträge gelöscht, unabhängig von hue.

## Rückgabewert

Unit: Kein Rückgabewert. Weisen Sie den Aufruf keiner Variablen zu und testen Sie ihn nicht gegen TRUE/1. Der Status der Definitionen kann durch UO.InfoFindList() abgeleitet werden; die Suche selbst wird separat über UO.FindList() gestartet.

## Verhalten

- Die Definitionen liegen im angegebenen Skriptzustand runtime vor. Unabhängig davon verfügt runtime über ein eigenes Set. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Set erneut bereitzustellen, rufen Sie zunächst ClearFindList("name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als "3821" gespeichert, die Zeichenfolge "0x0EED" wird als "0x0EED" gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht genau den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.
- DeleteFindList(list,type,-1) löscht den Zwei-Parameter-Datensatz AddFindList(list,type) nicht: Er hat kein drittes Feld. Alle übereinstimmenden Duplikate werden gelöscht. Eine nicht vorhandene Übereinstimmung ändert nichts.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteLegacyManualAlias

In der Verzweigung ruft deletefindlist RemoveAll für die Gruppe AddFindList auf.

Hat keinen Einfluss auf die letzten Suchergebnisse.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. LegacyListEntryMatches

Teilt einen gespeicherten Eintrag nach | und vergleicht so viele erste Felder, wie Argumente übergeben werden.

Zeichenfolgenvergleich ohne Berücksichtigung der Groß-/Kleinschreibung; Numerische Darstellungen sind nicht normalisiert.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LegacyListEntryMatches`.

Regeln werden gelöscht, nicht gefundene Objekte; Für den Umzug von Gegenständen ist ein gesonderter Anruf erforderlich.


## Beispiele

### Eliminieren Sie alle Farben desselben Typs

```vb
SUB Main()
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0EED, 0x0044)
    UO.AddFindList("loot", 0x0F7A)
    UO.DeleteFindList("loot", 0x0EED)
    # loot bleibt 0x0F7A; Die Suche nach Namen ist weiterhin gültig.
    VAR found = UO.FindList("loot", "backpack")
    IF found <> "" THEN
        UO.AddObject("remaining_supply", found)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zwei Argumente entfernen beide Goldeinträge: any hue und hue 0x0044.

### Entfernen Sie nur einen hue

```vb
SUB Main()
    UO.ClearFindList("colors")
    UO.AddFindList("colors", 0x0EED, 0)
    UO.AddFindList("colors", 0x0EED, 0x0044)
    # Wir löschen nur die Regel hue 0x0044 und lassen die Regel hue 0 übrig.
    UO.DeleteFindList("colors", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Drei Argumente: colors, graphic Gold, spezifisches hue. Nur hue 0 bleibt übrig. In anderen Sätzen wird z. B. graphic nicht gelöscht.

### Löschen Sie einen gesamten Satz und erstellen Sie einen Ersatz

```vb
SUB Main()
    UO.AddFindList("old", 0x0190)
    UO.AddFindList("old", 0x0191)
    UO.DeleteFindList("OLD")
    # Wir nennen FindList("old") nicht mehr: Dies ist bereits ein unbekannter Name.
    UO.AddFindList("new_watch", 0x0190, -1)
    UO.AddFindList("new_watch", 0x0191, -1)
    UO.InfoFindList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein Argument löscht alle old-Einträge. Wenn die Regeln durch die Zeile "0x0190" angegeben wurden, löschen Sie sie mit derselben Zeile oder löschen Sie den Satz nach Namen.

---

[ru](API-UO-DeleteFindList) · [en](API-UO-DeleteFindList-en) · [uk](API-UO-DeleteFindList-uk) · [de](API-UO-DeleteFindList-de) · [fr](API-UO-DeleteFindList-fr) · [it](API-UO-DeleteFindList-it) · [es](API-UO-DeleteFindList-es) · [zh-tw](API-UO-DeleteFindList-zh-tw) · [ja](API-UO-DeleteFindList-ja) · [ko](API-UO-DeleteFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
