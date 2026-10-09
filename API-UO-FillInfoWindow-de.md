# UO.FillInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt einem Textfenster eine Zeile hinzu und zeigt sie an.

## Genaue Syntax

```text
UO.FillInfoWindow(S:Any) -> Unit
```

## Parameter

- `S` — String-Text; Der Wert wird in String umgewandelt.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Zuvor akkumulierte Zeilen bleiben bis zum Limit von MaxTextWindowLines erhalten.
- TextPrint fügt eine Zeile hinzu und zeigt YokoTextWindowGump selbst; TextOpen sichert den offenen Zustand. Bei Pufferüberlauf werden die ältesten Zeilen gelöscht. Dies ist ein separates Textfenster, nicht der Server gump und nicht der UO.GetInfo.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Fügt einem Textfenster eine Zeile hinzu und zeigt sie an. Zu diesem Zeitpunkt werden `TextPrint` und `TextOpen` aufgerufen. Zuvor akkumulierte Zeilen bleiben bis zum Limit von MaxTextWindowLines erhalten. TextPrint fügt eine Zeile hinzu und zeigt YokoTextWindowGump selbst; TextOpen sichert den offenen Zustand. Bei Pufferüberlauf werden die ältesten Zeilen gelöscht. Dies ist ein separates Textfenster, nicht der Server gump und nicht der UO.GetInfo.

```csharp
case "fillinfowindow":
                    bridge.TextPrint(Text(0));
                    bridge.TextOpen();
                    return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. TextPrint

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

#### 3. TextOpen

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
# Fügt einem Textfenster eine Zeile hinzu und zeigt sie an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Text wird an das Client-Textfenster gesendet.

    # Der Text wird an das Client-Textfenster gesendet.
    UO.FillInfoWindow('Status ready')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Text wird an das Client-Textfenster gesendet.

### Text aus Variable

```vb
# Text aus Variable
#
# Fügt einem Textfenster eine Zeile hinzu und zeigt sie an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Leitung wird aus dem lokalen Strom HP gebildet.

    # Die Leitung wird aus dem lokalen Strom HP gebildet.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillInfoWindow(status)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Leitung wird aus dem lokalen Strom HP gebildet.

### Zwei aufeinanderfolgende Zeilen

```vb
# Zwei aufeinanderfolgende Zeilen
#
# Fügt einem Textfenster eine Zeile hinzu und zeigt sie an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der zweite Befehl fügt second nach first hinzu.

    # Der zweite Befehl fügt second nach first hinzu.
    UO.FillInfoWindow('first')
    UO.FillInfoWindow('second')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der zweite Befehl fügt second nach first hinzu.

---

[ru](API-UO-FillInfoWindow) · [en](API-UO-FillInfoWindow-en) · [uk](API-UO-FillInfoWindow-uk) · [de](API-UO-FillInfoWindow-de) · [fr](API-UO-FillInfoWindow-fr) · [it](API-UO-FillInfoWindow-it) · [es](API-UO-FillInfoWindow-es) · [zh-tw](API-UO-FillInfoWindow-zh-tw) · [ja](API-UO-FillInfoWindow-ja) · [ko](API-UO-FillInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
