# UO.DeleteJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.

## Genaue Syntax

```text
UO.DeleteJournal() -> Unit
UO.DeleteJournal(text:Any) -> Unit
```

## Parameter

- `text` — Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage. Optional nur für DeleteJournal: Bei der Übertragung werden übereinstimmende Zeichenfolgen ohne Berücksichtigung der Groß- und Kleinschreibung gelöscht. Ohne Argument wird der gesamte Puffer gelöscht.

## Rückgabewert

Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

## Verhalten

- Der gemeinsame Puffer steht allen Skripten zur Verfügung: Gelöschte Zeilen sind nicht mehr vorhanden. Snapshots, die zuvor von anderen Skripten gespeichert wurden, bleiben möglicherweise erhalten, ihr Index wird jedoch zu -1.
- Ohne Textfilter wird der gesamte Puffer Classic UO gelöscht, einschließlich System. Die lokale Protokolldatei und die Servermeldungen werden nicht gelöscht.
- Primärverzeichnis: 

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. DeleteJournal

Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll. Zu diesem Zeitpunkt werden `DeleteJournal` aufgerufen. Der gemeinsame Puffer steht allen Skripten zur Verfügung: Gelöschte Zeilen sind nicht mehr vorhanden. Snapshots, die zuvor von anderen Skripten gespeichert wurden, bleiben möglicherweise erhalten, ihr Index lautet jedoch -1. Ohne Textfilter wird der gesamte Puffer Classic UO gelöscht, einschließlich System. Die lokale Protokolldatei und die Servermeldungen werden nicht gelöscht. Primärverzeichnis: 

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `DeleteJournal`.

#### 2. DeleteJournal

Die `DeleteJournal`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `DeleteJournal`.

#### 3. DeleteJournal

Die `DeleteJournal`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `DeleteJournal` aufgerufen.

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `DeleteJournal`.

#### 4. DeleteJournal

Die `DeleteJournal`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void DeleteJournal() => Invoke(() =>
        {
            JournalManager.Entries.Clear();
            _journalLine = 0;
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `DeleteJournal`.

#### 5. DeleteJournal

Die `DeleteJournal`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void DeleteJournal(string text) => Invoke(() =>
        {
            string[] patterns = SplitPatterns(text);
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (Matches(JournalManager.Entries[i].Text, patterns))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `DeleteJournal`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.


## Beispiele

### Ausgewählten Protokollbereich löschen

```vb
# Ausgewählten Protokollbereich löschen
#
# Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.
#
# Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der
# Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

SUB Main()
    # Es gibt keine Argumente. Alle Zeilen des Shared Buffers werden gelöscht.
    # Der letzte Suchzähler wird zu 0; Print fügt nach dem Löschen möglicherweise eine neue Zeile
    # hinzu.

    # Es gibt keine Argumente. Alle Zeilen des Shared Buffers werden gelöscht.
    UO.DeleteJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente. Alle Zeilen des Shared Buffers werden gelöscht.
- Der letzte Suchzähler wird zu 0; Print fügt nach dem Löschen möglicherweise eine neue Zeile hinzu.

### Klar vor dem Warten

```vb
# Klar vor dem Warten
#
# Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.
#
# Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der
# Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

SUB Main()
    # Das Löschen erfolgt, bevor der Zeitstempel gespeichert wird. 1000 – begrenzte Wartezeit in
    # Millisekunden.
    # Um alte Nachrichten auszuschließen, reicht in der Regel ein Zeitstempel aus; Die Bereinigung
    # betrifft auch andere Skripte.

    # Das Löschen erfolgt, bevor der Zeitstempel gespeichert wird. 1000 – begrenzte Wartezeit in Millisekunden.
    UO.DeleteJournal()
    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'notice', 1000)
    UO.Print(STR(found))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Löschen erfolgt, bevor der Zeitstempel gespeichert wird. 1000 – begrenzte Wartezeit in Millisekunden.
- Um alte Nachrichten auszuschließen, reicht in der Regel ein Zeitstempel aus; Die Bereinigung betrifft auch andere Skripte.

### Aktivieren Sie „Ausgewählten Eintrag zurücksetzen“.

```vb
# Aktivieren Sie „Ausgewählten Eintrag zurücksetzen“.
#
# Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.
#
# Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der
# Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

SUB Main()
    # Nach dem Löschen durch das aktuelle Skript index=-1, auch wenn nur ein Teil des Puffers
    # gelöscht wurde.
    # Die Variable text speichert die zuvor gelesene Kopie und GetFoundedText ist bereits gelöscht.

    # Nach dem Löschen durch das aktuelle Skript index=-1, auch wenn nur ein Teil des Puffers gelöscht wurde.
    VAR text = UO.Journal(0)
    UO.DeleteJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nach dem Löschen durch das aktuelle Skript index=-1, auch wenn nur ein Teil des Puffers gelöscht wurde.
- Die Variable text speichert die zuvor gelesene Kopie und GetFoundedText ist bereits gelöscht.

### Nur passenden Text entfernen

```vb
# Nur passenden Text entfernen
#
# Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.
#
# Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der
# Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

SUB Main()
    # text enthält zwei Teilzeichenfolgen. Zeilen von jedem von ihnen werden ohne Berücksichtigung
    # der Groß- und Kleinschreibung gelöscht; Die restlichen Nachrichten bleiben bestehen.
    # found=0, wenn nach dem Löschen keine neuen passenden Nachrichten vorhanden sind. Das leere
    # Muster in dieser Implementierung stimmt mit allen Zeichenfolgen überein.

    # text enthält zwei Teilzeichenfolgen. Zeilen von jedem von ihnen werden ohne Berücksichtigung der Groß- und Kleinschreibung gelöscht; Die restlichen Nachrichten bleiben bestehen.
    UO.DeleteJournal('notice|warning')
    VAR found = UO.InJournal('notice|warning', -1)
    UO.Print(STR(found))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- text enthält zwei Teilzeichenfolgen. Zeilen von jedem von ihnen werden ohne Berücksichtigung der Groß- und Kleinschreibung gelöscht; Die restlichen Nachrichten bleiben bestehen.
- found=0, wenn nach dem Löschen keine neuen passenden Nachrichten vorhanden sind. Das leere Muster in dieser Implementierung stimmt mit allen Zeichenfolgen überein.

---

[ru](API-UO-DeleteJournal) · [en](API-UO-DeleteJournal-en) · [uk](API-UO-DeleteJournal-uk) · [de](API-UO-DeleteJournal-de) · [fr](API-UO-DeleteJournal-fr) · [it](API-UO-DeleteJournal-it) · [es](API-UO-DeleteJournal-es) · [zh-tw](API-UO-DeleteJournal-zh-tw) · [ja](API-UO-DeleteJournal-ja) · [ko](API-UO-DeleteJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
