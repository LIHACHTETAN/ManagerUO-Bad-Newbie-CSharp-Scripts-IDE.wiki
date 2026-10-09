# UO.SetJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert den Text einer Zeile; Ein separates Formular mit einem Argument gibt die Untergrenze der Suche an.

## Genaue Syntax

```text
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

## Parameter

- `index` — Für die Form (index,text): Der aktuelle Index stammt von 0, wobei 0 eine neue Zeile ist. Für das Formular (index): die Anzahl der alten Zeilen, die vom Anfang des internen Puffers übersprungen werden sollen, nicht der Index Journal; 0 hebt die Einschränkung auf. Eine negative Ein-Argument-Grenze ist auf 0 beschränkt.
- `StringIndex` — Name index in kompatibler Registrierung mit zwei Argumenten: aktueller Index Journal von 0.
- `text` — Neuer Text für eine bestehende Zeile, einschließlich der Leerzeile. Erforderlich im Textersetzungsformular.
- `Text` — Gleicher Wert von text in kompatibler Registrierung.

## Rückgabewert

Unit – kein Rückgabewert. Wenn der Index ungültig ist, ändert die Zwei-Argument-Form nichts. Die Ein-Argument-Form ändert den Text nicht.

## Verhalten

- Der Ersatz erfolgt lokal, es wird nichts an den Server gesendet. Die Felder „Autor/Zeit“ bleiben erhalten. Ein bereits ausgewählter Text-Snapshot bleibt unverändert, bis Journal oder die Suche wiederholt wird.
- Die Ein-Argument-Grenze ist eine veraltete Erweiterung: die Anzahl der alten Zeilen im aktuellen Puffer; Wenn Datensätze verdrängt/gelöscht werden, ändert sich ihre Bedeutung. Für eine zuverlässige Grenze zwischen Aktionen verwenden Sie InJournalBetweenTimes mit Now().
- Primäre Referenz der Zwei-Argument-Form:  .

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. SetJournalLine

Ändert den Text einer Zeile; Ein separates Formular mit einem Argument gibt die Untergrenze der Suche an.

Eingetragene Formulare:
```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```

Der Ersatz erfolgt lokal, es wird nichts an den Server gesendet. Die Felder „Autor/Zeit“ bleiben erhalten. Ein bereits ausgewählter Text-Snapshot bleibt unverändert, bis Journal oder die Suche wiederholt wird.

Getestetes Fragment C#:
```csharp
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetJournalLine`.

#### 2. SetJournalLine

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Ein-Argument-gebunden ist eine veraltete Erweiterung: die Anzahl der alten Zeilen im aktuellen Puffer; Wenn Datensätze verdrängt/gelöscht werden, ändert sich ihre Bedeutung. Für eine zuverlässige Grenze zwischen Aktionen verwenden Sie InJournalBetweenTimes mit Now().

Getestetes Fragment C#:
```csharp
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetJournalLine`.

#### 3. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primäre Referenz der Zwei-Argument-Form:  .

Getestetes Fragment C#:
```csharp
case "setjournalline":
                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 4. SetJournalLine

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primäre Referenz der Zwei-Argument-Form:  .

Getestetes Fragment C#:
```csharp
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetJournalLine`.

#### 5. SetJournalLine

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primäre Referenz der Zwei-Argument-Form:  .

Getestetes Fragment C#:
```csharp
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            JournalEntry entry = GetJournalEntryUnsafe(index);
            if (entry != null)
            {
                entry.Text = text ?? string.Empty;
            }
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetJournalLine`.

Unit – kein Rückgabewert. Wenn der Index ungültig ist, ändert die Zwei-Argument-Form nichts. Die Ein-Argument-Form ändert den Text nicht.


## Beispiele

### Letzte Zeile markieren

```vb
# Letzte Zeile markieren
#
# Ändert den Text einer Zeile; Ein separates Formular mit einem Argument gibt die Untergrenze der Suche an.
#
# Unit – kein Rückgabewert. Wenn der Index ungültig ist, führt die Form mit zwei Argumenten nichts aus
# Änderungen. Die Ein-Argument-Form ändert den Text nicht.

SUB Main()
    # 0 – neue Zeile; Das zweite Argument ist der neue Volltext.
    # Dadurch ändert sich der lokale Puffer. Zwischen Lesen und Schreiben können neue Nachrichten eintreffen; kein Index
    # ist konstant ID.

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.SetJournalLine(0, '[read] ' + text)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 – neue Zeile; Das zweite Argument ist der neue Volltext.
- Dadurch ändert sich der lokale Puffer. Zwischen Lesen und Schreiben können neue Nachrichten eintreffen; Der Index ist nicht konstant ID.

### Ersetzen Sie den Text durch eine leere Zeichenfolge

```vb
# Ersetzen Sie den Text durch eine leere Zeichenfolge
#
# Ändert den Text einer Zeile; Ein separates Formular mit einem Argument gibt die Untergrenze der Suche an.
#
# Unit – kein Rückgabewert. Wenn der Index ungültig ist, führt die Form mit zwei Argumenten nichts aus
# Änderungen. Die Ein-Argument-Form ändert den Text nicht.

SUB Main()
    # Eine leere Zeile ersetzt den Text, entfernt jedoch weder den Eintrag noch seinen Autor.
    # Ungültiger Index wird übersprungen. exists kann TRUE sein, sogar mit text="".

    UO.SetJournalLine(0, '')
    VAR text = UO.Journal(0)
    VAR exists = UO.LineIndex() >= 0
    UO.Print(STR(exists))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine leere Zeile ersetzt den Text, entfernt jedoch weder den Eintrag noch seinen Autor.
- Ungültiger Index wird übersprungen. exists kann TRUE sein, sogar mit text="".

### Suchbeschränkung entfernen

```vb
# Suchbeschränkung entfernen
#
# Ändert den Text einer Zeile; Ein separates Formular mit einem Argument gibt die Untergrenze der Suche an.
#
# Unit – kein Rückgabewert. Wenn der Index ungültig ist, führt die Form mit zwei Argumenten nichts aus
# Änderungen. Die Ein-Argument-Form ändert den Text nicht.

SUB Main()
    # Ein Argument 0 bedeutet, alte Zeilen nicht zu überspringen; Dies ist eine andere Form des Befehls.
    # Suche ohne Einschränkungen und ohne Berücksichtigung der Groß-/Kleinschreibung. Durch dieses Formular wird kein Text ersetzt.

    UO.SetJournalLine(0)
    VAR found = UO.InJournal('notice', -1)
    UO.Print(STR(found))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein Argument 0 bedeutet, alte Zeilen nicht zu überspringen; Dies ist eine andere Form des Befehls.
- Suche ohne Einschränkungen und ohne Berücksichtigung der Groß-/Kleinschreibung. Durch dieses Formular wird kein Text ersetzt.

---

[ru](API-UO-SetJournalLine) · [en](API-UO-SetJournalLine-en) · [uk](API-UO-SetJournalLine-uk) · [de](API-UO-SetJournalLine-de) · [fr](API-UO-SetJournalLine-fr) · [it](API-UO-SetJournalLine-it) · [es](API-UO-SetJournalLine-es) · [zh-tw](API-UO-SetJournalLine-zh-tw) · [ja](API-UO-SetJournalLine-ja) · [ko](API-UO-SetJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
