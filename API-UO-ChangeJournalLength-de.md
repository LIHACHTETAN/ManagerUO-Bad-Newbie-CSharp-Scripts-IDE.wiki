# UO.ChangeJournalLength

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert den Grenzwert für den Client-Protokollverlauf, der beibehalten wird.

## Genaue Syntax

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```

## Parameter

- `newLength` — Anzahl der Datensätze, die in Integer konvertiert werden sollen. Runtime begrenzt von unten bis 1; JournalManager-Grenzwerte von oben Constants.MAX_JOURNAL_HISTORY_COUNT.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Speichert state.JournalLength und ruft dann SetJournalLength auf. JournalManager reduziert den vorhandenen Verlauf, indem es die ältesten Einträge bis zum neuen Limit löscht. Gefilterte Einträge und Protokollanzeige sind separate Mechanismen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Ändert den Grenzwert für den Client-Protokollverlauf, der beibehalten wird. Zu diesem Zeitpunkt werden `SetJournalLength` aufgerufen. Der Status von `JournalLength` wird gelesen oder geändert. Speichert state.JournalLength und ruft dann SetJournalLength auf. JournalManager reduziert den vorhandenen Verlauf, indem es die ältesten Einträge bis zum neuen Limit löscht. Gefilterte Einträge und Protokollanzeige sind separate Mechanismen.

```csharp
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. SetJournalLength

Die `SetJournalLength`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `SetJournalLength` aufgerufen.

```csharp
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetJournalLength`.

#### 3. SetYokoHistoryLimit

Die `SetYokoHistoryLimit`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; Funktion `SetYokoHistoryLimit`.

#### 4. SetJournalLength

Die `SetJournalLength`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `SetJournalLength`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Verlauf der 100-Datensätze

```vb
# Verlauf der 100-Datensätze
#
# Ändert den Grenzwert für den Client-Protokollverlauf, der beibehalten wird.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das neue Limit begrenzt die Anzahl der gespeicherten Datensätze.

    # Das neue Limit begrenzt die Anzahl der gespeicherten Datensätze.
    UO.ChangeJournalLength(100)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das neue Limit begrenzt die Anzahl der gespeicherten Datensätze.

### Minimale Geschichte

```vb
# Minimale Geschichte
#
# Ändert den Grenzwert für den Client-Protokollverlauf, der beibehalten wird.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Bei der Reduzierung des Limits werden alte Einträge gelöscht.

    # Bei der Reduzierung des Limits werden alte Einträge gelöscht.
    UO.ChangeJournalLength(1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Bei der Reduzierung des Limits werden alte Einträge gelöscht.

### Null-Eingabe

```vb
# Null-Eingabe
#
# Ändert den Grenzwert für den Client-Protokollverlauf, der beibehalten wird.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Nullwert wird auf 1 normalisiert, anstatt das Protokoll zu löschen.

    # Der Nullwert wird auf 1 normalisiert, anstatt das Protokoll zu löschen.
    UO.ChangeJournalLength(0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Nullwert wird auf 1 normalisiert, anstatt das Protokoll zu löschen.

---

[ru](API-UO-ChangeJournalLength) · [en](API-UO-ChangeJournalLength-en) · [uk](API-UO-ChangeJournalLength-uk) · [de](API-UO-ChangeJournalLength-de) · [fr](API-UO-ChangeJournalLength-fr) · [it](API-UO-ChangeJournalLength-it) · [es](API-UO-ChangeJournalLength-es) · [zh-tw](API-UO-ChangeJournalLength-zh-tw) · [ja](API-UO-ChangeJournalLength-ja) · [ko](API-UO-ChangeJournalLength-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
