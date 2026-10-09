# UO.TextClose

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schließt das lokale Textfenster und speichert den Puffer.

## Genaue Syntax

```text
UO.TextClose() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Gibt _textWindowOpen=false und Dispose eines vorhandenen YokoTextWindowGump an. Die _textWindow-Liste wird nicht gelöscht; TextOpen wird seine Linien erneut zeigen.
- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. TextClose

Schließt das lokale Textfenster und speichert den Puffer.

Gibt _textWindowOpen=false und Dispose eines vorhandenen YokoTextWindowGump an. Die _textWindow-Liste wird nicht gelöscht; TextOpen wird seine Linien erneut zeigen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TextClose`.

#### 2. TextClose

Gibt _textWindowOpen=false und Dispose eines vorhandenen YokoTextWindowGump an. Die _textWindow-Liste wird nicht gelöscht; TextOpen wird seine Linien erneut zeigen.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TextClose`.

Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Schließt das lokale Textfenster und speichert den Puffer.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Schließt das lokale Textfenster und speichert den Puffer.

    # Schließt das lokale Textfenster und speichert den Puffer.
    UO.TextClose()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Schließt das lokale Textfenster und speichert den Puffer.

### Explizite Option

```vb
# Explizite Option
#
# Schließt das lokale Textfenster und speichert den Puffer.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Gibt _textWindowOpen=false und Dispose eines vorhandenen YokoTextWindowGump an. Liste _textWindow nicht
    # gelöscht; TextOpen wird seine Zeilen erneut anzeigen.

    # Gibt _textWindowOpen=false und Dispose eines vorhandenen YokoTextWindowGump an. Die _textWindow-Liste wird nicht gelöscht; TextOpen wird seine Linien erneut zeigen.
    UO.TextPrint("Retained line")
    UO.TextClose()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Gibt _textWindowOpen=false und Dispose eines vorhandenen YokoTextWindowGump an. Die _textWindow-Liste wird nicht gelöscht; TextOpen wird seine Linien erneut zeigen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Schließt das lokale Textfenster und speichert den Puffer.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Die Aktion ist lokale Schnittstelle/Puffer; Netzwerknachricht und Server
    # keine Bestätigung.

    # Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.
    UO.TextPrint("Retained line")
    UO.TextClose()
    UO.Wait(250)
    UO.TextOpen()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

---

[ru](API-UO-TextClose) · [en](API-UO-TextClose-en) · [uk](API-UO-TextClose-uk) · [de](API-UO-TextClose-de) · [fr](API-UO-TextClose-fr) · [it](API-UO-TextClose-it) · [es](API-UO-TextClose-es) · [zh-tw](API-UO-TextClose-zh-tw) · [ja](API-UO-TextClose-ja) · [ko](API-UO-TextClose-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
