# UO.MFGI

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Druckt die aktuelle Liste der Suchergebnisse.

## Genaue Syntax

```text
UO.MFGI() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias liest GetFoundItems, formatiert jedes serial als 0xXXXXXXXX und verkettet die Zeilen mit dem Trennzeichen " | ". Es wird keine neue Suche durchgeführt; Eine leere Liste ergibt eine leere Zeichenfolge.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Druckt die aktuelle Liste der Suchergebnisse.

ExecuteLegacyManualAlias liest GetFoundItems, formatiert jedes serial als 0xXXXXXXXX und verkettet die Zeilen mit dem Trennzeichen " | ". Es wird keine neue Suche durchgeführt; Eine leere Liste ergibt eine leere Zeichenfolge.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. GetFoundItems

ExecuteLegacyManualAlias liest GetFoundItems, formatiert jedes serial als 0xXXXXXXXX und verkettet die Zeilen mit dem Trennzeichen " | ". Es wird keine neue Suche durchgeführt; Eine leere Liste ergibt eine leere Zeichenfolge.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetFoundItems`.

Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Druckt die aktuelle Liste der Suchergebnisse.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Druckt die aktuelle Liste der Suchergebnisse.

    # Druckt die aktuelle Liste der Suchergebnisse.
    UO.MFGI()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Druckt die aktuelle Liste der Suchergebnisse.

### Explizite Option

```vb
# Explizite Option
#
# Druckt die aktuelle Liste der Suchergebnisse.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias liest GetFoundItems, formatiert jeden serial als 0xXXXXXXXX und
    # verbindet Zeilen mit dem Trennzeichen " | ". Es wird keine neue Suche durchgeführt; leere Liste ergibt leer
    # Linie.

    # ExecuteLegacyManualAlias liest GetFoundItems, formatiert jedes serial als 0xXXXXXXXX und verkettet die Zeilen mit dem Trennzeichen " | ". Es wird keine neue Suche durchgeführt; Eine leere Liste ergibt eine leere Zeichenfolge.
    UO.FindType("0x0E21")
    UO.MFGI()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias liest GetFoundItems, formatiert jedes serial als 0xXXXXXXXX und verkettet die Zeilen mit dem Trennzeichen " | ". Es wird keine neue Suche durchgeführt; Eine leere Liste ergibt eine leere Zeichenfolge.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Druckt die aktuelle Liste der Suchergebnisse.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Serverbestätigung hiervon
    # es gibt kein Team.

    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
    UO.MFGI()
    UO.Print(UO.GetArrayLength(UO.GetFoundItems()))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

---

[ru](API-UO-MFGI) · [en](API-UO-MFGI-en) · [uk](API-UO-MFGI-uk) · [de](API-UO-MFGI-de) · [fr](API-UO-MFGI-fr) · [it](API-UO-MFGI-it) · [es](API-UO-MFGI-es) · [zh-tw](API-UO-MFGI-zh-tw) · [ja](API-UO-MFGI-ja) · [ko](API-UO-MFGI-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
