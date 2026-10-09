# UO.Light

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Legt lokal die Gesamtbeleuchtung des Clients fest.

## Genaue Syntax

```text
UO.Light() -> Unit
UO.Light(value:Any) -> Unit
```

## Parameter

- `value` — Optionale Ganzzahl: 0..30, begrenzt auf diesen Bereich. Das Formular ohne Argumente verwendet 0; Dies ist ein Schreibvorgang, kein Lesevorgang.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.
- Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Das folgende Beleuchtungsserverpaket kann den Wert ersetzen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Legt lokal die Gesamtbeleuchtung des Clients fest.

ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. SetLight

ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetLight`.

Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Das folgende Beleuchtungsserverpaket kann den Wert ersetzen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Legt lokal die Gesamtbeleuchtung des Clients fest.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Legt lokal die Gesamtbeleuchtung des Clients fest.

    # Legt lokal die Gesamtbeleuchtung des Clients fest.
    UO.Light()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Legt lokal die Gesamtbeleuchtung des Clients fest.

### Explizite Option

```vb
# Explizite Option
#
# Legt lokal die Gesamtbeleuchtung des Clients fest.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight
    # weist Light.Overall und Light.RealOverall den begrenzten Wert byte zu.

    # ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.
    UO.Light(15)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Legt lokal die Gesamtbeleuchtung des Clients fest.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Nächster Server
    # Beleuchtungspaket kann den Wert ersetzen.

    # Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Das folgende Beleuchtungsserverpaket kann den Wert ersetzen.
    UO.Light(99)
    UO.Print("Light clamped to 30")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Das folgende Beleuchtungsserverpaket kann den Wert ersetzen.

---

[ru](API-UO-Light) · [en](API-UO-Light-en) · [uk](API-UO-Light-uk) · [de](API-UO-Light-de) · [fr](API-UO-Light-fr) · [it](API-UO-Light-it) · [es](API-UO-Light-es) · [zh-tw](API-UO-Light-zh-tw) · [ja](API-UO-Light-ja) · [ko](API-UO-Light-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
