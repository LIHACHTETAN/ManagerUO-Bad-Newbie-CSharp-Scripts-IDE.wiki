# UO.Journal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Text der Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Line* aus.

## Genaue Syntax

```text
UO.Journal(StringIndex:Any) -> Any
UO.Journal(index:Integer) -> String
```

## Parameter

- `index` — Obligatorisch Integer ist der aktuelle Index: 0 bedeutet die neueste Zeile, 1 bedeutet die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante der Vorlage und kein positives Ergebnis von InJournal.
- `StringIndex` — Obligatorisch Integer ist der aktuelle Index: 0 bedeutet die neueste Zeile, 1 bedeutet die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante der Vorlage und kein positives Ergebnis von InJournal.

## Rückgabewert

String – Text der Zeile oder eine leere Zeile, wenn der Index falsch ist/das Journal leer ist. Eine bestehende Zeile kann auch leeren Text enthalten: Nach dem Lesen von LineIndex >= 0 wird bestätigt, dass der Eintrag ausgewählt wurde. Es ist nicht die Anzahl der Zeilen.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Direktes Lesen setzt ID-Alternativen zurück; GetFoundedTextID/FoundedParamId ergibt danach 0. Journal selbst berechnet LineCount nicht neu.
- Primäre Verzeichnisse: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. GetJournalText

Liest den Text einer Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Line* aus.

Eingetragene Formulare:
```text
UO.Journal(index:Integer) -> String
UO.Journal(StringIndex:Any) -> Any
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetJournalText`.

#### 2. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Direktes Lesen setzt ID-Alternativen zurück; GetFoundedTextID/FoundedParamId ergibt danach 0. Journal selbst berechnet LineCount nicht neu.

Getestetes Fragment C#:
```csharp
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

String – Text der Zeile oder eine leere Zeile, wenn der Index falsch ist/das Journal leer ist. Eine bestehende Zeile kann auch leeren Text enthalten: Nach dem Lesen von LineIndex >= 0 wird bestätigt, dass der Eintrag ausgewählt wurde. Es ist nicht die Anzahl der Zeilen.


## Beispiele

### Die letzte Zeile und ihr Autor

```vb
# Die letzte Zeile und ihr Autor
#
# Liest den Text der Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Line* aus.
#
# String – Text der Zeile oder eine leere Zeile, wenn der Index falsch ist/das Journal leer ist. Das Vorhandene
# Zeile kann der Text auch leer sein: Nach dem Lesen von LineIndex >= 0 wird bestätigt, dass der Eintrag erfolgt ist
# ausgewählt. Es ist nicht die Anzahl der Zeilen.

SUB Main()
    # 0 ist die neueste Linie. Zuerst werden Text und Autor gelesen, dann wird das Ergebnis angezeigt.
    # Print kann eine Nachricht hinzufügen; Die gespeicherten Einträge text/author beziehen sich auf den zuvor ausgewählten Eintrag.

    VAR text = UO.Journal(0)
    VAR author = UO.LineName()
    UO.Print(author + ': ' + text)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 ist die neueste Linie. Zuerst werden Text und Autor gelesen, dann wird das Ergebnis angezeigt.
- Print kann eine Nachricht hinzufügen; Die gespeicherten Einträge text/author beziehen sich auf den zuvor ausgewählten Eintrag.

### Vorherige Zeile, falls vorhanden

```vb
# Vorherige Zeile, falls vorhanden
#
# Liest den Text der Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Line* aus.
#
# String – Text der Zeile oder eine leere Zeile, wenn der Index falsch ist/das Journal leer ist. Das Vorhandene
# Zeile kann der Text auch leer sein: Nach dem Lesen von LineIndex >= 0 wird bestätigt, dass der Eintrag erfolgt ist
# ausgewählt. Es ist nicht die Anzahl der Zeilen.

SUB Main()
    # 1 ist der vorherige Eintrag, HighJournal ist der maximal verfügbare Index.
    # Das Protokoll kann sich zwischen Anrufen ändern. Für bereits gefundene Zeilendaten verwenden
    # GetFoundedText.

    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.Journal(1)
        UO.Print(text)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1 ist der vorherige Eintrag, HighJournal ist der maximal verfügbare Index.
- Das Protokoll kann sich zwischen Anrufen ändern. Für bereits gefundene Zeilendaten verwenden Sie GetFoundedText.

### Unterscheiden Sie zwischen leerem Text und keiner Zeile

```vb
# Unterscheiden Sie zwischen leerem Text und keiner Zeile
#
# Liest den Text der Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Line* aus.
#
# String – Text der Zeile oder eine leere Zeile, wenn der Index falsch ist/das Journal leer ist. Das Vorhandene
# Zeile kann der Text auch leer sein: Nach dem Lesen von LineIndex >= 0 wird bestätigt, dass der Eintrag erfolgt ist
# ausgewählt. Es ist nicht die Anzahl der Zeilen.

SUB Main()
    # LineIndex=-1 bedeutet, dass der ausgewählte Eintrag fehlt/gelöscht ist. Len(text)=0 allein tut dies nicht
    # bedeutet.
    # Speichern Sie das Testergebnis, bis die Diagnoseausgabe zum Protokoll hinzugefügt wird.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    IF index < 0 THEN
        UO.Print('No record')
    ELSE
        UO.Print('Text length: ' + STR(Len(text)))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- LineIndex=-1 bedeutet, dass der ausgewählte Eintrag fehlt/gelöscht ist. Len(text)=0 allein bedeutet dies nicht.
- Speichern Sie das Testergebnis, bis die Diagnoseausgabe zum Protokoll hinzugefügt wird.

---

[ru](API-UO-Journal) · [en](API-UO-Journal-en) · [uk](API-UO-Journal-uk) · [de](API-UO-Journal-de) · [fr](API-UO-Journal-fr) · [it](API-UO-Journal-it) · [es](API-UO-Journal-es) · [zh-tw](API-UO-Journal-zh-tw) · [ja](API-UO-Journal-ja) · [ko](API-UO-Journal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
