# UO.IsTreeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

## Genaue Syntax

```text
UO.IsTreeTile(x:Any, y:Any) -> Integer
```

## Parameter

- `x` — Integer X Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.
- `y` — Integer Y Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.

## Rückgabewert

Integer Boolean: 1 – ein Objekt, das der Bedingung entspricht, wurde gefunden; 0 – es gibt kein solches Objekt oder die Zelle/Karte ist nicht zugänglich.

## Verhalten

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsTreeTile: Static/Multi, erkannt von StaticFilters.IsTree.
- Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. IsTreeTile

Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsTreeTile: Static/Multi, erkannt von StaticFilters.IsTree.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `IsTreeTile`.

#### 2. IsTreeTile

AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsTreeTile: Static/Multi, erkannt von StaticFilters.IsTree.

Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsTreeTile`.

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
    UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()))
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
    # AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsTreeTile: Static/Multi,
    # erkannt StaticFilters.IsTree.

    # AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsTreeTile: Static/Multi, erkannt von StaticFilters.IsTree.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsTreeTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsTreeTile: Static/Multi, erkannt von StaticFilters.IsTree.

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
    Dim before = UO.IsTreeTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsTreeTile(x, y))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Prüfung beschreibt lokale tiledata/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

---

[ru](API-UO-IsTreeTile) · [en](API-UO-IsTreeTile-en) · [uk](API-UO-IsTreeTile-uk) · [de](API-UO-IsTreeTile-de) · [fr](API-UO-IsTreeTile-fr) · [it](API-UO-IsTreeTile-it) · [es](API-UO-IsTreeTile-es) · [zh-tw](API-UO-IsTreeTile-zh-tw) · [ja](API-UO-IsTreeTile-ja) · [ko](API-UO-IsTreeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
