# UO.Morph

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert lokal graphic des aktuellen Zeichens.

## Genaue Syntax

```text
UO.Morph(type:Integer) -> Unit
UO.Morph(type:String) -> Unit
```

## Parameter

- `type` — Integer body graphic oder die Zeichenfolge type, aufgelöst durch ResolveType. 0 stellt graphic wieder her, das während des ersten Morph gespeichert wurde; eine Zahl ungleich Null wird auf ushort reduziert.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.Morph ohne Player ändert nichts. Der erste Aufruf speichert _originalGraphic und weist dann Player.Graphic zu. Runtime aktualisiert ticksAnim=Timer, auch wenn Player fehlt.
- Dies ist ein lokales Erscheinungsbild, keine Servertransformation oder eine Änderung der Rasse/verfügbaren Fähigkeiten. Werte außerhalb von ushort werden von dieser bridge-Funktion nicht überprüft und in 16-Bits umgewandelt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Morph

Ändert lokal graphic des aktuellen Zeichens.

Bridge.Morph ohne Player ändert nichts. Der erste Aufruf speichert _originalGraphic und weist dann Player.Graphic zu. Runtime aktualisiert ticksAnim=Timer, auch wenn Player fehlt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Morph`.

#### 2. Morph

Bridge.Morph ohne Player ändert nichts. Der erste Aufruf speichert _originalGraphic und weist dann Player.Graphic zu. Runtime aktualisiert ticksAnim=Timer, auch wenn Player fehlt.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Morph`.

Dies ist ein lokales Erscheinungsbild, keine Servertransformation oder eine Änderung der Rasse/verfügbaren Fähigkeiten. Werte außerhalb von ushort werden von dieser bridge-Funktion nicht überprüft und in 16-Bits umgewandelt.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Ändert lokal graphic des aktuellen Zeichens.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert lokal graphic des aktuellen Zeichens.

    # Ändert lokal graphic des aktuellen Zeichens.
    UO.Morph("0x0190")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert lokal graphic des aktuellen Zeichens.

### Explizite Option

```vb
# Explizite Option
#
# Ändert lokal graphic des aktuellen Zeichens.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.Morph ohne Player ändert nichts. Beim ersten Aufruf speichert es dann _originalGraphic
    # weist Player.Graphic zu. Runtime aktualisiert ticksAnim=Timer, auch wenn Player fehlt.

    # Bridge.Morph ohne Player ändert nichts. Der erste Aufruf speichert _originalGraphic und weist dann Player.Graphic zu. Runtime aktualisiert ticksAnim=Timer, auch wenn Player fehlt.
    UO.Morph(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.Morph ohne Player ändert nichts. Der erste Aufruf speichert _originalGraphic und weist dann Player.Graphic zu. Runtime aktualisiert ticksAnim=Timer, auch wenn Player fehlt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Ändert lokal graphic des aktuellen Zeichens.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Dies ist ein lokales Erscheinungsbild, keine Servertransformation oder eine Änderung der Rasse/verfügbaren Fähigkeiten.
    # Werte außerhalb von ushort werden von dieser bridge-Funktion nicht überprüft und in 16-Bits umgewandelt.

    # Dies ist ein lokales Erscheinungsbild, keine Servertransformation oder eine Änderung der Rasse/verfügbaren Fähigkeiten. Werte außerhalb von ushort werden von dieser bridge-Funktion nicht überprüft und in 16-Bits umgewandelt.
    UO.Morph("0x0190")
    UO.Wait(500)
    UO.Morph(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Dies ist ein lokales Erscheinungsbild, keine Servertransformation oder eine Änderung der Rasse/verfügbaren Fähigkeiten. Werte außerhalb von ushort werden von dieser bridge-Funktion nicht überprüft und in 16-Bits umgewandelt.

---

[ru](API-UO-Morph) · [en](API-UO-Morph-en) · [uk](API-UO-Morph-uk) · [de](API-UO-Morph-de) · [fr](API-UO-Morph-fr) · [it](API-UO-Morph-it) · [es](API-UO-Morph-es) · [zh-tw](API-UO-Morph-zh-tw) · [ja](API-UO-Morph-ja) · [ko](API-UO-Morph-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
