# UO.RDblClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Synthetisiert einen doppelten Mausklick: rechte Maustaste.

## Genaue Syntax

```text
UO.RDblClick(x:Integer, y:Integer) -> Unit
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

#### 1. RDblClick

Synthetisiert einen doppelten Mausklick: rechte Maustaste.

Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton down/up zweimal. Zwischen Doppelklicks gibt es keine Pause.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `RDblClick`.

#### 2. RDblClick

Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton down/up zweimal. Zwischen Doppelklicks gibt es keine Pause.

Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RDblClick`.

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
# Synthetisiert einen doppelten Mausklick: rechte Maustaste.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Synthetisiert einen doppelten Mausklick: rechte Maustaste.

    # Synthetisiert einen doppelten Mausklick: rechte Maustaste.
    UO.RDblClick(100, 100)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Synthetisiert einen doppelten Mausklick: rechte Maustaste.

### Explizite Option

```vb
# Explizite Option
#
# Synthetisiert einen doppelten Mausklick: rechte Maustaste.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann zwei
    # mal MouseButton down/up. Zwischen Doppelklicks gibt es keine Pause.

    # Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton down/up zweimal. Zwischen Doppelklicks gibt es keine Pause.
    Dim x = 120
    Dim y = 140
    UO.RDblClick(x, y)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton down/up zweimal. Zwischen Doppelklicks gibt es keine Pause.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Synthetisiert einen doppelten Mausklick: rechte Maustaste.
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
    UO.RDblClick(x, y)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Erfordert ein geöffnetes Grafikfenster ClassicUO mit Eingabefokus; andernfalls löst RequireGameInput InvalidOperationException aus. user32 mouse_event ist auf Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

---

[ru](API-UO-RDblClick) · [en](API-UO-RDblClick-en) · [uk](API-UO-RDblClick-uk) · [de](API-UO-RDblClick-de) · [fr](API-UO-RDblClick-fr) · [it](API-UO-RDblClick-it) · [es](API-UO-RDblClick-es) · [zh-tw](API-UO-RDblClick-zh-tw) · [ja](API-UO-RDblClick-ja) · [ko](API-UO-RDblClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
