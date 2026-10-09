# UO.IsMineTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

## Genaue Syntax

```text
UO.IsMineTile(x:Any, y:Any) -> Integer
```

## Parameter

- `x` — Integer X Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.
- `y` — Integer Y Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.

## Rückgabewert

Integer Boolean: 1 – ein Objekt, das der Bedingung entspricht, wurde gefunden; 0 – es gibt kein solches Objekt oder die Zelle/Karte ist nicht zugänglich.

## Verhalten

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsMineTile: Static/Multi mit StaticFilters.IsRock oder einem Namen, der cave, mountain oder rock enthält, unterscheidet nicht zwischen Groß- und Kleinschreibung.
- Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. IsMineTile

Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsMineTile: Static/Multi mit StaticFilters.IsRock oder einem Namen, der cave, mountain oder rock enthält, unterscheidet nicht zwischen Groß- und Kleinschreibung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `IsMineTile`.

#### 2. IsMineTile

AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsMineTile: Static/Multi mit StaticFilters.IsRock oder einem Namen, der cave, mountain oder rock enthält, unterscheidet nicht zwischen Groß- und Kleinschreibung.

Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsMineTile`.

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
    UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()))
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
    # AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Zustand IsMineTile: Static/Multi mit
    # Bei StaticFilters.IsRock oder einem Namen, der cave, mountain oder rock enthält, wird die Groß-/Kleinschreibung nicht beachtet.

    # AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsMineTile: Static/Multi mit StaticFilters.IsRock oder einem Namen, der cave, mountain oder rock enthält, unterscheidet nicht zwischen Groß- und Kleinschreibung.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsMineTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsMineTile: Static/Multi mit StaticFilters.IsRock oder einem Namen, der cave, mountain oder rock enthält, unterscheidet nicht zwischen Groß- und Kleinschreibung.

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
    Dim before = UO.IsMineTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsMineTile(x, y))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

---

[ru](API-UO-IsMineTile) · [en](API-UO-IsMineTile-en) · [uk](API-UO-IsMineTile-uk) · [de](API-UO-IsMineTile-de) · [fr](API-UO-IsMineTile-fr) · [it](API-UO-IsMineTile-it) · [es](API-UO-IsMineTile-es) · [zh-tw](API-UO-IsMineTile-zh-tw) · [ja](API-UO-IsMineTile-ja) · [ko](API-UO-IsMineTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
