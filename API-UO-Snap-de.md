# UO.Snap

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Speichert einen Schnappschuss des Grafikfensters des Clients.

## Genaue Syntax

```text
UO.Snap() -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
```

## Parameter

- `name` — Optionaler Dateiname. .jpg/.jpeg wählt JPEG aus, andere/keine – PNG. Verzeichnisse aus dem Namen werden entfernt; Es wird nur der Basisname verwendet.
- `file` — Optionaler Dateiname. .jpg/.jpeg wählt JPEG aus, andere/keine – PNG. Verzeichnisse aus dem Namen werden entfernt; Es wird nur der Basisname verwendet.
- `quality` — Optional Integer, Standard 100, beschränkt auf 1..100. Betrifft JPEG; PNG verwendet nicht lossy quality.
- `includeUI` — Optional Boolean, Standard TRUE. FALSE zeichnet Welt/Beleuchtung ohne UI.

## Rückgabewert

Integer Boolean: 1 – Bilddatei gespeichert, 0 – Aufnahme-/Schreibfehler. Ohne Grafikfenster gibt RequireGameView vor TakeScreenshot einen Fehler aus.

## Verhalten

- TakeScreenshot schreibt in ExecutablePath/Data/Client/Screenshots, löscht ungültige Namenszeichen, wählt automatisch einen Namen nach Datum aus, wenn dieser leer ist, fügt _2/_3 hinzu, wenn eine Datei vorhanden ist. Ein beliebiger absoluter Pfad wird nicht verwendet.
- Von UI lautet backbuffer; Ohne UI wird RenderTarget2D erstellt und die Welt gerendert. JPEG setzt FNA_GRAPHICS_JPEG_SAVE_QUALITY vorübergehend mit Wiederherstellung; PNG SaveAsPng. Fehler innerhalb von TakeScreenshot werden protokolliert und als 0 angegeben.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Snap

Speichert einen Schnappschuss des Grafikfensters des Clients.

TakeScreenshot schreibt in ExecutablePath/Data/Client/Screenshots, löscht ungültige Namenszeichen, wählt automatisch einen Namen nach Datum aus, wenn dieser leer ist, fügt _2/_3 hinzu, wenn eine Datei vorhanden ist. Ein beliebiger absoluter Pfad wird nicht verwendet.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Snap`.

#### 2. Snap

TakeScreenshot schreibt in ExecutablePath/Data/Client/Screenshots, löscht ungültige Namenszeichen, wählt automatisch einen Namen nach Datum aus, wenn dieser leer ist, fügt _2/_3 hinzu, wenn eine Datei vorhanden ist. Ein beliebiger absoluter Pfad wird nicht verwendet.

Von UI lautet backbuffer; Ohne UI wird RenderTarget2D erstellt und die Welt gerendert. JPEG setzt FNA_GRAPHICS_JPEG_SAVE_QUALITY vorübergehend mit Wiederherstellung; PNG SaveAsPng. Fehler innerhalb von TakeScreenshot werden protokolliert und als 0 angegeben.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Snap`.

#### 3. TakeScreenshot

Von UI lautet backbuffer; Ohne UI wird RenderTarget2D erstellt und die Welt gerendert. JPEG setzt FNA_GRAPHICS_JPEG_SAVE_QUALITY vorübergehend mit Wiederherstellung; PNG SaveAsPng. Fehler innerhalb von TakeScreenshot werden protokolliert und als 0 angegeben.

Integer Boolean: 1 – Bilddatei gespeichert, 0 – Aufnahme-/Schreibfehler. Ohne Grafikfenster gibt RequireGameView vor TakeScreenshot einen Fehler aus.

Projektquelle: `src/ClassicUO.Client/GameController.cs`; Funktion `TakeScreenshot`.

Von UI lautet backbuffer; Ohne UI wird RenderTarget2D erstellt und die Welt gerendert. JPEG setzt FNA_GRAPHICS_JPEG_SAVE_QUALITY vorübergehend mit Wiederherstellung; PNG SaveAsPng. Fehler innerhalb von TakeScreenshot werden protokolliert und als 0 angegeben.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Speichert einen Schnappschuss des Grafikfensters des Clients.
#
# Integer Boolean: 1 – Bilddatei gespeichert, 0 – Erfassungs-/Schreibfehler. Ohne Grafikfenster
# RequireGameView löst einen Fehler vor TakeScreenshot aus.

Sub Main()
    # Speichert einen Schnappschuss des Grafikfensters des Clients.

    # Speichert einen Schnappschuss des Grafikfensters des Clients.
    UO.Print(UO.Snap())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Speichert einen Schnappschuss des Grafikfensters des Clients.

### Explizite Option

```vb
# Explizite Option
#
# Speichert einen Schnappschuss des Grafikfensters des Clients.
#
# Integer Boolean: 1 – Bilddatei gespeichert, 0 – Erfassungs-/Schreibfehler. Ohne Grafikfenster
# RequireGameView löst einen Fehler vor TakeScreenshot aus.

Sub Main()
    # TakeScreenshot schreibt in ExecutablePath/Data/Client/Screenshots und löscht ungültige Zeichen
    # Name, wählt automatisch einen Namen nach Datum aus, wenn er leer ist, fügt _2/_3 hinzu, wenn eine Datei vorhanden ist.
    # Ein beliebiger absoluter Pfad wird nicht verwendet.

    # TakeScreenshot schreibt in ExecutablePath/Data/Client/Screenshots, löscht ungültige Namenszeichen, wählt automatisch einen Namen nach Datum aus, wenn dieser leer ist, fügt _2/_3 hinzu, wenn eine Datei vorhanden ist. Ein beliebiger absoluter Pfad wird nicht verwendet.
    UO.Print(UO.Snap("manual-example.jpg", 85))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- TakeScreenshot schreibt in ExecutablePath/Data/Client/Screenshots, löscht ungültige Namenszeichen, wählt automatisch einen Namen nach Datum aus, wenn dieser leer ist, fügt _2/_3 hinzu, wenn eine Datei vorhanden ist. Ein beliebiger absoluter Pfad wird nicht verwendet.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Speichert einen Schnappschuss des Grafikfensters des Clients.
#
# Integer Boolean: 1 – Bilddatei gespeichert, 0 – Erfassungs-/Schreibfehler. Ohne Grafikfenster
# RequireGameView löst einen Fehler vor TakeScreenshot aus.

Sub Main()
    # Von UI lautet backbuffer; Ohne UI wird RenderTarget2D erstellt und die Welt gerendert. JPEG wird vorübergehend eingestellt
    # FNA_GRAPHICS_JPEG_SAVE_QUALITY mit Restaurierung; PNG SaveAsPng. Fehler in TakeScreenshot
    # loggen Sie sich ein und geben Sie 0 ein.

    # Von UI lautet backbuffer; Ohne UI wird RenderTarget2D erstellt und die Welt gerendert. JPEG setzt FNA_GRAPHICS_JPEG_SAVE_QUALITY vorübergehend mit Wiederherstellung; PNG SaveAsPng. Fehler innerhalb von TakeScreenshot werden protokolliert und als 0 angegeben.
    UO.Print(UO.Snap("manual-world.png", 100, False))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Von UI lautet backbuffer; Ohne UI wird RenderTarget2D erstellt und die Welt gerendert. JPEG setzt FNA_GRAPHICS_JPEG_SAVE_QUALITY vorübergehend mit Wiederherstellung; PNG SaveAsPng. Fehler innerhalb von TakeScreenshot werden protokolliert und als 0 angegeben.

---

[ru](API-UO-Snap) · [en](API-UO-Snap-en) · [uk](API-UO-Snap-uk) · [de](API-UO-Snap-de) · [fr](API-UO-Snap-fr) · [it](API-UO-Snap-it) · [es](API-UO-Snap-es) · [zh-tw](API-UO-Snap-zh-tw) · [ja](API-UO-Snap-ja) · [ko](API-UO-Snap-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
