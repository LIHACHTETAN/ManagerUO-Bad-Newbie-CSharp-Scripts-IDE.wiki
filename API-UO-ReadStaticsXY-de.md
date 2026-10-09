# UO.ReadStaticsXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest flache static-Datensätze der aktuellen Karte in der Zelle.

## Genaue Syntax

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parameter

- `X` — Integer Weltkoordinaten der Zelle.
- `Y` — Integer Weltkoordinaten der Zelle.
- `WorldNum` — Integer aktuelle Kartennummer. Eine andere Karte wird nicht geladen und gibt ein leeres Array aus.

## Rückgabewert

Array Integer, Drillinge [graphic, Z, hue, graphic, Z, hue, ...]. Keine Karte/Nichtübereinstimmung WorldNum ist ein leeres Array.

## Verhalten

- Bridge.GetStaticTiles umfasst Static, Multi und Item aus der TNext-Kette der Zelle; Land ist ausgeschlossen. Dies ist kein Pascal-Datensatz oder ein Array aus verschachtelten Datensätzen mit drei Elementen.
- Anzahl der Datensätze = GetArrayLength(result)/3. Es werden nur heruntergeladene Daten gelesen; Es gibt keine Anfragen für unbekannte Geometrie an den Server.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest flache static-Datensätze der aktuellen Karte in der Zelle.

Bridge.GetStaticTiles umfasst Static, Multi und Item aus der TNext-Kette der Zelle; Land ist ausgeschlossen. Dies ist kein Pascal-Datensatz oder ein Array aus verschachtelten Datensätzen mit drei Elementen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Bridge.GetStaticTiles umfasst Static, Multi und Item aus der TNext-Kette der Zelle; Land ist ausgeschlossen. Dies ist kein Pascal-Datensatz oder ein Array aus verschachtelten Datensätzen mit drei Elementen.

Array Integer, Drillinge [graphic, Z, hue, graphic, Z, hue, ...]. Keine Karte/Nichtübereinstimmung WorldNum ist ein leeres Array.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetStaticTiles`.

Anzahl der Datensätze = GetArrayLength(result)/3. Es werden nur heruntergeladene Daten gelesen; Es gibt keine Anfragen für unbekannte Geometrie an den Server.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest flache static-Datensätze der aktuellen Karte in der Zelle.
#
# Array Integer, Drillinge [graphic, Z, hue, graphic, Z, hue, ...]. Fehlende Karte/Nichtübereinstimmung
# WorldNum ist ein leeres Array.

Sub Main()
    # Liest flache static-Datensätze der aktuellen Karte in der Zelle.

    # Liest flache static-Datensätze der aktuellen Karte in der Zelle.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print(UO.GetArrayLength(records) / 3)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest flache static-Datensätze der aktuellen Karte in der Zelle.

### Explizite Option

```vb
# Explizite Option
#
# Liest flache static-Datensätze der aktuellen Karte in der Zelle.
#
# Array Integer, Drillinge [graphic, Z, hue, graphic, Z, hue, ...]. Fehlende Karte/Nichtübereinstimmung
# WorldNum ist ein leeres Array.

Sub Main()
    # Bridge.GetStaticTiles umfasst Static, Multi und Item aus der TNext-Kette der Zelle; Land ist ausgeschlossen.
    # Dies ist kein Pascal-Datensatz oder ein Array aus verschachtelten Datensätzen mit drei Elementen.

    # Bridge.GetStaticTiles umfasst Static, Multi und Item aus der TNext-Kette der Zelle; Land ist ausgeschlossen. Dies ist kein Pascal-Datensatz oder ein Array aus verschachtelten Datensätzen mit drei Elementen.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    If UO.GetArrayLength(records) >= 3 Then
        UO.Print(records[0])
        UO.Print(records[1])
        UO.Print(records[2])
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.GetStaticTiles umfasst Static, Multi und Item aus der TNext-Kette der Zelle; Land ist ausgeschlossen. Dies ist kein Pascal-Datensatz oder ein Array aus verschachtelten Datensätzen mit drei Elementen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest flache static-Datensätze der aktuellen Karte in der Zelle.
#
# Array Integer, Drillinge [graphic, Z, hue, graphic, Z, hue, ...]. Fehlende Karte/Nichtübereinstimmung
# WorldNum ist ein leeres Array.

Sub Main()
    # Anzahl der Datensätze = GetArrayLength(result)/3. Es werden nur heruntergeladene Daten gelesen; Nein
    # Anfragen unbekannter Geometrie an den Server.

    # Anzahl der Datensätze = GetArrayLength(result)/3. Es werden nur heruntergeladene Daten gelesen; Es gibt keine Anfragen für unbekannte Geometrie an den Server.
    Dim map = UO.WorldNum()
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map)
    Dim i = 0
    While i + 2 < UO.GetArrayLength(records)
        UO.Print(STR(records[i]) & " " & STR(records[i + 1]) & " " & STR(records[i + 2]))
        i = i + 3
    Wend
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Anzahl der Datensätze = GetArrayLength(result)/3. Es werden nur heruntergeladene Daten gelesen; Es gibt keine Anfragen für unbekannte Geometrie an den Server.

---

[ru](API-UO-ReadStaticsXY) · [en](API-UO-ReadStaticsXY-en) · [uk](API-UO-ReadStaticsXY-uk) · [de](API-UO-ReadStaticsXY-de) · [fr](API-UO-ReadStaticsXY-fr) · [it](API-UO-ReadStaticsXY-it) · [es](API-UO-ReadStaticsXY-es) · [zh-tw](API-UO-ReadStaticsXY-zh-tw) · [ja](API-UO-ReadStaticsXY-ja) · [ko](API-UO-ReadStaticsXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
