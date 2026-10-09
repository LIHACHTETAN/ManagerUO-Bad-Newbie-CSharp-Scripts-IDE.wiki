# UO.ClearFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt die Definitionen eines benannten Suchsatzes oder aller AddFindList-Sätze des aktuellen runtime. Wird vor der Neukonfiguration von Filtern verwendet, um eine Anhäufung von Regeln zu verhindern.

## Genaue Syntax

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```

## Parameter

- `list` — Der Name des Regelsatzes, zum Beispiel "loot". Übergeben Sie die Zeichenfolge ohne |: Dieses Zeichen wird als Trennzeichen innerhalb des Datensatzes verwendet. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist kein serial-Container oder ein Array gefundener Elemente. Wenn das Argument fehlt, werden ALLE AddFindList-Definitionen in diesem runtime entfernt.

## Rückgabewert

Unit: Kein Rückgabewert. Weisen Sie den Aufruf keiner Variablen zu und testen Sie ihn nicht gegen TRUE/1. Der Status der Definitionen kann durch UO.InfoFindList() abgeleitet werden; die Suche selbst wird separat über UO.FindList() gestartet.

## Verhalten

- Die Definitionen liegen im angegebenen Skriptzustand runtime vor. Unabhängig davon verfügt runtime über ein eigenes Set. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Set erneut bereitzustellen, rufen Sie zunächst ClearFindList("name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als "3821" gespeichert, die Zeichenfolge "0x0EED" wird als "0x0EED" gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht genau den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.
- Ein nicht vorhandener Name ist sicher: Es wird nichts gelöscht. Der Befehl entfernt keine Spielgegenstände, löscht Ignore nicht und bricht die Bewegung nicht ab.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. RegisterLegacyManualAliases

Registriert den Namen und die gültige Anzahl von Argumenten.

Alle Formen dieses Befehls geben Unit zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

Ohne Argumente wird Clear der gesamten Gruppe ausgeführt; mit list löscht Zeilen mit einem passenden ersten Feld.

Funktioniert mit der AddFindList-Gruppe im state.LegacyLists des aktuellen runtime; sendet keine Spielpakete.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Die folgenden Beispiele zeigen die tatsächliche Verwendung der Definitionen. Interne Namen C# werden nicht von BASIC aufgerufen.


## Beispiele

### Einen Satz neu konfigurieren

```vb
SUB BuildLoot()
    # Das Löschen nur unseres Sets verhindert Duplikate bei einem erneuten Aufruf.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # Beim zweiten Aufruf werden dieselben Regeln ersetzt, anstatt zwei weitere hinzuzufügen.
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Innerhalb von BuildLoot wird nur loot gelöscht. Andere benannte Sätze dieses Skripts bleiben erhalten.

### Saisonales Set ersetzen, Ersatz aufbewahren

```vb
SUB Main()
    UO.AddFindList("reserve", 0x0EED)
    UO.AddFindList("season", 0x0F7A)
    # Der Name wird ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. reserve wird gespeichert.
    UO.ClearFindList("SEASON")
    UO.AddFindList("season", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das SEASON-Register ist nicht wichtig. reserve bleibt bestehen; Im season gibt es jetzt nur noch den neuen type/hue. Nach der Bereinigung wird zunächst der Datensatz hinzugefügt, dann ist die Suche nach Namen möglich.

### Vollständiger Reset vor dem neuen Skriptmodus

```vb
SUB Main()
    UO.AddFindList("old_loot", 0x0EED)
    UO.AddFindList("old_watch", 0x0190)
    UO.AddFindList("old_watch", 0x0191)
    # Kein Argument: absichtliches Entfernen beider Sätze.
    UO.ClearFindList()
    UO.AddFindList("current", 0x0F7A, -1)
    VAR found = UO.FindList("current", "backpack")
    IF found <> "" THEN
        UO.AddObject("current_supply", found)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ClearFindList() wirkt sich auf alle Definitionen des aktuellen runtime aus, daher ist eine selbstbenennende Form normalerweise besser für eine Bibliotheksprozedur.

---

[ru](API-UO-ClearFindList) · [en](API-UO-ClearFindList-en) · [uk](API-UO-ClearFindList-uk) · [de](API-UO-ClearFindList-de) · [fr](API-UO-ClearFindList-fr) · [it](API-UO-ClearFindList-it) · [es](API-UO-ClearFindList-es) · [zh-tw](API-UO-ClearFindList-zh-tw) · [ja](API-UO-ClearFindList-ja) · [ko](API-UO-ClearFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
