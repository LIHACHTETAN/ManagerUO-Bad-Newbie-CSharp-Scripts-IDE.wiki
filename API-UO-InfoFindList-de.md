# UO.InfoFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt gespeicherte AddFindList-Definitionen in das lokale Protokoll des Clients aus. Nützlich zum Überprüfen von Name, Reihenfolge, type und hue nach dem Hinzufügen oder Entfernen von Regeln. Zeigt keine in der Welt gefundenen Objekte an.

## Genaue Syntax

```text
UO.InfoFindList() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit: Kein Rückgabewert. Weisen Sie den Aufruf keiner Variablen zu und testen Sie ihn nicht gegen TRUE/1. Der Status der Definitionen kann durch UO.InfoFindList() abgeleitet werden; die Suche selbst wird separat über UO.FindList() gestartet.

## Verhalten

- Akzeptiert keine Argumente; druckt alle Sätze des aktuellen runtime in einer Zeile.
- Der Eintrag list|type|color hat keine Farbe, wenn AddFindList mit zwei Argumenten aufgerufen wurde. " | " wird zwischen Datensätzen verwendet. Numerische Literale werden als Dezimaltext angezeigt; die Reihenfolge entspricht der Addition.
- Führt FindList nicht aus und ändert FindItem/FindCount nicht. Bei einem leeren Speicher wird eine leere Zeichenfolge an den Nachrichtenkanal übergeben. Dies ist keine explizite Meldung „Liste ist leer“.
- Die Definitionen liegen im angegebenen Skriptzustand runtime vor. Unabhängig davon verfügt runtime über ein eigenes Set. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Set erneut bereitzustellen, rufen Sie zunächst ClearFindList("name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als "3821" gespeichert, die Zeichenfolge "0x0EED" wird als "0x0EED" gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht genau den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteLegacyManualAlias

Verbindet die gespeicherten Zeilen der Gruppe AddFindList bis " | ".

Der empfangene Text wird an SystemMessage gesendet.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SystemMessage

Sendet Text über bridge.Print mit systemMessageColor.

FontColor wird von einem anderen Befehl verwendet, UO.UOAMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.

Verwenden Sie für die maschinelle Verarbeitung von Suchergebnissen die Textanalyse GetFoundItems anstelle der Textanalyse InfoFindList.


## Beispiele

### Überprüfen Sie die erstellten Regeln

```vb
SUB BuildLoot()
    # Das Löschen nur unseres Sets verhindert Duplikate bei einem erneuten Aufruf.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Stellen Sie dazu die Zeile loot|3821|-1 | ein loot|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. Dies ist type, nicht serial des gefundenen Artikels.

### Vergleichen Sie Definitionen vor und nach dem Entfernen

```vb
SUB Main()
    UO.ClearFindList("check")
    UO.AddFindList("check", 0x0EED, 0)
    UO.AddFindList("check", 0x0EED, 0x0044)
    UO.Print("Before:")
    # Hier werden Definitionen abgeleitet, auch wenn es solche auf der Welt nicht gibt.
    UO.InfoFindList()
    UO.DeleteFindList("check", 0x0EED, 0x0044)
    UO.Print("After:")
    UO.InfoFindList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Mit der Ausgabe Before/After können Sie die Entfernung nur einer Farbe sehen; Andere benannte Mengen werden ebenfalls angezeigt, sofern vorhanden.

### Unterscheiden Sie zwischen Regeln und der tatsächlichen Existenz von Dingen

```vb
SUB Main()
    UO.ClearFindList("stock")
    UO.AddFindList("stock", 0x0EED)
    # Zuerst eine Beschreibung der Regeln, dann eine separate Suche im Rucksack.
    UO.InfoFindList()
    VAR first = UO.FindList("stock", "backpack")
    IF first = "" THEN
        UO.Print("Rule exists, but no matching item is loaded")
    ELSE
        UO.Print("Objects: " + CStr(UO.FindCount()))
        UO.Print("Units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Vorhandensein der Linie stock|3821 bestätigt die Regel, nicht jedoch das Vorhandensein von Gold. Nach erfolgreicher Suche werden die Menge serial und die Summe der Einheiten ausgelesen.

---

[ru](API-UO-InfoFindList) · [en](API-UO-InfoFindList-en) · [uk](API-UO-InfoFindList-uk) · [de](API-UO-InfoFindList-de) · [fr](API-UO-InfoFindList-fr) · [it](API-UO-InfoFindList-it) · [es](API-UO-InfoFindList-es) · [zh-tw](API-UO-InfoFindList-zh-tw) · [ja](API-UO-InfoFindList-ja) · [ko](API-UO-InfoFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
