# UO.FindMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Findet mithilfe gemeinsamer Zeichenfolgenfilter den nächstgelegenen geladenen Charakter bzw. die geladene Kreatur. Der Spieler selbst ist ausgeschlossen.

## Genaue Syntax

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
```

## Parameter

- `stateFilter` — Normalerweise all / alive / dead; optional. Alle Argumente in der Implementierung sind Filterzeichenfolgen, daher ist es akzeptabel, mehrere Wörter in einem Argument zu kombinieren.
- `rangeFilter` — Typischerweise all / near (0..4) / medium (5..9) / far (von 10 bis Gesamtradius). Numerischer Radius wird an dieser Position nicht akzeptiert; die allgemeine Grenze ändert sich durch UO.FindDistance(value).
- `verticalFilter` — all / above / below. above: candidate.Z > self.Z, below: candidate.Z < self.Z. Hierbei handelt es sich nicht um eine Boden- oder Zahlentoleranz Z.
- `directionOrKind` — Die vierte Position des Formulars mit vier Argumenten: all, north/south/east/west oder human/npc/mob. Kann eine zusammengesetzte Zeichenfolge sein.
- `directionFilter` — Die vierte Position des Formulars mit fünf Argumenten: all oder Vergleich X/Y north/south/east/west. Dies ist die Position relativ zu self, nicht die Blickrichtung.
- `kindFilter` — Fünfte Position: all / human / npc / mob. human umfasst männliche UND weibliche Körper: 0x0190 – männlich-menschlich, 0x0191 – weiblich-menschlich, sowie die Standardkörper von Elfen/Wasserspeiern und Geistern. Vollständige Liste: [human](API-human). npc - IsNpc und human; mob - IsNpc und NICHT human. Die Wörter monster und female werden nicht akzeptiert.

## Rückgabewert

Integer: serial eines mobile oder 0, wenn es keine Übereinstimmungen gibt. Dies ist keine Menge, kein Array, nicht type und nicht Boolean. Die Überprüfung von found <> 0 bedeutet das Vorliegen eines Ergebnisses; Vergleich found = TRUE würde ID mit 1 vergleichen und ist hier falsch.

## Verhalten

- Gilt für die Argumente UO.FindMobile: 0 bis 5. Die fehlenden Endargumente sind all. Jedes Argument kann ein oder mehrere Wörter enthalten, getrennt durch Leerzeichen, Tabulator, Komma, Semikolon, | oder +. Alle Bedingungen werden durch AND kombiniert; Symbol | Hier ist nicht OR gemeint.
- Die Suche berücksichtigt nur geladene mobiles, schließt self aus und beschränkt die Entfernung auf max(1, UO.FindDistance()). Der Abstand wird nach der Regel max(abs(dx), abs(dy)) gemessen. ein diagonales Quadrat zählt als eins. Bei sich bewegenden Objekten kann die Entfernung die Schrittreihe berücksichtigen und die X/Y/Z-Vergleiche lesen die aktuellen Koordinaten aus.
- Unter den Passenden wird derjenige ausgewählt, der am nächsten kommt; im gleichen Abstand - kleiner serial. Gibt Integer serial oder 0 zurück, nicht true/false, Anzahl oder Array.
- UO.FindMobile ändert FindItem/FindCount/GetFoundItems nicht, wendet Ignore und UO.FindVertical nicht an und überprüft nicht die Sichtbarkeit, Passierbarkeit oder Sichtlinie. Es bewegt sich nicht, wählt target nicht aus und lädt keine entfernten Objekte.
- Numerische Radien/Z/Richtungen, Wörter monster, northeast, northwest, southeast, southwest sind keine Filter. Ein unbekanntes Wort verursacht einen Fehler bei der Prüfung eines Kandidaten; Wenn es keine Kandidaten gibt, kann dieser Abschnitt nicht ausgeführt werden. Kombinieren Sie für den Diagonalbereich north east usw.; Verwenden Sie zur numerischen Überprüfung die Eigenschaften der gefundenen Objekte oder UO.GetMobiles().

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. AddFilterValue

Register, die den bare-Namen ohne Klammern lesen.

Gibt String mit dem Namen in Kleinbuchstaben zurück. Dies ist eine Auswahlzeichenfolge, keine auszuführende Prozedur.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddFilterValue`.

#### 2. FindMobile

Vervollständigt fehlende Argumente mit dem Wert all; Ruft die Liste mobiles, die Koordinaten self und FindDistance ab.

Eliminiert self und Kandidaten jenseits der horizontalen Grenze.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

#### 3. ExpandMobileFilters

Teilt Zeichenfolgen mithilfe unterstützter Trennzeichen.

Die leere Zeichenfolge wird durch all ersetzt. Gibt eine Folge von Wörtern zurück, um einen Kandidaten zu testen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExpandMobileFilters`.

#### 4. MatchesMobileFilters

Überprüft Zustand, Distanz, Z, X/Y und Körpertyp.

Jeder Kandidat muss alle Wörter erfüllen. above/below vergleichen Höhen streng, near/medium/far haben feste Grenzen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MatchesMobileFilters`.

#### 5. FindMobile

FindMobile verwendet die Standardsortierung LINQ nach Entfernung und ThenBy nach serial.

FirstOrDefault übernimmt den ersten serial. Die leere Probe ergibt Integer 0. Dabei handelt es sich um Standard-C#-Operationen, nicht um BASIC-Befehle.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

Die Suchsequenz ist im vollständigen FindAndDescribe-Helper unten zu sehen. Dabei handelt es sich um einen benutzerdefinierten Wrapper um den eigentlichen Befehl, nicht um eine Zusicherung des Zugriffs auf alle internen Methoden.


## Beispiele

### Suchen und überprüfen Sie das Ergebnis

```vb
SUB Main()
    # Die Höhe des Objekts ist unbedingt größer als die Z des Zeichens. Gleich Z ist nicht geeignet.
    VAR found = UO.FindMobile(all, all, above)
    IF found = 0 THEN
        UO.Print("No matching mobile")
        RETURN
    END IF
    # found ist ID, nicht graphic/type und kein boolescher Wert.
    UO.Print("ID: " + CStr(found) + " | Name: " + UO.GetName(found))
    UO.Print("Z: " + CStr(UO.GetZ(found)) + " | Self Z: " + CStr(UO.GetZ(self)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Übertragen durch all, all, above: Die Höhe des Objekts ist unbedingt größer als die Z des Zeichens. Gleich Z ist nicht geeignet.
- 0 wird verarbeitet, bevor Eigenschaften gelesen werden. Print zeigt ID, Namen und Höhen; Es wird keine Spielaktion ausgelöst.

### Bedingungen mit einem Zeitradius kombinieren

```vb
SUB Main()
    # Radius gemeinsam für FindMobile; Speichern Sie die Skripteinstellungen.
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(18)
        VAR found = UO.FindMobile(alive, near, all, all, mob)
        IF found <> 0 THEN
            UO.Print("Match: " + CStr(found))
            UO.Print("Distance: " + CStr(UO.GetDistance(found)))
        ELSE
            UO.Print("No match in the loaded area")
        END IF
    FINALLY
        UO.FindDistance(previous)
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 18 – externer Grenzwert; alive, near, all, all, mob legt gleichzeitige Bedingungen fest. near bleibt der Bereich bis 4, medium – 5..9, far – von 10.
- Finally gibt den vorherigen Radius bei normalem Abschluss oder einem behandelten Fehler zurück. Das Skript erweitert das Laden der Welt nicht.

### Komplette Funktion für Verbundfilter

```vb
SUB Main()
    # Ein Leerzeichen verbindet Bedingungen über AND.
    VAR id = FindAndDescribe("north east")
    UO.Print("Returned ID: " + CStr(id))
END SUB

FUNCTION FindAndDescribe(filters)
    # filters ist eine Zeichenfolge, zum Beispiel "north east".
    VAR id = UO.FindMobile(filters)
    IF id = 0 THEN
        UO.Print("Nothing matched: " + filters)
        RETURN 0
    END IF
    UO.Print(UO.GetName(id) + " | " + CStr(id))
    RETURN id
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- Der String "north east" wird an helper übertragen. Dabei handelt es sich um mehrere Bedingungen einer Anfrage und nicht um eine sequentielle Suche nach unterschiedlichen Zielen.
- FindAndDescribe wird vollständig deklariert. Es gibt ID/0 zurück, ohne target oder das Zeichen zu ändern.

### Finden Sie die Kreatur und überprüfen Sie separat die genaue Entfernung

```vb
SUB Main()
    # Diese Herausforderung sucht nach dem nächstgelegenen lebenden nichtmenschlichen NPC.
    VAR found = UO.FindMobile(alive, all, all, all, mob)
    IF found = 0 THEN
        UO.Print("No loaded creature")
        RETURN
    END IF
    # Die Zahl 2 ist die Bedingung BASIC, nicht der Stringfilter FindMobile.
    IF UO.GetDistance(found) <= 2 THEN
        UO.Print("Creature within two tiles: " + CStr(found))
    ELSE
        UO.Print("Nearest creature is farther away")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- alive/all/all/all/mob – fünf unterstützte Positionen. Der Abstand 2 wird überprüft, nachdem das nächstgelegene Ergebnis erhalten wurde.
- Ein solches Skript überprüft nicht den Weg zur Kreatur und setzt sich nicht in Bewegung.

---

[ru](API-UO-FindMobile) · [en](API-UO-FindMobile-en) · [uk](API-UO-FindMobile-uk) · [de](API-UO-FindMobile-de) · [fr](API-UO-FindMobile-fr) · [it](API-UO-FindMobile-it) · [es](API-UO-FindMobile-es) · [zh-tw](API-UO-FindMobile-zh-tw) · [ja](API-UO-FindMobile-ja) · [ko](API-UO-FindMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
