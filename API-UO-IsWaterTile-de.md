# UO.IsWaterTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

## Genaue Syntax

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

## Parameter

- `x` — Integer X Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.
- `y` — Integer Y Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.

## Rückgabewert

Integer Boolean: 1 – ein Objekt, das der Bedingung entspricht, wurde gefunden; 0 – es gibt kein solches Objekt oder die Zelle/Karte ist nicht zugänglich.

## Verhalten

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsWaterTile: Land mit TileData.IsWet oder ein Objekt mit einem gültigen static graphic und dem Flag IsWet.
- Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. IsWaterTile

Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsWaterTile: Land mit TileData.IsWet oder ein Objekt mit einem gültigen static graphic und dem Flag IsWet.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `IsWaterTile`.

#### 2. IsWaterTile

AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsWaterTile: Land mit TileData.IsWet oder ein Objekt mit einem gültigen static graphic und dem Flag IsWet.

Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsWaterTile`.

#### 3. AnyTileAt

Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

Integer Boolean: 1 – ein Objekt, das der Bedingung entspricht, wurde gefunden; 0 – es gibt kein solches Objekt oder die Zelle/Karte ist nicht zugänglich.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `AnyTileAt`.

Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.
#
# Integer Boolean: 1 – ein Objekt, das der Bedingung entspricht, wurde gefunden; 0 - es gibt kein solches Objekt oder
# Handy/Karte nicht verfügbar.

Sub Main()
    # Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

    # Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.
    UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

### Explizite Option

```vb
# Explizite Option
#
# Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.
#
# Integer Boolean: 1 – ein Objekt, das der Bedingung entspricht, wurde gefunden; 0 - es gibt kein solches Objekt oder
# Handy/Karte nicht verfügbar.

Sub Main()
    # AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsWaterTile: Land mit TileData.IsWet
    # oder ein Objekt mit einem gültigen static graphic und Flag IsWet.

    # AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsWaterTile: Land mit TileData.IsWet oder ein Objekt mit einem gültigen static graphic und dem Flag IsWet.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsWaterTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsWaterTile: Land mit TileData.IsWet oder ein Objekt mit einem gültigen static graphic und dem Flag IsWet.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.
#
# Integer Boolean: 1 – ein Objekt, das der Bedingung entspricht, wurde gefunden; 0 - es gibt kein solches Objekt oder
# Handy/Karte nicht verfügbar.

Sub Main()
    # Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource,
    # Passierbarkeit, Reichweite oder Servererlaubnis für das Mining.

    # Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.
    Dim x = UO.GetX()
    Dim y = UO.GetY()
    Dim before = UO.IsWaterTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsWaterTile(x, y))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

---

[ru](API-UO-IsWaterTile) · [en](API-UO-IsWaterTile-en) · [uk](API-UO-IsWaterTile-uk) · [de](API-UO-IsWaterTile-de) · [fr](API-UO-IsWaterTile-fr) · [it](API-UO-IsWaterTile-it) · [es](API-UO-IsWaterTile-es) · [zh-tw](API-UO-IsWaterTile-zh-tw) · [ja](API-UO-IsWaterTile-ja) · [ko](API-UO-IsWaterTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
