# UO.OpenIDE

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Öffnet den Grafikeditor Basic IDE.

## Genaue Syntax

```text
UO.OpenIDE() -> Unit
UO.OpenIDE(filePath:Any) -> Unit
```

## Parameter

- `filePath` — Optionaler Pfad. Leerzeichen/Leerzeichen – Öffnen Sie den Editor, ohne eine Datei auszuwählen. Relativ wird aus _manager.AutoloadPath aufgelöst, Absolut bleibt erhalten.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.OpenIDE bereitet requested path vor, dann ruft Invoke YokoScriptEditorGump.Open(_world,requested) auf. Das Skript aus der Datei wird nicht vom Befehl OpenIDE ausgeführt.
- Der Editor ist ein grafisches Fenster, keine externe Anwendung Launch. Das Lesen/Anzeigen der Datei hängt von der Existenz des Pfads und der Editorlogik ab.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. OpenIDE

Öffnet den Grafikeditor Basic IDE.

Bridge.OpenIDE bereitet requested path vor, dann ruft Invoke YokoScriptEditorGump.Open(_world,requested) auf. Das Skript aus der Datei wird nicht vom Befehl OpenIDE ausgeführt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `OpenIDE`.

#### 2. OpenIDE

Bridge.OpenIDE bereitet requested path vor, dann ruft Invoke YokoScriptEditorGump.Open(_world,requested) auf. Das Skript aus der Datei wird nicht vom Befehl OpenIDE ausgeführt.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `OpenIDE`.

Der Editor ist ein grafisches Fenster, keine externe Anwendung Launch. Das Lesen/Anzeigen der Datei hängt von der Existenz des Pfads und der Editorlogik ab.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Öffnet den Grafikeditor Basic IDE.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Öffnet den Grafikeditor Basic IDE.

    # Öffnet den Grafikeditor Basic IDE.
    UO.OpenIDE()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Öffnet den Grafikeditor Basic IDE.

### Explizite Option

```vb
# Explizite Option
#
# Öffnet den Grafikeditor Basic IDE.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.OpenIDE bereitet requested path vor, dann ruft Invoke auf
    # YokoScriptEditorGump.Open(_world,requested). Das Skript aus der Datei wird nicht vom Befehl OpenIDE ausgeführt.

    # Bridge.OpenIDE bereitet requested path vor, dann ruft Invoke YokoScriptEditorGump.Open(_world,requested) auf. Das Skript aus der Datei wird nicht vom Befehl OpenIDE ausgeführt.
    UO.OpenIDE("Example.bas")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.OpenIDE bereitet requested path vor, dann ruft Invoke YokoScriptEditorGump.Open(_world,requested) auf. Das Skript aus der Datei wird nicht vom Befehl OpenIDE ausgeführt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Öffnet den Grafikeditor Basic IDE.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Der Editor ist ein grafisches Fenster, keine externe Anwendung Launch. Das Lesen/Anzeigen einer Datei hängt davon ab
    # Vorhandensein einer Pfad- und Editorlogik.

    # Der Editor ist ein grafisches Fenster, keine externe Anwendung Launch. Das Lesen/Anzeigen der Datei hängt von der Existenz des Pfads und der Editorlogik ab.
    Dim path = "C:\UO Scripts\Example.bas"
    UO.OpenIDE(path)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der Editor ist ein grafisches Fenster, keine externe Anwendung Launch. Das Lesen/Anzeigen der Datei hängt von der Existenz des Pfads und der Editorlogik ab.

---

[ru](API-UO-OpenIDE) · [en](API-UO-OpenIDE-en) · [uk](API-UO-OpenIDE-uk) · [de](API-UO-OpenIDE-de) · [fr](API-UO-OpenIDE-fr) · [it](API-UO-OpenIDE-it) · [es](API-UO-OpenIDE-es) · [zh-tw](API-UO-OpenIDE-zh-tw) · [ja](API-UO-OpenIDE-ja) · [ko](API-UO-OpenIDE-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
