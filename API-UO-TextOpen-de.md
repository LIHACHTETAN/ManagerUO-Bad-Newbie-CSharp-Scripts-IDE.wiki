# UO.TextOpen

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Öffnet ein lokales Textfenster.

## Genaue Syntax

```text
UO.TextOpen() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Speichert _textWindowOpen=true und ruft YokoTextWindowGump.Show mit dem aktuellen _textWindow auf. Der Puffer wird nicht gelöscht; Beim erneuten Öffnen werden die akkumulierten Zeilen angezeigt.
- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. TextOpen

Öffnet ein lokales Textfenster.

Speichert _textWindowOpen=true und ruft YokoTextWindowGump.Show mit dem aktuellen _textWindow auf. Der Puffer wird nicht gelöscht; Beim erneuten Öffnen werden die akkumulierten Zeilen angezeigt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TextOpen`.

#### 2. TextOpen

Speichert _textWindowOpen=true und ruft YokoTextWindowGump.Show mit dem aktuellen _textWindow auf. Der Puffer wird nicht gelöscht; Beim erneuten Öffnen werden die akkumulierten Zeilen angezeigt.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TextOpen`.

Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Öffnet ein lokales Textfenster.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Öffnet ein lokales Textfenster.

    # Öffnet ein lokales Textfenster.
    UO.TextOpen()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Öffnet ein lokales Textfenster.

### Explizite Option

```vb
# Explizite Option
#
# Öffnet ein lokales Textfenster.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Speichert _textWindowOpen=true und ruft YokoTextWindowGump.Show mit dem aktuellen _textWindow auf. Puffer
    # nicht gereinigt; Beim erneuten Öffnen werden die akkumulierten Zeilen angezeigt.

    # Speichert _textWindowOpen=true und ruft YokoTextWindowGump.Show mit dem aktuellen _textWindow auf. Der Puffer wird nicht gelöscht; Beim erneuten Öffnen werden die akkumulierten Zeilen angezeigt.
    UO.TextPrint("Example")
    UO.TextOpen()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Speichert _textWindowOpen=true und ruft YokoTextWindowGump.Show mit dem aktuellen _textWindow auf. Der Puffer wird nicht gelöscht; Beim erneuten Öffnen werden die akkumulierten Zeilen angezeigt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Öffnet ein lokales Textfenster.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Die Aktion ist lokale Schnittstelle/Puffer; Netzwerknachricht und Server
    # keine Bestätigung.

    # Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.
    UO.TextOpen()
    UO.Wait(500)
    UO.TextClose()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

---

[ru](API-UO-TextOpen) · [en](API-UO-TextOpen-en) · [uk](API-UO-TextOpen-uk) · [de](API-UO-TextOpen-de) · [fr](API-UO-TextOpen-fr) · [it](API-UO-TextOpen-it) · [es](API-UO-TextOpen-es) · [zh-tw](API-UO-TextOpen-zh-tw) · [ja](API-UO-TextOpen-ja) · [ko](API-UO-TextOpen-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
