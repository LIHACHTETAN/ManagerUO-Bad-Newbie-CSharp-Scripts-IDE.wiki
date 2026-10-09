# UO.GetJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Text der Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Line* aus.

## Genaue Syntax

```text
UO.GetJournal(index:Integer) -> String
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

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetJournalText

Liest den Text der Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Line* aus. Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück. Direktes Lesen setzt ID-Alternativen zurück; GetFoundedTextID/FoundedParamId ergibt danach 0. Journal selbst berechnet LineCount nicht neu. Primäre Verzeichnisse: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetJournalText`.

Ergebnis des externen Befehls: String – Text der Zeile, oder eine leere Zeile, wenn der Index falsch ist / leeres Protokoll. Eine bestehende Zeile kann auch leeren Text enthalten: Nach dem Lesen von LineIndex >= 0 wird bestätigt, dass der Eintrag ausgewählt wurde. Es ist nicht die Anzahl der Zeilen.


## Beispiele

### Die letzte Zeile und ihr Autor

```vb
# Die letzte Zeile und ihr Autor
#
# Liest den Text der Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Line*
# aus.
#
# String – Text der Zeile oder eine leere Zeile, wenn der Index falsch ist/das Journal leer ist.
# Eine bestehende Zeile kann auch leeren Text enthalten: Nach dem Lesen von LineIndex >= 0 wird
# bestätigt, dass der Eintrag ausgewählt wurde. Es ist nicht die Anzahl der Zeilen.

SUB Main()
    # 0 ist die neueste Linie. Zuerst werden Text und Autor gelesen, dann wird das Ergebnis
    # angezeigt.
    # Print kann eine Nachricht hinzufügen; Die gespeicherten Einträge text/author beziehen sich auf
    # den zuvor ausgewählten Eintrag.

    # 0 ist die neueste Linie. Zuerst werden Text und Autor gelesen, dann wird das Ergebnis angezeigt.
    VAR text = UO.GetJournal(0)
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
# Liest den Text der Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Line*
# aus.
#
# String – Text der Zeile oder eine leere Zeile, wenn der Index falsch ist/das Journal leer ist.
# Eine bestehende Zeile kann auch leeren Text enthalten: Nach dem Lesen von LineIndex >= 0 wird
# bestätigt, dass der Eintrag ausgewählt wurde. Es ist nicht die Anzahl der Zeilen.

SUB Main()
    # 1 ist der vorherige Eintrag, HighJournal ist der maximal verfügbare Index.
    # Das Protokoll kann sich zwischen Anrufen ändern. Für bereits gefundene Zeilendaten verwenden
    # Sie GetFoundedText.

    # 1 ist der vorherige Eintrag, HighJournal ist der maximal verfügbare Index.
    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.GetJournal(1)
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
# Liest den Text der Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Line*
# aus.
#
# String – Text der Zeile oder eine leere Zeile, wenn der Index falsch ist/das Journal leer ist.
# Eine bestehende Zeile kann auch leeren Text enthalten: Nach dem Lesen von LineIndex >= 0 wird
# bestätigt, dass der Eintrag ausgewählt wurde. Es ist nicht die Anzahl der Zeilen.

SUB Main()
    # LineIndex=-1 bedeutet, dass der ausgewählte Eintrag fehlt/gelöscht ist. Len(text)=0 allein
    # bedeutet dies nicht.
    # Speichern Sie das Testergebnis, bis die Diagnoseausgabe zum Protokoll hinzugefügt wird.

    # LineIndex=-1 bedeutet, dass der ausgewählte Eintrag fehlt/gelöscht ist. Len(text)=0 allein bedeutet dies nicht.
    VAR text = UO.GetJournal(0)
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

[ru](API-UO-GetJournal) · [en](API-UO-GetJournal-en) · [uk](API-UO-GetJournal-uk) · [de](API-UO-GetJournal-de) · [fr](API-UO-GetJournal-fr) · [it](API-UO-GetJournal-it) · [es](API-UO-GetJournal-es) · [zh-tw](API-UO-GetJournal-zh-tw) · [ja](API-UO-GetJournal-ja) · [ko](API-UO-GetJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
