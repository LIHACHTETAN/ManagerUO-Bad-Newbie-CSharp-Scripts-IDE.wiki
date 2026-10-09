# InStrRev

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Findet das letzte Vorkommen von Text, etwa zum Abtrennen von Dateiname, Erweiterung oder letztem Teil einer Kategorie.

## Genaue Syntax

```text
InStrRev(value:String, search:String) -> Integer
```

## Parameter

- `value` — Eingabetext, etwa eine Einstellung oder bereits gelesene Journalzeile. Das Journal wird nicht selbst gelesen.
- `search` — Gesuchte Teilzeichenfolge, auch "". Für Suche ohne Groß-/Kleinschreibung zuvor LCase auf beide Texte anwenden; kein eigener Suchmodus.

## Rückgabewert

Integer: letzte Trefferposition ab 1, sonst 0. Leerer Suchtext ergibt Len(value)+1, auch 1 bei leerer Eingabe. Nur zwei Argumente, keine Startposition. Vorhandensein mit result > 0 prüfen, nicht mit Gleichheit zu True.

## Verhalten

- Lokale Textverarbeitung ohne Pakete oder Spielaktionen; die Eingabe bleibt unverändert. Positionen und Längen zählen UTF-16-Einheiten: ein Emoji kann zwei belegen, keine UTF-8-Bytes oder sichtbaren Zeichen. Exakte, groß-/kleinschreibungssensitive Suche ohne zusätzliche Vergleichs- oder Regex-Argumente.
- [InStr](API-InStr-de) · [InStrRev](API-InStrRev-de) · [mid](API-mid-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Lokale Textverarbeitung ohne Pakete oder Spielaktionen; die Eingabe bleibt unverändert. Positionen und Längen zählen UTF-16-Einheiten: ein Emoji kann zwei belegen, keine UTF-8-Bytes oder sichtbaren Zeichen. Exakte, groß-/kleinschreibungssensitive Suche ohne zusätzliche Vergleichs- oder Regex-Argumente.

#### 1. BasicInStrRev

Eingabetext, etwa eine Einstellung oder bereits gelesene Journalzeile. Das Journal wird nicht selbst gelesen. Gesuchte Teilzeichenfolge, auch "". Für Suche ohne Groß-/Kleinschreibung zuvor LCase auf beide Texte anwenden; kein eigener Suchmodus.

Integer: letzte Trefferposition ab 1, sonst 0. Leerer Suchtext ergibt Len(value)+1, auch 1 bei leerer Eingabe. Nur zwei Argumente, keine Startposition. Vorhandensein mit result > 0 prüfen, nicht mit Gleichheit zu True.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicInStrRev`.




## Beispiele

### InStrRev — 1

```vb
# InStrRev — 1
#
# Findet das letzte Vorkommen von Text, etwa zum Abtrennen von Dateiname, Erweiterung oder
# letztem Teil einer Kategorie.
#
# Integer: letzte Trefferposition ab 1, sonst 0. Leerer Suchtext ergibt Len(value)+1, auch 1 bei
# leerer Eingabe. Nur zwei Argumente, keine Startposition. Vorhandensein mit result > 0 prüfen,
# nicht mit Gleichheit zu True.

SUB Main()
    # FileName erhält "Scripts/harvest.sc", vergleicht die letzten Positionen von / und Backslash
    # Chr(92) und nimmt den Text nach der späteren: harvest.sc. Ohne Trenner der ganze Text, mit
    # abschließendem Trenner "". Keine Dateiöffnung.

    RETURN FileName("Scripts/harvest.sc")
END SUB

SUB FileName(path)
    VAR p = InStrRev(path, "/")
    VAR other = InStrRev(path, Chr(92))
    IF other > p THEN
        p = other
    END IF
    RETURN Mid(path, p + 1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FileName erhält "Scripts/harvest.sc", vergleicht die letzten Positionen von / und Backslash Chr(92) und nimmt den Text nach der späteren: harvest.sc. Ohne Trenner der ganze Text, mit abschließendem Trenner "". Keine Dateiöffnung.

### InStrRev — 2

```vb
# InStrRev — 2
#
# Findet das letzte Vorkommen von Text, etwa zum Abtrennen von Dateiname, Erweiterung oder
# letztem Teil einer Kategorie.
#
# Integer: letzte Trefferposition ab 1, sonst 0. Leerer Suchtext ergibt Len(value)+1, auch 1 bei
# leerer Eingabe. Nur zwei Argumente, keine Startposition. Vorhandensein mit result > 0 prüfen,
# nicht mit Gleichheit zu True.

SUB Main()
    # FileStem erhält nur "harvest.logs.sc", keinen Pfad. Die letzte Stelle mit Punkt trennt die
    # Erweiterung: harvest.logs. Ohne Punkt bleibt der Name; ein alleiniger Punkt am Namensanfang
    # ergibt einen leeren Stamm. Keine Umbenennung.

    RETURN FileStem("harvest.logs.sc")
END SUB

SUB FileStem(name)
    VAR p = InStrRev(name, ".")
    IF p = 0 THEN
        RETURN name
    END IF
    RETURN Left(name, p - 1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FileStem erhält nur "harvest.logs.sc", keinen Pfad. Die letzte Stelle mit Punkt trennt die Erweiterung: harvest.logs. Ohne Punkt bleibt der Name; ein alleiniger Punkt am Namensanfang ergibt einen leeren Stamm. Keine Umbenennung.

### InStrRev — 3

```vb
# InStrRev — 3
#
# Findet das letzte Vorkommen von Text, etwa zum Abtrennen von Dateiname, Erweiterung oder
# letztem Teil einer Kategorie.
#
# Integer: letzte Trefferposition ab 1, sonst 0. Leerer Suchtext ergibt Len(value)+1, auch 1 bei
# leerer Eingabe. Nur zwei Argumente, keine Startposition. Vorhandensein mit result > 0 prüfen,
# nicht mit Gleichheit zu True.

SUB Main()
    # ParentCategory erhält "craft/mining/logs". Letztes / bei 13; Left(text,p-1) liefert
    # craft/mining. Ohne / liefert der Helfer "". Keine Änderung an Gruppen.

    RETURN ParentCategory("craft/mining/logs")
END SUB

SUB ParentCategory(text)
    VAR p = InStrRev(text, "/")
    IF p = 0 THEN
        RETURN ""
    END IF
    RETURN Left(text, p - 1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ParentCategory erhält "craft/mining/logs". Letztes / bei 13; Left(text,p-1) liefert craft/mining. Ohne / liefert der Helfer "". Keine Änderung an Gruppen.

---

[ru](API-InStrRev) · [en](API-InStrRev-en) · [uk](API-InStrRev-uk) · [de](API-InStrRev-de) · [fr](API-InStrRev-fr) · [it](API-InStrRev-it) · [es](API-InStrRev-es) · [zh-tw](API-InStrRev-zh-tw) · [ja](API-InStrRev-ja) · [ko](API-InStrRev-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
