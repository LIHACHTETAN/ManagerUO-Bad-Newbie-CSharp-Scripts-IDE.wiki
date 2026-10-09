# UO.Help

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Zeigt einen lokalen Hinweis zu Basic IDE.

## Genaue Syntax

```text
UO.Help() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias gibt eine Zeile über UO.*, das konfigurierte Chat-Präfix und Options > Basic IDE > Manual über SystemMessage aus. Es wird keine Hilfeanfrage an den Server gesendet.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Zeigt einen lokalen Hinweis zu Basic IDE.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Zeigt einen lokalen Hinweis zu Basic IDE.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Zeigt einen lokalen Hinweis zu Basic IDE.

    # Zeigt einen lokalen Hinweis zu Basic IDE.
    UO.Help()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Zeigt einen lokalen Hinweis zu Basic IDE.

### Explizite Option

```vb
# Explizite Option
#
# Zeigt einen lokalen Hinweis zu Basic IDE.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias gibt eine Zeile über UO.*, das konfigurierte Chat-Präfix und Options > Basic aus
    # IDE > Manual über SystemMessage. Es wird keine Hilfeanfrage an den Server gesendet.

    # ExecuteLegacyManualAlias gibt eine Zeile über UO.*, das konfigurierte Chat-Präfix und Options > Basic IDE > Manual über SystemMessage aus. Es wird keine Hilfeanfrage an den Server gesendet.
    UO.Help()
    UO.OpenIDE()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias gibt eine Zeile über UO.*, das konfigurierte Chat-Präfix und Options > Basic IDE > Manual über SystemMessage aus. Es wird keine Hilfeanfrage an den Server gesendet.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Zeigt einen lokalen Hinweis zu Basic IDE.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Serverbestätigung hiervon
    # es gibt kein Team.

    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
    UO.Help()
    UO.Print("Options > Basic IDE > Manual")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

---

[ru](API-UO-Help) · [en](API-UO-Help-en) · [uk](API-UO-Help-uk) · [de](API-UO-Help-de) · [fr](API-UO-Help-fr) · [it](API-UO-Help-it) · [es](API-UO-Help-es) · [zh-tw](API-UO-Help-zh-tw) · [ja](API-UO-Help-ja) · [ko](API-UO-Help-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
