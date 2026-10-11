[Українська](API-UO-GetStaticArt) · [Русский](RU-API-UO-GetStaticArt) · [English](EN-API-UO-GetStaticArt) · [Deutsch](DE-API-UO-GetStaticArt) · [Français](FR-API-UO-GetStaticArt) · [Italiano](IT-API-UO-GetStaticArt) · [Español](ES-API-UO-GetStaticArt) · [繁體中文](ZH-TW-API-UO-GetStaticArt) · [日本語](JA-API-UO-GetStaticArt) · [한국어](KO-API-UO-GetStaticArt)

# UO.GetStaticArt

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetStaticArt(object? arg0, object? arg1);
```

Ruft ein einzelnes Grafikbild aus den installierten Ultima Online-Grafikdateien ab und gibt es im BMP-Format im Speicher zurück. Nützlich, um Ihre Spielressourcen und Symbolgrößen zu überprüfen, die Pixelfarbe zu lesen und farbige Versionen eines Gegenstands zu vergleichen. Der Befehl selbst öffnet kein Fenster, speichert keine Datei und sucht nicht nach Elementen in der Welt.

## Parameter

- `ObjType` – Obligatorische Grafik/type aus dem Abschnitt „Statische Kunst“: Ganzzahl 0..65535, eine Zeichenfolge mit dieser Nummer oder ein gespeicherter Name AddType. Zum Beispiel ist 0x0EED eine Kunst für einen Stapel Gold. Dabei handelt es sich nicht um die serial, die Karten-/Kachelkoordinate oder die Körperanimationsnummer des Elements. Um die Grafik eines geladenen Elements zu erhalten, übergeben Sie UO.GetType(item), wobei das Element sein serial ist. Wenn der numerische Wert type außerhalb des Bereichs liegt, ist das Ergebnis ein leeres Array. Ein unbekannter String-Name führt zu einem Konvertierungsfehler.
- `Hue` – Obligatorischer ganzzahliger Farbwert: 0 – Originalfarben des Kunstwerks; Ein positiver Wert ist hue aus den Client-Dateien. Numerische Zeichenfolgen sind akzeptabel, einschließlich des Ergebnisses UO.GetColor(item). Der Wert ist auf den Bereich 0..65535 begrenzt: negativ wird zu 0, zu groß wird zu 65535. Hier bedeutet -1 KEINE Farbe. Die PartialHue-Flaggengrafik verwendet teilweise Farbgebung; für andere - vollständig. Das Ergebnis eines bestimmten hue hängt von der geladenen Farbtabelle ab.

## Rückgabewert

Array ist ein eindimensionales Array int, jedes Element 0..255 repräsentiert ein Byte der vollständigen BMP-Datei, beginnend mit dem Header. Indizierung mit 0. Es ist nicht bool, nicht ID, kein Pfad, kein Bitmap-Objekt und kein Farbarray RGB. Ein leeres Array bedeutet, dass die Zahl type ungültig ist, die Grafik fehlt oder die erforderlichen Spieldateien nicht geladen sind. Bevor Sie den Titel lesen, überprüfen Sie ArrayLength; Das leere Array ist nicht gleich der Zahl 0.

## Verhalten

- Es sind genau zwei Argumente erforderlich. Das Lesen erfolgt aus den lokalen Ressourcen des Clients, ohne dass eine Anfrage an den Server gestellt wird. Die Existenz eines Objekts in der Welt ist nicht erforderlich. Für mobile bedeutet eine Zahl aus GetType body; Hier adressiert dieselbe Nummer einen anderen Ressourcenabschnitt und liefert kein Bild der Charakteranimation.
- Ergebnisformat: unkomprimiertes 24-Bit BMP. Bytes [0]=66 und [1]=77 - BM; [2..5] – Größe der gesamten Datei; [10..13] – der Anfang der Pixel, jetzt 54; [14..17] – Größe des DIB-Headers, jetzt 40; [18..21] – Breite; [22..25] – positive Höhe; [26..27] - 1 Ebene; [28..29] - 24 Bit. Multibyte-Zahlen werden in Little-Endian geschrieben.
- Jedes Pixel belegt drei Bytes in der Reihenfolge B, G, R. Die Zeilen verlaufen von unten nach oben und werden mit null Bytes bis zu einem Vielfachen von 4 aufgefüllt. Stringlänge = Int((width * 3 + 3) / 4) * 4. Für XY-Koordinaten von der oberen linken Ecke aus gilt: Versatz = 54 + (Höhe – 1 – y) * Schritt + x * 3. Überprüfen Sie vor dem Zugriff die Grenzen und die Größe des Arrays.
- Die Transparenz der Originalgrafik bleibt nicht erhalten: BMP enthält hier kein Alpha. Der transparente Hintergrund wird schwarz und kann durch das Ergebnis nicht mehr vom ursprünglichen schwarzen Pixel unterschieden werden. Screenshot, Skalierung des Spielfensters, Licht, Sichtweite und Objektkoordinaten sind nicht beteiligt.
- Für jeden Aufruf wird ein Bildarray generiert. Wenn Sie Grafiken mehrmals benötigen, speichern Sie das Ergebnis in einer Variablen und verarbeiten Sie es erneut. Rufen Sie nicht das Laden/Färben für jedes Pixel innerhalb der Schleife auf. Die gleichen Parameter und unveränderten Dateien führen zum gleichen Ergebnis; Verschiedene hue sind nicht erforderlich, um jedes Pixel zu ändern, insbesondere bei PartialHue.
- Eine echte .bmp-Datei benötigt eine binäre Ausgabe der genauen Bytes ohne Textkodierung. Eine reguläre Datei.WriteLine oder JsonSave erstellt kein BMP. Die folgenden Beispiele verarbeiten das Array im Speicher und versprechen nicht das Vorhandensein einer nicht vorhandenen Datei.WriteBytes.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Überprüfen Sie die Symbolgröße, bevor Sie es selbst bearbeiten – direktes Skript

**Parameter und Ablauf:**

- ObjType=0x0EED wählt die Ressource aus, Hue=0 belässt die Originalfarben. Das Array wird überprüft, bevor die Offsets 18 und 22 gelesen werden. 64 ist die eigene Grenze des Beispiels, keine Befehlsgrenze.
- ArtSizeField ist eine benutzerdefinierte Funktion C#, kein UO-Befehl. Fügt vier Bytes mit den Gewichtungen 1, 256, 65536, 16777216 hinzu. Das Skript hilft Ihnen bei der Auswahl der Größe Ihrer Zelle. Erzeugt nicht automatisch ein Kaugummi.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Berechnen Sie RGB eines Pixels unter Berücksichtigung der invertierten Linien BMP – Skriptfunktion

**Parameter und Ablauf:**

- GetStaticArt gibt BMP zurück; ArtPixelRGB ist eine separate Beispielfunktion für dieses Format. x=0,y=0 bedeutet das obere linke Pixel des Bildes, nicht die Weltkoordinaten. Der Ersatz height-1-y ist aufgrund der Reihenfolge der Zeilen von unten nach oben erforderlich.
- Die Funktion gibt RGB int 0..16777215 zurück und verwendet -1 nur als Indikator für das Fehlen eines Pixels. Schwarz 0 ist eine gültige Farbe, nicht false und kein Fehler. Daher ist der Test für rgb < 0 getrennt vom Test für rgb = 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vergleichen Sie Original- und Farbversionen derselben Kunst-Skript-Klasse

**Parameter und Ablauf:**

- 0x1F03 – Grafische Roben; 0 und 0x0044 sind die ursprünglichen und ausgewählten hue. Die gleiche Grafik ergibt die gleichen Abmessungen. Wenn das Ergebnis leer ist, beginnt der Vergleich nicht.
- Geändert zählt verschiedene Bytes von Farbkanälen, nicht Objekte oder die Anzahl der Pixel. Ein Pixel kann bis zu drei Bytes verändern. PartialHue, Farbtabelle und Originalfarben können Teile oder das gesamte Bild gleich lassen; Dies ist kein Beweis für einen Teamfehler.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
