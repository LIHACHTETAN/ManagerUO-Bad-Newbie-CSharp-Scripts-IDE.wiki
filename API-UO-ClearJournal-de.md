# UO.ClearJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.

## Genaue Syntax

```text
UO.ClearJournal() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

## Verhalten

- Der gemeinsame Puffer steht allen Skripten zur Verfügung: Gelöschte Zeilen sind nicht mehr vorhanden. Snapshots, die zuvor von anderen Skripten gespeichert wurden, bleiben möglicherweise erhalten, ihr Index wird jedoch zu -1.
- Ohne Textfilter wird der gesamte Puffer Classic UO gelöscht, einschließlich System. Die lokale Protokolldatei und die Servermeldungen werden nicht gelöscht.
- Primärverzeichnis: 

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll. Der gemeinsame Puffer steht allen Skripten zur Verfügung: Gelöschte Zeilen sind nicht mehr vorhanden. Snapshots, die zuvor von anderen Skripten gespeichert wurden, bleiben möglicherweise erhalten, ihr Index lautet jedoch -1. Ohne Textfilter wird der gesamte Puffer Classic UO gelöscht, einschließlich System. Die lokale Protokolldatei und die Servermeldungen werden nicht gelöscht. Primärverzeichnis: 

```csharp
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. DeleteJournal

Die `DeleteJournal`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `DeleteJournal` aufgerufen.

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `DeleteJournal`.

#### 3. DeleteJournal

Die `DeleteJournal`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `DeleteJournal`.

#### 4. DeleteJournal

Die `DeleteJournal`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `DeleteJournal` aufgerufen.

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `DeleteJournal`.

#### 5. DeleteJournal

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

#### 6. DeleteJournal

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
    UO.ClearJournal()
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
    UO.ClearJournal()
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
    UO.ClearJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nach dem Löschen durch das aktuelle Skript index=-1, auch wenn nur ein Teil des Puffers gelöscht wurde.
- Die Variable text speichert die zuvor gelesene Kopie und GetFoundedText ist bereits gelöscht.

---

[ru](API-UO-ClearJournal) · [en](API-UO-ClearJournal-en) · [uk](API-UO-ClearJournal-uk) · [de](API-UO-ClearJournal-de) · [fr](API-UO-ClearJournal-fr) · [it](API-UO-ClearJournal-it) · [es](API-UO-ClearJournal-es) · [zh-tw](API-UO-ClearJournal-zh-tw) · [ja](API-UO-ClearJournal-ja) · [ko](API-UO-ClearJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
