# UO.RClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Synthetisiert einen einzelnen Mausklick: rechte Maustaste.

## Genaue Syntax

```text
UO.RClick(x:Integer, y:Integer) -> Unit
```

## Parameter

- `x` — Integer X in Fensterpixeln ClassicUO, keine Weltkoordinate.
- `y` — Integer Y in Fensterpixeln ClassicUO, keine Weltkoordinate.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann einmal MouseButton down/up. Zwischen Doppelklicks gibt es keine Pause.
- Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. RClick

Synthetisiert einen einzelnen Mausklick: rechte Maustaste.

Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann einmal MouseButton down/up. Zwischen Doppelklicks gibt es keine Pause.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `RClick`.

#### 2. RClick

Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann einmal MouseButton down/up. Zwischen Doppelklicks gibt es keine Pause.

Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RClick`.

#### 3. WarpMouse

Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WarpMouse`.

#### 4. RequireGameInput

Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequireGameInput`.

Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Synthetisiert einen einzelnen Mausklick: rechte Maustaste.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Synthetisiert einen einzelnen Mausklick: rechte Maustaste.

    # Synthetisiert einen einzelnen Mausklick: rechte Maustaste.
    UO.RClick(100, 100)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Synthetisiert einen einzelnen Mausklick: rechte Maustaste.

### Explizite Option

```vb
# Explizite Option
#
# Synthetisiert einen einzelnen Mausklick: rechte Maustaste.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann eins
    # mal MouseButton down/up. Zwischen Doppelklicks gibt es keine Pause.

    # Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann einmal MouseButton down/up. Zwischen Doppelklicks gibt es keine Pause.
    Dim x = 120
    Dim y = 140
    UO.RClick(x, y)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann einmal MouseButton down/up. Zwischen Doppelklicks gibt es keine Pause.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Synthetisiert einen einzelnen Mausklick: rechte Maustaste.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls wirft RequireGameInput
    # InvalidOperationException. user32 mouse_event ist auf Windows verfügbar. Schaltfläche/Objekt unter Punkt
    # hängt von der aktuellen Schnittstelle ab.

    # Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.
    ClickAt(100, 100)
End Sub

Sub ClickAt(x, y)
    # x/y – Fensterpixel, legen Sie einen geeigneten Punkt fest
    UO.RClick(x, y)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

---

[ru](API-UO-RClick) · [en](API-UO-RClick-en) · [uk](API-UO-RClick-uk) · [de](API-UO-RClick-de) · [fr](API-UO-RClick-fr) · [it](API-UO-RClick-it) · [es](API-UO-RClick-es) · [zh-tw](API-UO-RClick-zh-tw) · [ja](API-UO-RClick-ja) · [ko](API-UO-RClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
