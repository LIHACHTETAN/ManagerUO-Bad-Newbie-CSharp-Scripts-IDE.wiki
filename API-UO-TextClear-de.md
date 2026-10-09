# UO.TextClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht den Puffer des lokalen Textfensters.

## Genaue Syntax

```text
UO.TextClear() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Reinigt _textWindow; Wenn das Fenster geöffnet war, wird es erneut mit einer leeren Liste angezeigt. Ein geschlossenes Fenster bleibt geschlossen. Das Client-Protokoll wird nicht gelöscht.
- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. TextClear

Löscht den Puffer des lokalen Textfensters.

Reinigt _textWindow; Wenn das Fenster geöffnet war, wird es erneut mit einer leeren Liste angezeigt. Ein geschlossenes Fenster bleibt geschlossen. Das Client-Protokoll wird nicht gelöscht.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TextClear`.

#### 2. TextClear

Reinigt _textWindow; Wenn das Fenster geöffnet war, wird es erneut mit einer leeren Liste angezeigt. Ein geschlossenes Fenster bleibt geschlossen. Das Client-Protokoll wird nicht gelöscht.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TextClear`.

Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Löscht den Puffer des lokalen Textfensters.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Löscht den Puffer des lokalen Textfensters.

    # Löscht den Puffer des lokalen Textfensters.
    UO.TextClear()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Löscht den Puffer des lokalen Textfensters.

### Explizite Option

```vb
# Explizite Option
#
# Löscht den Puffer des lokalen Textfensters.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Reinigt _textWindow; Wenn das Fenster geöffnet war, wird es erneut mit einer leeren Liste angezeigt. Geschlossen
    # das Fenster bleibt geschlossen. Das Client-Protokoll wird nicht gelöscht.

    # Reinigt _textWindow; Wenn das Fenster geöffnet war, wird es erneut mit einer leeren Liste angezeigt. Ein geschlossenes Fenster bleibt geschlossen. Das Client-Protokoll wird nicht gelöscht.
    UO.TextPrint("Old line")
    UO.TextClear()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Reinigt _textWindow; Wenn das Fenster geöffnet war, wird es erneut mit einer leeren Liste angezeigt. Ein geschlossenes Fenster bleibt geschlossen. Das Client-Protokoll wird nicht gelöscht.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Löscht den Puffer des lokalen Textfensters.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Die Aktion ist lokale Schnittstelle/Puffer; Netzwerknachricht und Server
    # keine Bestätigung.

    # Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.
    UO.TextClose()
    UO.TextClear()
    UO.TextOpen()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

---

[ru](API-UO-TextClear) · [en](API-UO-TextClear-en) · [uk](API-UO-TextClear-uk) · [de](API-UO-TextClear-de) · [fr](API-UO-TextClear-fr) · [it](API-UO-TextClear-it) · [es](API-UO-TextClear-es) · [zh-tw](API-UO-TextClear-zh-tw) · [ja](API-UO-TextClear-ja) · [ko](API-UO-TextClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
