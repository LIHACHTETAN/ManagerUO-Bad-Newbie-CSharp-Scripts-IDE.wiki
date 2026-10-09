# RGB

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Verpackt drei Farbkomponenten in einem kompatiblen Ganzen TColor.

## Genaue Syntax

```text
RGB(red:Integer, green:Integer, blue:Integer) -> Integer
```

## Parameter

- `red` — Rote Komponente 0..255; Das Verlassen der Reichweite ist begrenzt.
- `green` — Grüne Komponente 0..255; Das Verlassen der Reichweite ist begrenzt.
- `blue` — Blaue Komponente 0..255; Das Verlassen der Reichweite ist begrenzt.

## Rückgabewert

Integer — red | green<<8 | blue<<16, also 0x00BBGGRR. Dies ist kein Palettenindex UO hue; Übergeben Sie es nicht anstelle von hue an Befehle, die auf eine Palette warten.

## Verhalten

- Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden.
- Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. BasicRgb

Verpackt drei Farbkomponenten in einem kompatiblen Ganzen TColor. Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden. Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

```csharp
private static int BasicRgb(int red, int green, int blue)
            => Math.Max(0, Math.Min(255, red))
                | (Math.Max(0, Math.Min(255, green)) << 8)
                | (Math.Max(0, Math.Min(255, blue)) << 16);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicRgb`.

Ergebnis des externen Befehls: Integer - red | green<<8 | blue<<16, also 0x00BBGGRR. Dies ist kein Palettenindex UO hue; Übergeben Sie es nicht anstelle von hue an Befehle, die auf eine Palette warten.


## Beispiele

### Rote Kartenfigur

```vb
# Rote Kartenfigur
#
# Verpackt drei Farbkomponenten in einem kompatiblen Ganzen TColor.
#
# Integer — red | green<<8 | blue<<16, also 0x00BBGGRR. Dies ist kein Palettenindex UO hue;
# Übergeben Sie es nicht anstelle von hue an Befehle, die auf eine Palette warten.

SUB Main()
    # red=255, green=0, blue=0. Rot wird im Low-Byte gespeichert.
    # Erwartetes Ergebnis: 255. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

    # red=255, green=0, blue=0. Rot wird im Low-Byte gespeichert.
    VAR result = RGB(255,0,0)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- red=255, green=0, blue=0. Rot wird im Low-Byte gespeichert.
- Erwartetes Ergebnis: 255. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

### Blau in hex

```vb
# Blau in hex
#
# Verpackt drei Farbkomponenten in einem kompatiblen Ganzen TColor.
#
# Integer — red | green<<8 | blue<<16, also 0x00BBGGRR. Dies ist kein Palettenindex UO hue;
# Übergeben Sie es nicht anstelle von hue an Befehle, die auf eine Palette warten.

SUB Main()
    # Blau befindet sich im höchsten der drei Farbbytes.
    # Erwartetes Ergebnis: Zeichenfolge FF0000. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur.

    # Blau befindet sich im höchsten der drei Farbbytes.
    VAR result = Hex(RGB(0,0,255))
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Blau befindet sich im höchsten der drei Farbbytes.
- Erwartetes Ergebnis: Zeichenfolge FF0000. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Begrenzen Sie ungültige Komponenten

```vb
# Begrenzen Sie ungültige Komponenten
#
# Verpackt drei Farbkomponenten in einem kompatiblen Ganzen TColor.
#
# Integer — red | green<<8 | blue<<16, also 0x00BBGGRR. Dies ist kein Palettenindex UO hue;
# Übergeben Sie es nicht anstelle von hue an Befehle, die auf eine Palette warten.

SUB Main()
    # Rot ist auf 255 beschränkt, Grün auf 0, Blau bleibt 0.
    # Erwartetes Ergebnis: 255. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

    # Rot ist auf 255 beschränkt, Grün auf 0, Blau bleibt 0.
    VAR result = RGB(300,-10,0)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Rot ist auf 255 beschränkt, Grün auf 0, Blau bleibt 0.
- Erwartetes Ergebnis: 255. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

---

[ru](API-RGB) · [en](API-RGB-en) · [uk](API-RGB-uk) · [de](API-RGB-de) · [fr](API-RGB-fr) · [it](API-RGB-it) · [es](API-RGB-es) · [zh-tw](API-RGB-zh-tw) · [ja](API-RGB-ja) · [ko](API-RGB-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
