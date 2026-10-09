# UO.GetStaticArt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ruft ein Bild eines Graphic aus den installierten Grafikdateien Ultima Online ab und gibt es im BMP-Format im Speicher zurück. Nützlich, um Ihre Spielressourcen und Symbolgrößen zu überprüfen, die Pixelfarbe zu lesen und farbige Versionen eines Gegenstands zu vergleichen. Der Befehl selbst öffnet kein Fenster, speichert keine Datei und sucht nicht nach Elementen in der Welt.

## Genaue Syntax

```text
UO.GetStaticArt(ObjType:Any, Hue:Any) -> Any
```

## Parameter

- `ObjType` — Obligatorisch Graphic/type aus Abschnitt static art: Ganzzahl 0..65535, Zeichenfolge mit derselben Nummer oder gespeichertem Namen AddType. Zum Beispiel ist 0x0EED eine Kunst eines Goldstapels. Dies ist nicht die serial des Elements, nicht die map/tile-Koordinate und nicht die Animationsnummer des Körpers. Um die Grafik eines geladenen Elements zu erhalten, übergeben Sie UO.GetType(item), wobei item sein serial ist. Wenn der numerische Wert type außerhalb des Bereichs liegt, wird ein leeres Array erhalten. Ein unbekannter String-Name führt zu einem Konvertierungsfehler.
- `Hue` — Obligatorischer ganzzahliger Farbwert: 0 – Originalfarben der Kunst; Ein positiver Wert ist hue aus den Clientdateien. Numerische Zeichenfolgen sind zulässig, einschließlich des Ergebnisses UO.GetColor(item). Der Wert ist auf den Bereich 0..65535 beschränkt: negativ wird zu 0, zu groß - zu 65535. Hier bedeutet -1 KEINE Farbe. Die PartialHue-Flaggengrafik verwendet teilweise Farbgebung; für andere - vollständig. Das Ergebnis eines bestimmten hue hängt von der geladenen Farbtabelle ab.

## Rückgabewert

Array ist ein eindimensionales Array Integer. Jedes Element 0..255 repräsentiert ein Byte der gesamten BMP-Datei, beginnend mit dem Header. Indizierung mit 0. Es ist kein Boolean, nicht ID, kein Pfad, kein Bitmap-Objekt und kein RGB-Farbarray. Ein leeres Array bedeutet, dass der numerische Wert type ungültig ist, die Grafik fehlt oder die erforderlichen Spieldateien nicht geladen sind. Überprüfen Sie GetArrayLength, bevor Sie den Titel lesen. Ein leeres Array ist nicht gleich der Zahl 0.

## Verhalten

- Es sind genau zwei Argumente erforderlich. Das Lesen erfolgt aus den lokalen Ressourcen des Clients, ohne dass eine Anfrage an den Server gestellt wird. Die Existenz eines Objekts in der Welt ist nicht erforderlich. Für mobile bedeutet eine Zahl von GetType body; Hier adressiert dieselbe Nummer einen anderen Ressourcenabschnitt und liefert kein Bild der Charakteranimation.
- Ergebnisformat: unkomprimiert 24-bit BMP. Bytes [0]=66 und [1]=77 - BM; [2..5] – Größe der gesamten Datei; [10..13] – der Anfang der Pixel, jetzt 54; [14..17] – Größe des DIB-Headers, jetzt 40; [18..21] – Breite; [22..25] – positive Höhe; [26..27] - 1-Ebene; [28..29] - 24-Bit. Multibyte-Zahlen werden als little-endian geschrieben.
- Jedes Pixel belegt drei Bytes in der Reihenfolge B, G, R. Die Zeilen verlaufen von unten nach oben und werden mit null Bytes bis zu einem Vielfachen von 4 aufgefüllt. Stringlänge = Int((width * 3 + 3) / 4) * 4. Für die Koordinaten x, y von der oberen linken Ecke ist der Versatz = 54 + (height - 1 - y) * stride + x * 3. Überprüfen Sie vor dem Zugriff die Grenzen und die Größe des Arrays.
- Die Transparenz der Originalgrafik bleibt nicht erhalten: BMP enthält hier nicht alpha. Der transparente Hintergrund wird schwarz und kann durch das Ergebnis nicht mehr vom ursprünglichen schwarzen Pixel unterschieden werden. Screenshot, Skalierung des Spielfensters, Licht, Sichtweite und Objektkoordinaten sind nicht beteiligt.
- Für jeden Aufruf wird ein Bildarray generiert. Wenn Sie Grafiken mehrmals benötigen, speichern Sie das Ergebnis in einer Variablen und verarbeiten Sie es erneut. Rufen Sie nicht das Laden/Färben für jedes Pixel innerhalb der Schleife auf. Die gleichen Parameter und unveränderten Dateien führen zum gleichen Ergebnis; Es sind nicht unterschiedliche hue erforderlich, um jedes Pixel zu ändern, insbesondere bei PartialHue.
- Ein echter .bmp erfordert eine binäre Ausgabe exakter Bytes ohne Textkodierung. Ein regulärer File.WriteLine oder JsonSave erstellt keinen BMP. Die folgenden Beispiele verarbeiten das Array im Speicher und versprechen nicht das Vorhandensein des nicht vorhandenen File.WriteBytes.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Konvertiert ObjType bis ResolveType, Hue durch numerische Konvertierung. Ruft bridge.GetStaticArt auf.

Jedes byte-Ergebnis wird zu einem Integer innerhalb eines BASIC Array.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticArt

Im Spielstream werden type und die Ressourcenauslastung überprüft. Fügt den Partitionsoffset static art hinzu und liest dann ArtInfo.

Wenn keine Pixel vorhanden sind, wird ein leeres int[] zurückgegeben. Positive width/height werden für den BMP-Header verwendet.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

#### 3. GetStaticArt

Bildet Header für 54-Bytes; begrenzt hue, berücksichtigt PartialHue. Es geht die Zeilen in umgekehrter Reihenfolge durch und schreibt BGR mit Ausrichtung.

Gibt den vollständigen 24-bit BMP als int[] zurück; Pixeltransparenz wird nicht in das Ausgabeformat übernommen.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

Dies ist eine lokale Konvertierung einer Ressource in ein Byte-Array. Weder das Anzeigen des Fensters noch das Speichern auf der Festplatte ist Teil des Befehls.


## Beispiele

### Überprüfen Sie die Symbolgröße, bevor Sie es selbst bearbeiten

```vb
FUNCTION ArtSizeField(bytes, offset)
    # Little-endian DWORD; Aufruf nur für den geprüften Header.
    RETURN bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216
END FUNCTION

SUB Main()
    # 0x0EED - Graphic Gold; 0 - Originalfarbe.
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    IF GetArrayLength(bmp) < 54 THEN
        UO.Print("Gold art is unavailable")
        RETURN
    END IF
    VAR width = ArtSizeField(bmp, 18)
    VAR height = ArtSizeField(bmp, 22)
    # Ihr Raster ist beispielsweise für Bilder mit einer Größe von bis zu 64 x 64 ausgelegt.
    IF width > 64 OR height > 64 THEN
        UO.Print("Use a larger cell for this icon")
        RETURN
    END IF
    UO.Print("Icon fits: " + CStr(width) + " x " + CStr(height))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjType=0x0EED wählt die Ressource aus, Hue=0 belässt die Originalfarben. Das Array wird überprüft, bevor die Offsets 18 und 22 gelesen werden. 64 ist das eigene Limit des Beispiels, kein Befehlslimit.
- ArtSizeField ist eine Benutzerfunktion BASIC, kein Befehl UO. Fügt vier Bytes mit den Gewichtungen 1, 256, 65536, 16777216 hinzu. Das Skript hilft Ihnen bei der Auswahl der Größe Ihrer Zelle. Erzeugt nicht automatisch ein Kaugummi.

### Berechnen Sie die Pixel RGB unter Berücksichtigung der invertierten Zeilen BMP

```vb
FUNCTION ArtPixelRGB(bmp, x, y)
    IF GetArrayLength(bmp) < 54 THEN
        RETURN -1
    END IF
    VAR width = bmp[18] + bmp[19]*256 + bmp[20]*65536 + bmp[21]*16777216
    VAR height = bmp[22] + bmp[23]*256 + bmp[24]*65536 + bmp[25]*16777216
    IF x < 0 OR y < 0 OR x >= width OR y >= height THEN
        RETURN -1
    END IF
    # Int rundet ab; Die Zeile wird auf ein Vielfaches von 4 Bytes aufgefüllt.
    VAR stride = Int((width * 3 + 3) / 4) * 4
    VAR offset = 54 + (height - 1 - y) * stride + x * 3
    IF offset + 2 >= GetArrayLength(bmp) THEN
        RETURN -1
    END IF
    # In BMP lautet die Reihenfolge BGR und das Ergebnis der Funktion ist die Zahl 0xRRGGBB.
    RETURN bmp[offset+2]*65536 + bmp[offset+1]*256 + bmp[offset]
END FUNCTION

SUB Main()
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    VAR rgb = ArtPixelRGB(bmp, 0, 0)
    IF rgb < 0 THEN
        UO.Print("No pixel at this position")
        RETURN
    END IF
    IF rgb = 0 THEN
        UO.Print("Black pixel: may also be the original transparent background")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetStaticArt gibt BMP zurück; ArtPixelRGB ist eine separate Beispielfunktion für dieses Format. x=0,y=0 bedeutet das obere linke Pixel des Bildes, nicht die Weltkoordinaten. Aufgrund der Reihenfolge der Leitungen von unten nach oben ist der Ersatz height-1-y erforderlich.
- Die Funktion gibt RGB Integer 0..16777215 zurück und verwendet -1 nur als Indikator für das Fehlen eines Pixels. Schwarz 0 ist eine gültige Farbe, nicht False und kein Fehler. Daher wird die Prüfung IF rgb < 0 von IF rgb = 0 getrennt.

### Vergleichen Sie das Original und die gemalte Version desselben Kunstwerks

```vb
SUB Main()
    # Wir laden zwei Arrays einmal und nicht innerhalb einer Schleife.
    VAR original = UO.GetStaticArt(0x1F03, 0)
    VAR colored = UO.GetStaticArt(0x1F03, 0x0044)
    VAR size = GetArrayLength(original)
    IF size < 54 OR size <> GetArrayLength(colored) THEN
        UO.Print("Cannot compare these art resources")
        RETURN
    END IF
    VAR changed = 0
    # Wir überspringen den Titel; Bilddaten vergleichen.
    FOR offset = 54 TO size - 1
        IF original[offset] <> colored[offset] THEN
            changed = changed + 1
        END IF
    NEXT
    IF changed = 0 THEN
        UO.Print("This hue did not change the exported bytes")
    ELSE
        UO.Print("Changed color bytes: " + CStr(changed))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x1F03 - Graphic Roben; 0 und 0x0044 – originales und ausgewähltes hue. Der gleiche Graphic ergibt die gleichen Abmessungen. Wenn das Ergebnis leer ist, beginnt der Vergleich nicht.
- changed zählt verschiedene Bytes von Farbkanälen, nicht Objekte oder die Anzahl der Pixel. Ein Pixel kann bis zu drei Bytes verändern. PartialHue, Farbtabelle und Originalfarben können Teile oder das gesamte Bild gleich lassen; Dies ist kein Beweis für einen Teamfehler.

---

[ru](API-UO-GetStaticArt) · [en](API-UO-GetStaticArt-en) · [uk](API-UO-GetStaticArt-uk) · [de](API-UO-GetStaticArt-de) · [fr](API-UO-GetStaticArt-fr) · [it](API-UO-GetStaticArt-it) · [es](API-UO-GetStaticArt-es) · [zh-tw](API-UO-GetStaticArt-zh-tw) · [ja](API-UO-GetStaticArt-ja) · [ko](API-UO-GetStaticArt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
