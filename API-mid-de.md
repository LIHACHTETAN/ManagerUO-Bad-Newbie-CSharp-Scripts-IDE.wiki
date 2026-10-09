# mid

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entnimmt Textteile wie Einstellungswerte oder Datensatzfelder. Die zwei Formen dieser Engine verwenden unterschiedliche Indexbasen.

## Genaue Syntax

```text
mid(str:String, start:Integer, length:Integer) -> String
mid(value:String, start:Integer) -> String
```

## Parameter

- `value` — Eingabetext, etwa eine Einstellung oder bereits gelesene Journalzeile. Das Journal wird nicht selbst gelesen.
- `str` — Eingabetext, etwa eine Einstellung oder bereits gelesene Journalzeile. Das Journal wird nicht selbst gelesen.
- `start` — Mid(value,start) verwendet Positionen ab 1, start <= 1 bedeutet Anfang. Mid(str,start,length) verwendet Indizes ab 0, negatives start ergibt "". Beim Weglassen des dritten Arguments Index anpassen.
- `length` — Nur drei Argumente: maximale UTF-16-Einheiten. length <= 0 ergibt ""; zu große Länge wird auf den Rest begrenzt. Zwei Argumente nehmen den gesamten Rest.

## Rückgabewert

String: gewählter Text oder "" hinter dem Ende. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Für Position p aus InStr: Treffer einschließen mit Mid(text,p) oder Mid(text,p-1,length); danach mit Mid(text,p+1) oder Mid(text,p,length).

## Verhalten

- Lokale Textverarbeitung ohne Pakete oder Spielaktionen; die Eingabe bleibt unverändert. Positionen und Längen zählen UTF-16-Einheiten: ein Emoji kann zwei belegen, keine UTF-8-Bytes oder sichtbaren Zeichen. Exakte, groß-/kleinschreibungssensitive Suche ohne zusätzliche Vergleichs- oder Regex-Argumente.
- [InStr](API-InStr-de) · [InStrRev](API-InStrRev-de) · [mid](API-mid-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Lokale Textverarbeitung ohne Pakete oder Spielaktionen; die Eingabe bleibt unverändert. Positionen und Längen zählen UTF-16-Einheiten: ein Emoji kann zwei belegen, keine UTF-8-Bytes oder sichtbaren Zeichen. Exakte, groß-/kleinschreibungssensitive Suche ohne zusätzliche Vergleichs- oder Regex-Argumente.

#### 1. BasicMid

Eingabetext, etwa eine Einstellung oder bereits gelesene Journalzeile. Das Journal wird nicht selbst gelesen. Mid(value,start) verwendet Positionen ab 1, start <= 1 bedeutet Anfang. Mid(str,start,length) verwendet Indizes ab 0, negatives start ergibt "". Beim Weglassen des dritten Arguments Index anpassen.

String: gewählter Text oder "" hinter dem Ende. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Für Position p aus InStr: Treffer einschließen mit Mid(text,p) oder Mid(text,p-1,length); danach mit Mid(text,p+1) oder Mid(text,p,length).

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicMid`.

#### 2. Mid

Mid(value,start) verwendet Positionen ab 1, start <= 1 bedeutet Anfang. Mid(str,start,length) verwendet Indizes ab 0, negatives start ergibt "". Beim Weglassen des dritten Arguments Index anpassen. Nur drei Argumente: maximale UTF-16-Einheiten. length <= 0 ergibt ""; zu große Länge wird auf den Rest begrenzt. Zwei Argumente nehmen den gesamten Rest.

String: gewählter Text oder "" hinter dem Ende. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Für Position p aus InStr: Treffer einschließen mit Mid(text,p) oder Mid(text,p-1,length); danach mit Mid(text,p+1) oder Mid(text,p,length).

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; Funktion `Mid`.




## Beispiele

### mid — 1

```vb
# mid — 1
#
# Entnimmt Textteile wie Einstellungswerte oder Datensatzfelder. Die zwei Formen dieser Engine
# verwenden unterschiedliche Indexbasen.
#
# String: gewählter Text oder "" hinter dem Ende. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Für
# Position p aus InStr: Treffer einschließen mit Mid(text,p) oder Mid(text,p-1,length); danach
# mit Mid(text,p+1) oder Mid(text,p,length).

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

### mid — 2

```vb
# mid — 2
#
# Entnimmt Textteile wie Einstellungswerte oder Datensatzfelder. Die zwei Formen dieser Engine
# verwenden unterschiedliche Indexbasen.
#
# String: gewählter Text oder "" hinter dem Ende. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Für
# Position p aus InStr: Treffer einschließen mit Mid(text,p) oder Mid(text,p-1,length); danach
# mit Mid(text,p+1) oder Mid(text,p,length).

SUB Main()
    # ReadField erhält "qty=50;next". = bei 4, nächstes ; bei 7. Mid mit drei Argumenten beginnt bei
    # Nullindex p=4 nach =, Länge 7-4-1=2: "50". Keine Zahlenumwandlung. Fehlende Trenner oder
    # leerer Name ergeben "".

    RETURN ReadField("qty=50;next")
END SUB

SUB ReadField(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    VAR finish = InStr(p + 1, text, ";")
    IF finish = 0 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p, finish - p - 1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ReadField erhält "qty=50;next". = bei 4, nächstes ; bei 7. Mid mit drei Argumenten beginnt bei Nullindex p=4 nach =, Länge 7-4-1=2: "50". Keine Zahlenumwandlung. Fehlende Trenner oder leerer Name ergeben "".

### mid — 3

```vb
# mid — 3
#
# Entnimmt Textteile wie Einstellungswerte oder Datensatzfelder. Die zwei Formen dieser Engine
# verwenden unterschiedliche Indexbasen.
#
# String: gewählter Text oder "" hinter dem Ende. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Für
# Position p aus InStr: Treffer einschließen mit Mid(text,p) oder Mid(text,p-1,length); danach
# mit Mid(text,p+1) oder Mid(text,p,length).

SUB Main()
    # UnpackPoint erhält den neunstelligen Datensatz "144516900". Nullindizes 0,4,8 und Längen 4,4,1
    # wählen X,Y,Z: "1445,1690,0". Falsche Länge ergibt "". Beispielformat mit einer vorzeichenlosen
    # Z-Ziffer, kein allgemeines UO-Koordinatenformat und keine Zahlenprüfung.

    RETURN UnpackPoint("144516900")
END SUB

SUB UnpackPoint(record)
    IF Len(record) <> 9 THEN
        RETURN ""
    END IF
    VAR x = Mid(record, 0, 4)
    VAR y = Mid(record, 4, 4)
    VAR z = Mid(record, 8, 1)
    RETURN x + "," + y + "," + z
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- UnpackPoint erhält den neunstelligen Datensatz "144516900". Nullindizes 0,4,8 und Längen 4,4,1 wählen X,Y,Z: "1445,1690,0". Falsche Länge ergibt "". Beispielformat mit einer vorzeichenlosen Z-Ziffer, kein allgemeines UO-Koordinatenformat und keine Zahlenprüfung.

---

[ru](API-mid) · [en](API-mid-en) · [uk](API-mid-uk) · [de](API-mid-de) · [fr](API-mid-fr) · [it](API-mid-it) · [es](API-mid-es) · [zh-tw](API-mid-zh-tw) · [ja](API-mid-ja) · [ko](API-mid-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
