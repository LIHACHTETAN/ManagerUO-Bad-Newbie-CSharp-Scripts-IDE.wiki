# UO.ClearInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht die Zeilen des Client-Textfensters.

## Genaue Syntax

```text
UO.ClearInfoWindow() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- TextClear löscht den Puffer; Wenn das Fenster geöffnet war, wird es mit leerem Inhalt aktualisiert. Das Fenster schließt sich nicht unbedingt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Löscht die Zeilen des Client-Textfensters. Zu diesem Zeitpunkt werden `TextClear` aufgerufen. TextClear löscht den Puffer; Wenn das Fenster geöffnet war, wird es mit leerem Inhalt aktualisiert. Das Fenster schließt sich nicht unbedingt.

```csharp
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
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

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Klarer Zustand

```vb
# Klarer Zustand
#
# Löscht die Zeilen des Client-Textfensters.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Löscht die Zeilen des Client-Textfensters.

    # Löscht die Zeilen des Client-Textfensters.
    UO.ClearInfoWindow()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Löscht die Zeilen des Client-Textfensters.

### Nach der Einrichtung löschen

```vb
# Nach der Einrichtung löschen
#
# Löscht die Zeilen des Client-Textfensters.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Löschen Sie eine zuvor hinzugefügte Textfensterzeile.

    # Löschen Sie eine zuvor hinzugefügte Textfensterzeile.
    UO.FillInfoWindow('status')
    UO.ClearInfoWindow()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Löschen Sie eine zuvor hinzugefügte Textfensterzeile.

### Nachreinigung

```vb
# Nachreinigung
#
# Löscht die Zeilen des Client-Textfensters.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.
    UO.ClearInfoWindow()
    UO.ClearInfoWindow()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

---

[ru](API-UO-ClearInfoWindow) · [en](API-UO-ClearInfoWindow-en) · [uk](API-UO-ClearInfoWindow-uk) · [de](API-UO-ClearInfoWindow-de) · [fr](API-UO-ClearInfoWindow-fr) · [it](API-UO-ClearInfoWindow-it) · [es](API-UO-ClearInfoWindow-es) · [zh-tw](API-UO-ClearInfoWindow-zh-tw) · [ja](API-UO-ClearInfoWindow-ja) · [ko](API-UO-ClearInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
