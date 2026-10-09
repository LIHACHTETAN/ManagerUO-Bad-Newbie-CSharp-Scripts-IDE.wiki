# UO.GetGumpFullLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt Beschreibungen aller lebenden Elemente zurück, einschließlich verschachtelter Server-Gumps.

## Genaue Syntax

```text
UO.GetGumpFullLines(GumpIndex:Any) -> Array
```

## Parameter

- `GumpIndex` — Obligatorisch Integer ist der Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Bitte überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie fortfahren.

## Rückgabewert

Array<String> – Beschreibungen aller lebenden Elemente, einschließlich verschachtelter Elemente. [] – ungültiger Index oder keine passenden Elemente. Der Zeilenindex beginnt mit 0; es ist keine ID-Steuerung.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.
- Beschreibungen des aktuellen Kontrollbaums: Typ, page, ID, X/Y, Größen und unterstützte Felder. Dies ist kein rohes Server-Markup-Paket.
- Bei SilentMode=0 wird das nicht leere Ergebnis auch zum Textfenster hinzugefügt und dieses geöffnet. SetSilentMode(1) lässt nur die Rückgabe eines Arrays zu.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Gibt Beschreibungen aller lebenden Elemente zurück, einschließlich verschachtelter Server-Gumps. Zu diesem Zeitpunkt werden `GetGumpFullLines` aufgerufen. Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste. Beschreibungen des aktuellen Kontrollbaums: Typ, page, ID, X/Y, Größen und unterstützte Felder. Dies ist kein rohes Server-Markup-Paket. Bei SilentMode=0 wird das nicht leere Ergebnis auch zum Textfenster hinzugefügt und dieses geöffnet. SetSilentMode(1) lässt nur die Rückgabe eines Arrays zu.

```csharp
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Die `GumpLinesResult`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `TextPrint` und `TextOpen` aufgerufen. Der Status von `SilentMode` wird gelesen oder geändert.

```csharp
private InjectionValue GumpLinesResult(string[] lines)
        {
            if (lines == null)
                lines = Array.Empty<string>();

            if (state.SilentMode == 0 && lines.Length > 0)
            {
                foreach (string line in lines)
                    bridge.TextPrint(line ?? string.Empty);
                bridge.TextOpen();
            }

            return StringArray(lines);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GumpLinesResult`.

#### 3. GetGumpFullLines

Die `GetGumpFullLines`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGumpFullLines`.

#### 4. TextPrint

Die `TextPrint`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TextPrint`.

#### 5. TextOpen

Die `TextOpen`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TextOpen`.

Ergebnis des externen Befehls: Array<String> – Beschreibungen aller lebenden Elemente, einschließlich verschachtelter. [] – ungültiger Index oder keine passenden Elemente. Der Zeilenindex beginnt mit 0; es ist keine ID-Steuerung.


## Beispiele

### Lesen Sie die erste Zeile

```vb
# Lesen Sie die erste Zeile
#
# Gibt Beschreibungen aller lebenden Elemente zurück, einschließlich verschachtelter
# Server-Gumps.
#
# Array<String> – Beschreibungen aller lebenden Elemente, einschließlich verschachtelter
# Elemente. [] – ungültiger Index oder keine passenden Elemente. Der Zeilenindex beginnt mit 0;
# es ist keine ID-Steuerung.

SUB Main()
    # 0 – Fensterindex. GetArrayLength prüft, ob die Zeichenfolge vorhanden ist, bevor lines[0]
    # aufgerufen wird.

    # 0 – Fensterindex. GetArrayLength prüft, ob die Zeichenfolge vorhanden ist, bevor lines[0] aufgerufen wird.
    VAR lines = UO.GetGumpFullLines(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 – Fensterindex. GetArrayLength prüft, ob die Zeichenfolge vorhanden ist, bevor lines[0] aufgerufen wird.

### Alle Linien ohne automatisches Fenster durchlaufen

```vb
# Alle Linien ohne automatisches Fenster durchlaufen
#
# Gibt Beschreibungen aller lebenden Elemente zurück, einschließlich verschachtelter
# Server-Gumps.
#
# Array<String> – Beschreibungen aller lebenden Elemente, einschließlich verschachtelter
# Elemente. [] – ungültiger Index oder keine passenden Elemente. Der Zeilenindex beginnt mit 0;
# es ist keine ID-Steuerung.

SUB Main()
    # SetSilentMode(1) deaktiviert das zusätzliche Textfenster. Das explizite Print im Beispiel gibt
    # weiterhin Zeichenfolgen aus.
    # i – Array-Index; Entnehmen Sie ID des gewünschten Tasters/Schalters der entsprechenden
    # Beschreibung.

    # SetSilentMode(1) deaktiviert das zusätzliche Textfenster. Das explizite Print im Beispiel gibt weiterhin Zeichenfolgen aus.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpFullLines(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- SetSilentMode(1) deaktiviert das zusätzliche Textfenster. Das explizite Print im Beispiel gibt weiterhin Zeichenfolgen aus.
- i – Array-Index; Entnehmen Sie ID des gewünschten Tasters/Schalters der entsprechenden Beschreibung.

### Lesen Sie dieselben Daten in einem Snapshot

```vb
# Lesen Sie dieselben Daten in einem Snapshot
#
# Gibt Beschreibungen aller lebenden Elemente zurück, einschließlich verschachtelter
# Server-Gumps.
#
# Array<String> – Beschreibungen aller lebenden Elemente, einschließlich verschachtelter
# Elemente. [] – ungültiger Index oder keine passenden Elemente. Der Zeilenindex beginnt mit 0;
# es ist keine ID-Steuerung.

SUB Main()
    # GetGumpInfo gibt das übereinstimmende ID und drei Arrays zurück. Das Feld [4] enthält
    # vollständige Beschreibungen; [2] – Texte, [3] – Schaltflächen.

    # GetGumpInfo gibt das übereinstimmende ID und drei Arrays zurück. Das Feld [4] enthält vollständige Beschreibungen; [2] – Texte, [3] – Schaltflächen.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetGumpInfo gibt das übereinstimmende ID und drei Arrays zurück. Das Feld [4] enthält vollständige Beschreibungen; [2] – Texte, [3] – Schaltflächen.

---

[ru](API-UO-GetGumpFullLines) · [en](API-UO-GetGumpFullLines-en) · [uk](API-UO-GetGumpFullLines-uk) · [de](API-UO-GetGumpFullLines-de) · [fr](API-UO-GetGumpFullLines-fr) · [it](API-UO-GetGumpFullLines-it) · [es](API-UO-GetGumpFullLines-es) · [zh-tw](API-UO-GetGumpFullLines-zh-tw) · [ja](API-UO-GetGumpFullLines-ja) · [ko](API-UO-GetGumpFullLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
