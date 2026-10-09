# UO.ClearSystemJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt Zeilen mit dem Autorennamen System.

## Genaue Syntax

```text
UO.ClearSystemJournal() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

## Verhalten

- Der gemeinsame Puffer steht allen Skripten zur Verfügung: Gelöschte Zeilen sind nicht mehr vorhanden. Snapshots, die zuvor von anderen Skripten gespeichert wurden, bleiben möglicherweise erhalten, ihr Index wird jedoch zu -1.
- System wird anhand des Namens des Autors erkannt, Groß- und Kleinschreibung wird nicht beachtet; Dies ist der allgemeine Protokollfilter ClassicUO.
- Primärverzeichnis: 

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Entfernt Zeilen mit dem Autorennamen System. Zu diesem Zeitpunkt werden `DeleteSystemJournal` aufgerufen. Der gemeinsame Puffer steht allen Skripten zur Verfügung: Gelöschte Zeilen sind nicht mehr vorhanden. Snapshots, die zuvor von anderen Skripten gespeichert wurden, bleiben möglicherweise erhalten, ihr Index lautet jedoch -1. System wird anhand des Namens des Autors erkannt, Groß- und Kleinschreibung wird nicht beachtet; Dies ist der allgemeine Protokollfilter ClassicUO. Primärverzeichnis: 

```csharp
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SelectJournalEntry

Die `SelectJournalEntry`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private void SelectJournalEntry(JournalEntrySnapshot entry)
        {
            selectedJournalEntry = entry;
            foundedTextIndex = entry?.Index ?? -1;
            foundedTextId = -1;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SelectJournalEntry`.

#### 3. DeleteSystemJournal

Die `DeleteSystemJournal`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void DeleteSystemJournal() => Invoke(() =>
        {
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `DeleteSystemJournal`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.


## Beispiele

### Ausgewählten Protokollbereich löschen

```vb
# Ausgewählten Protokollbereich löschen
#
# Entfernt Zeilen mit dem Autorennamen System.
#
# Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der
# Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

SUB Main()
    # Es gibt keine Argumente. Es werden nur die Zeilen System gelöscht.
    # Der letzte Suchzähler wird zu 0; Print fügt nach dem Löschen möglicherweise eine neue Zeile
    # hinzu.

    # Es gibt keine Argumente. Es werden nur die Zeilen System gelöscht.
    UO.ClearSystemJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente. Es werden nur die Zeilen System gelöscht.
- Der letzte Suchzähler wird zu 0; Print fügt nach dem Löschen möglicherweise eine neue Zeile hinzu.

### Klar vor dem Warten

```vb
# Klar vor dem Warten
#
# Entfernt Zeilen mit dem Autorennamen System.
#
# Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der
# Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

SUB Main()
    # Das Löschen erfolgt, bevor der Zeitstempel gespeichert wird. 1000 – begrenzte Wartezeit in
    # Millisekunden.
    # Um alte Nachrichten auszuschließen, reicht in der Regel ein Zeitstempel aus; Die Bereinigung
    # betrifft auch andere Skripte.

    # Das Löschen erfolgt, bevor der Zeitstempel gespeichert wird. 1000 – begrenzte Wartezeit in Millisekunden.
    UO.ClearSystemJournal()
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
# Entfernt Zeilen mit dem Autorennamen System.
#
# Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der
# Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

SUB Main()
    # Nach dem Löschen durch das aktuelle Skript index=-1, auch wenn nur ein Teil des Puffers
    # gelöscht wurde.
    # Die Variable text speichert die zuvor gelesene Kopie und GetFoundedText ist bereits gelöscht.

    # Nach dem Löschen durch das aktuelle Skript index=-1, auch wenn nur ein Teil des Puffers gelöscht wurde.
    VAR text = UO.Journal(0)
    UO.ClearSystemJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nach dem Löschen durch das aktuelle Skript index=-1, auch wenn nur ein Teil des Puffers gelöscht wurde.
- Die Variable text speichert die zuvor gelesene Kopie und GetFoundedText ist bereits gelöscht.

---

[ru](API-UO-ClearSystemJournal) · [en](API-UO-ClearSystemJournal-en) · [uk](API-UO-ClearSystemJournal-uk) · [de](API-UO-ClearSystemJournal-de) · [fr](API-UO-ClearSystemJournal-fr) · [it](API-UO-ClearSystemJournal-it) · [es](API-UO-ClearSystemJournal-es) · [zh-tw](API-UO-ClearSystemJournal-zh-tw) · [ja](API-UO-ClearSystemJournal-ja) · [ko](API-UO-ClearSystemJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
