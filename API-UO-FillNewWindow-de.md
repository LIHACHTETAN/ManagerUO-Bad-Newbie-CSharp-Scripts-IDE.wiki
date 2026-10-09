# UO.FillNewWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht das Textfenster, fügt eine Zeile hinzu und zeigt sie an.

## Genaue Syntax

```text
UO.FillNewWindow(S:Any) -> Unit
```

## Parameter

- `S` — String-Text; Der Wert wird in String umgewandelt.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Vor TextPrint wird TextClear ausgeführt; zuvor angesammelte Zeilen werden gelöscht.
- TextPrint fügt eine Zeile hinzu und zeigt YokoTextWindowGump selbst; TextOpen sichert den offenen Zustand. Bei Pufferüberlauf werden die ältesten Zeilen gelöscht. Dies ist ein separates Textfenster, nicht der Server gump und nicht der UO.GetInfo.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Löscht das Textfenster, fügt eine Zeile hinzu und zeigt sie an. Zu diesem Zeitpunkt werden `TextClear`, `TextPrint` und `TextOpen` aufgerufen. Vor TextPrint wird TextClear ausgeführt; zuvor angesammelte Zeilen werden gelöscht. TextPrint fügt eine Zeile hinzu und zeigt YokoTextWindowGump selbst; TextOpen sichert den offenen Zustand. Bei Pufferüberlauf werden die ältesten Zeilen gelöscht. Dies ist ein separates Textfenster, nicht der Server gump und nicht der UO.GetInfo.

```csharp
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. TextClear

Die `TextClear`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TextClear`.

#### 3. TextPrint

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

#### 4. TextOpen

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

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Zeile anzeigen

```vb
# Zeile anzeigen
#
# Löscht das Textfenster, fügt eine Zeile hinzu und zeigt sie an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Text wird an das Client-Textfenster gesendet.

    # Der Text wird an das Client-Textfenster gesendet.
    UO.FillNewWindow('Status ready')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Text wird an das Client-Textfenster gesendet.

### Text aus Variable

```vb
# Text aus Variable
#
# Löscht das Textfenster, fügt eine Zeile hinzu und zeigt sie an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Leitung wird aus dem lokalen Strom HP gebildet.

    # Die Leitung wird aus dem lokalen Strom HP gebildet.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillNewWindow(status)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Leitung wird aus dem lokalen Strom HP gebildet.

### Zwei aufeinanderfolgende Zeilen

```vb
# Zwei aufeinanderfolgende Zeilen
#
# Löscht das Textfenster, fügt eine Zeile hinzu und zeigt sie an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der zweite Befehl ersetzt den Inhalt: second bleibt bestehen.

    # Der zweite Befehl ersetzt den Inhalt: second bleibt bestehen.
    UO.FillNewWindow('first')
    UO.FillNewWindow('second')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der zweite Befehl ersetzt den Inhalt: second bleibt bestehen.

---

[ru](API-UO-FillNewWindow) · [en](API-UO-FillNewWindow-en) · [uk](API-UO-FillNewWindow-uk) · [de](API-UO-FillNewWindow-de) · [fr](API-UO-FillNewWindow-fr) · [it](API-UO-FillNewWindow-it) · [es](API-UO-FillNewWindow-es) · [zh-tw](API-UO-FillNewWindow-zh-tw) · [ja](API-UO-FillNewWindow-ja) · [ko](API-UO-FillNewWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
