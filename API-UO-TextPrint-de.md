# UO.TextPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.

## Genaue Syntax

```text
UO.TextPrint(text:String) -> Unit
```

## Parameter

- `text` — Text über ToString; als übermittelt gespeichert.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Wenn der Grenzwert MaxTextWindowLines=2000 ist, werden alte Zeilen gelöscht, dann text oder eine leere Zeile hinzugefügt, _textWindowOpen=true gesetzt und das Fenster angezeigt. Dies ist kein UO.Print in einem Journal und keine Ansprache an den Server.
- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. TextPrint

Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.

Wenn der Grenzwert MaxTextWindowLines=2000 ist, werden alte Zeilen gelöscht, dann text oder eine leere Zeile hinzugefügt, _textWindowOpen=true gesetzt und das Fenster angezeigt. Dies ist kein UO.Print in einem Journal und keine Ansprache an den Server.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TextPrint`.

#### 2. TextPrint

Wenn der Grenzwert MaxTextWindowLines=2000 ist, werden alte Zeilen gelöscht, dann text oder eine leere Zeile hinzugefügt, _textWindowOpen=true gesetzt und das Fenster angezeigt. Dies ist kein UO.Print in einem Journal und keine Ansprache an den Server.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TextPrint`.

Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.

    # Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.
    UO.TextPrint("Example")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.

### Explizite Option

```vb
# Explizite Option
#
# Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Wenn der Grenzwert MaxTextWindowLines=2000 ist, werden alte Zeilen gelöscht und dann text hinzugefügt oder leer
    # Zeile, setzt _textWindowOpen=true und zeigt das Fenster an. Dies ist kein UO.Print in einer Zeitschrift und keine Rede
    # Server.

    # Wenn der Grenzwert MaxTextWindowLines=2000 ist, werden alte Zeilen gelöscht, dann text oder eine leere Zeile hinzugefügt, _textWindowOpen=true gesetzt und das Fenster angezeigt. Dies ist kein UO.Print in einem Journal und keine Ansprache an den Server.
    Dim message = "Line 1"
    UO.TextPrint(message)
    UO.TextPrint("Line 2")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Wenn der Grenzwert MaxTextWindowLines=2000 ist, werden alte Zeilen gelöscht, dann text oder eine leere Zeile hinzugefügt, _textWindowOpen=true gesetzt und das Fenster angezeigt. Dies ist kein UO.Print in einem Journal und keine Ansprache an den Server.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Die Aktion ist lokale Schnittstelle/Puffer; Netzwerknachricht und Server
    # keine Bestätigung.

    # Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.
    UO.TextClear()
    UO.TextPrint("Fresh report")
    UO.TextClose()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

---

[ru](API-UO-TextPrint) · [en](API-UO-TextPrint-en) · [uk](API-UO-TextPrint-uk) · [de](API-UO-TextPrint-de) · [fr](API-UO-TextPrint-fr) · [it](API-UO-TextPrint-it) · [es](API-UO-TextPrint-es) · [zh-tw](API-UO-TextPrint-zh-tw) · [ja](API-UO-TextPrint-ja) · [ko](API-UO-TextPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
