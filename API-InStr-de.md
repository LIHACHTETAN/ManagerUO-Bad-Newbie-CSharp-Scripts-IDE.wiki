# InStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Findet das erste Vorkommen von Text, etwa den Trenner zwischen Einstellungsname und Wert oder ein Wort in einer bereits gelesenen Meldung.

## Genaue Syntax

```text
InStr(start:Integer, value:String, search:String) -> Integer
InStr(value:String, search:String) -> Integer
```

## Parameter

- `value` — Eingabetext, etwa eine Einstellung oder bereits gelesene Journalzeile. Das Journal wird nicht selbst gelesen.
- `search` — Gesuchte Teilzeichenfolge, auch "". Für Suche ohne Groß-/Kleinschreibung zuvor LCase auf beide Texte anwenden; kein eigener Suchmodus.
- `start` — Optionales erstes Argument InStr(start,value,search), inklusive Position ab 1. Ohne Angabe oder bei start <= 1 wird am Anfang gesucht. start > Len(value)+1 ergibt 0.

## Rückgabewert

Integer: erste Trefferposition ab 1, sonst 0. Leerer Suchtext trifft an der gewählten Position, auch Len(value)+1. Position, kein Boolean: 5 ist nicht True (1). result > 0 prüfen.

## Verhalten

- Lokale Textverarbeitung ohne Pakete oder Spielaktionen; die Eingabe bleibt unverändert. Positionen und Längen zählen UTF-16-Einheiten: ein Emoji kann zwei belegen, keine UTF-8-Bytes oder sichtbaren Zeichen. Exakte, groß-/kleinschreibungssensitive Suche ohne zusätzliche Vergleichs- oder Regex-Argumente.
- [InStr](API-InStr-de) · [InStrRev](API-InStrRev-de) · [mid](API-mid-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Lokale Textverarbeitung ohne Pakete oder Spielaktionen; die Eingabe bleibt unverändert. Positionen und Längen zählen UTF-16-Einheiten: ein Emoji kann zwei belegen, keine UTF-8-Bytes oder sichtbaren Zeichen. Exakte, groß-/kleinschreibungssensitive Suche ohne zusätzliche Vergleichs- oder Regex-Argumente.

#### 1. BasicInStr

Eingabetext, etwa eine Einstellung oder bereits gelesene Journalzeile. Das Journal wird nicht selbst gelesen. Gesuchte Teilzeichenfolge, auch "". Für Suche ohne Groß-/Kleinschreibung zuvor LCase auf beide Texte anwenden; kein eigener Suchmodus. Optionales erstes Argument InStr(start,value,search), inklusive Position ab 1. Ohne Angabe oder bei start <= 1 wird am Anfang gesucht. start > Len(value)+1 ergibt 0.

Integer: erste Trefferposition ab 1, sonst 0. Leerer Suchtext trifft an der gewählten Position, auch Len(value)+1. Position, kein Boolean: 5 ist nicht True (1). result > 0 prüfen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicInStr`.




## Beispiele

### InStr — 1

```vb
# InStr — 1
#
# Findet das erste Vorkommen von Text, etwa den Trenner zwischen Einstellungsname und Wert oder
# ein Wort in einer bereits gelesenen Meldung.
#
# Integer: erste Trefferposition ab 1, sonst 0. Leerer Suchtext trifft an der gewählten
# Position, auch Len(value)+1. Position, kein Boolean: 5 ist nicht True (1). result > 0 prüfen.

SUB Main()
    # ReadSetting erhält "loot=gold". InStr findet = bei 5; p < 2 verwirft fehlendes = oder leeren
    # Namen. Mid(text,p+1) nimmt ab Position 6 und liefert gold. Leerer Wert erlaubt; keine
    # Einstellung wird gespeichert.

    RETURN ReadSetting("loot=gold")
END SUB

SUB ReadSetting(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p + 1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ReadSetting erhält "loot=gold". InStr findet = bei 5; p < 2 verwirft fehlendes = oder leeren Namen. Mid(text,p+1) nimmt ab Position 6 und liefert gold. Leerer Wert erlaubt; keine Einstellung wird gespeichert.

### InStr — 2

```vb
# InStr — 2
#
# Findet das erste Vorkommen von Text, etwa den Trenner zwischen Einstellungsname und Wert oder
# ein Wort in einer bereits gelesenen Meldung.
#
# Integer: erste Trefferposition ab 1, sonst 0. Leerer Suchtext trifft an der gewählten
# Position, auch Len(value)+1. Position, kein Boolean: 5 ist nicht True (1). result > 0 prüfen.

SUB Main()
    # CountMatches erhält text="aaaa", needle="aa" und liefert 2 nicht überlappende Treffer.
    # Nächster Start: p + Len(needle). Leeres needle ergibt 0 gegen Endlosschleifen, fehlende
    # Treffer ebenfalls 0.

    RETURN CountMatches("aaaa", "aa")
END SUB

SUB CountMatches(text, needle)
    IF Len(needle) = 0 THEN
        RETURN 0
    END IF
    VAR start = 1
    VAR count = 0
    WHILE start <= Len(text)
        VAR p = InStr(start, text, needle)
        IF p = 0 THEN
            RETURN count
        END IF
        count = count + 1
        start = p + Len(needle)
    WEND
    RETURN count
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- CountMatches erhält text="aaaa", needle="aa" und liefert 2 nicht überlappende Treffer. Nächster Start: p + Len(needle). Leeres needle ergibt 0 gegen Endlosschleifen, fehlende Treffer ebenfalls 0.

### InStr — 3

```vb
# InStr — 3
#
# Findet das erste Vorkommen von Text, etwa den Trenner zwischen Einstellungsname und Wert oder
# ein Wort in einer bereits gelesenen Meldung.
#
# Integer: erste Trefferposition ab 1, sonst 0. Leerer Suchtext trifft an der gewählten
# Position, auch Len(value)+1. Position, kein Boolean: 5 ist nicht True (1). result > 0 prüfen.

SUB Main()
    # MentionsBackpack erhält bereits gelesenen Text "You put logs in your backpack.". Nach LCase
    # ergibt backpack an Position > 0 den Helferwert 1. Keine Bestätigung einer Bewegung: auch
    # negative Meldungen mit diesem Wort treffen. Für andere Sprachen Suchwort ändern.

    RETURN MentionsBackpack("You put logs in your backpack.")
END SUB

SUB MentionsBackpack(text)
    RETURN InStr(LCase(text), "backpack") > 0
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- MentionsBackpack erhält bereits gelesenen Text "You put logs in your backpack.". Nach LCase ergibt backpack an Position > 0 den Helferwert 1. Keine Bestätigung einer Bewegung: auch negative Meldungen mit diesem Wort treffen. Für andere Sprachen Suchwort ändern.

---

[ru](API-InStr) · [en](API-InStr-en) · [uk](API-InStr-uk) · [de](API-InStr-de) · [fr](API-InStr-fr) · [it](API-InStr-it) · [es](API-InStr-es) · [zh-tw](API-InStr-zh-tw) · [ja](API-InStr-ja) · [ko](API-InStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
