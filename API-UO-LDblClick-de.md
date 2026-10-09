# UO.LDblClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Synthetisiert einen doppelten Mausklick: linke Taste.

## Genaue Syntax

```text
UO.LDblClick(x:Integer, y:Integer) -> Unit
```

## Parameter

- `x` — Integer X in Fensterpixeln ClassicUO, keine Weltkoordinate.
- `y` — Integer Y in Fensterpixeln ClassicUO, keine Weltkoordinate.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton down/up zweimal. Zwischen Doppelklicks gibt es keine Pause.
- Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. LDblClick

Synthetisiert einen doppelten Mausklick: linke Taste.

Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton down/up zweimal. Zwischen Doppelklicks gibt es keine Pause.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `LDblClick`.

#### 2. LDblClick

Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton down/up zweimal. Zwischen Doppelklicks gibt es keine Pause.

Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `LDblClick`.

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
# Synthetisiert einen doppelten Mausklick: linke Taste.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Synthetisiert einen doppelten Mausklick: linke Taste.

    # Synthetisiert einen doppelten Mausklick: linke Taste.
    UO.LDblClick(100, 100)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Synthetisiert einen doppelten Mausklick: linke Taste.

### Explizite Option

```vb
# Explizite Option
#
# Synthetisiert einen doppelten Mausklick: linke Taste.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann zwei
    # mal MouseButton down/up. Zwischen Doppelklicks gibt es keine Pause.

    # Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton down/up zweimal. Zwischen Doppelklicks gibt es keine Pause.
    Dim x = 120
    Dim y = 140
    UO.LDblClick(x, y)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton down/up zweimal. Zwischen Doppelklicks gibt es keine Pause.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Synthetisiert einen doppelten Mausklick: linke Taste.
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
    UO.LDblClick(x, y)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

---

[ru](API-UO-LDblClick) · [en](API-UO-LDblClick-en) · [uk](API-UO-LDblClick-uk) · [de](API-UO-LDblClick-de) · [fr](API-UO-LDblClick-fr) · [it](API-UO-LDblClick-it) · [es](API-UO-LDblClick-es) · [zh-tw](API-UO-LDblClick-zh-tw) · [ja](API-UO-LDblClick-ja) · [ko](API-UO-LDblClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
