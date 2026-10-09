# UO.PrivateGetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.

## Genaue Syntax

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

## Parameter

- `x` — Integer Weltkoordinaten der aktuellen Karte.
- `y` — Integer Weltkoordinaten der aktuellen Karte.
- `unknown` — Der Parameter Legacy von Integer bleibt in der Syntax erhalten, bridge verwendet ihn jedoch nicht.
- `minTile` — Integer inklusive Grenzen von graphic. Die Reihenfolge ändert sich nicht automatisch; minTile>maxTile ergibt keine Übereinstimmung.
- `maxTile` — Integer inklusive Grenzen von graphic. Die Reihenfolge ändert sich nicht automatisch; minTile>maxTile ergibt keine Übereinstimmung.

## Rückgabewert

String "0xXXXX" des ersten geeigneten graphic; "0x0000" – keine Übereinstimmung oder Karte nicht geladen. Auch der echte graphic=0 hat diese Idee.

## Verhalten

- PrivateGetTile durchläuft die TNext-Kette aller Zellobjekte in Kartenreihenfolge und vergleicht graphic>=minTile && graphic<=maxTile. Filtert nicht nur Static und berücksichtigt nicht hue/Höhe.
- Keine Pathfinder/Server-Anfrage. Für eine präzise strukturierte Geometrie verwenden Sie GetWorldCell/ReadStaticsXY. Guard der fehlenden Karte gibt den früheren no-match sentinel zurück.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. PrivateGetTile

Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.

PrivateGetTile durchläuft die TNext-Kette aller Zellobjekte in Kartenreihenfolge und vergleicht graphic>=minTile && graphic<=maxTile. Filtert nicht nur Static und berücksichtigt nicht hue/Höhe.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `PrivateGetTile`.

#### 2. PrivateGetTile

PrivateGetTile durchläuft die TNext-Kette aller Zellobjekte in Kartenreihenfolge und vergleicht graphic>=minTile && graphic<=maxTile. Filtert nicht nur Static und berücksichtigt nicht hue/Höhe.

String "0xXXXX" des ersten geeigneten graphic; "0x0000" – keine Übereinstimmung oder Karte nicht geladen. Auch der echte graphic=0 hat diese Idee.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PrivateGetTile`.

Keine Pathfinder/Server-Anfrage. Für eine präzise strukturierte Geometrie verwenden Sie GetWorldCell/ReadStaticsXY. Guard der fehlenden Karte gibt den früheren no-match sentinel zurück.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.
#
# String "0xXXXX" des ersten geeigneten graphic; "0x0000" – keine Übereinstimmung oder Karte nicht geladen.
# Auch der echte graphic=0 hat diese Idee.

Sub Main()
    # Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.

    # Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.

### Explizite Option

```vb
# Explizite Option
#
# Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.
#
# String "0xXXXX" des ersten geeigneten graphic; "0x0000" – keine Übereinstimmung oder Karte nicht geladen.
# Auch der echte graphic=0 hat diese Idee.

Sub Main()
    # PrivateGetTile durchläuft die TNext-Kette aller Zellobjekte in Kartenreihenfolge und vergleicht sie
    # graphic>=minTile && graphic<=maxTile. Filtert nicht nur Static und berücksichtigt nicht hue/Höhe.

    # PrivateGetTile durchläuft die TNext-Kette aller Zellobjekte in Kartenreihenfolge und vergleicht graphic>=minTile && graphic<=maxTile. Filtert nicht nur Static und berücksichtigt nicht hue/Höhe.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- PrivateGetTile durchläuft die TNext-Kette aller Zellobjekte in Kartenreihenfolge und vergleicht graphic>=minTile && graphic<=maxTile. Filtert nicht nur Static und berücksichtigt nicht hue/Höhe.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.
#
# String "0xXXXX" des ersten geeigneten graphic; "0x0000" – keine Übereinstimmung oder Karte nicht geladen.
# Auch der echte graphic=0 hat diese Idee.

Sub Main()
    # Keine Pathfinder/Server-Anfrage. Für den Einsatz präziser strukturierter Geometrie
    # GetWorldCell/ReadStaticsXY. Guard der fehlenden Karte gibt den früheren no-match sentinel zurück.

    # Keine Pathfinder/Server-Anfrage. Für eine präzise strukturierte Geometrie verwenden Sie GetWorldCell/ReadStaticsXY. Guard der fehlenden Karte gibt den früheren no-match sentinel zurück.
    Dim tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535)
    If tile <> "0x0000" Then
        UO.Print(tile)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Keine Pathfinder/Server-Anfrage. Für eine präzise strukturierte Geometrie verwenden Sie GetWorldCell/ReadStaticsXY. Guard der fehlenden Karte gibt den früheren no-match sentinel zurück.

---

[ru](API-UO-PrivateGetTile) · [en](API-UO-PrivateGetTile-en) · [uk](API-UO-PrivateGetTile-uk) · [de](API-UO-PrivateGetTile-de) · [fr](API-UO-PrivateGetTile-fr) · [it](API-UO-PrivateGetTile-it) · [es](API-UO-PrivateGetTile-es) · [zh-tw](API-UO-PrivateGetTile-zh-tw) · [ja](API-UO-PrivateGetTile-ja) · [ko](API-UO-PrivateGetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
