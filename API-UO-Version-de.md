# UO.Version

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Druckt den Produktnamen und die Version runtime.

## Genaue Syntax

```text
UO.Version() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias gibt bridge.RuntimeProductName und bridge.RuntimeProductVersion über SystemMessage aus. Dies ist eine Protokollzeichenfolge, nicht die zurückgegebene Versionsnummer.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Druckt den Produktnamen und die Version runtime.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Druckt den Produktnamen und die Version runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Druckt den Produktnamen und die Version runtime.

    # Druckt den Produktnamen und die Version runtime.
    UO.Version()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Druckt den Produktnamen und die Version runtime.

### Explizite Option

```vb
# Explizite Option
#
# Druckt den Produktnamen und die Version runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias gibt bridge.RuntimeProductName und bridge.RuntimeProductVersion aus
    # über SystemMessage. Dies ist eine Protokollzeichenfolge, nicht die zurückgegebene Versionsnummer.

    # ExecuteLegacyManualAlias gibt bridge.RuntimeProductName und bridge.RuntimeProductVersion über SystemMessage aus. Dies ist eine Protokollzeichenfolge, nicht die zurückgegebene Versionsnummer.
    UO.Version()
    UO.Help()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias gibt bridge.RuntimeProductName und bridge.RuntimeProductVersion über SystemMessage aus. Dies ist eine Protokollzeichenfolge, nicht die zurückgegebene Versionsnummer.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Druckt den Produktnamen und die Version runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Serverbestätigung hiervon
    # es gibt kein Team.

    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
    UO.Version()
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

---

[ru](API-UO-Version) · [en](API-UO-Version-en) · [uk](API-UO-Version-uk) · [de](API-UO-Version-de) · [fr](API-UO-Version-fr) · [it](API-UO-Version-it) · [es](API-UO-Version-es) · [zh-tw](API-UO-Version-zh-tw) · [ja](API-UO-Version-ja) · [ko](API-UO-Version-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
