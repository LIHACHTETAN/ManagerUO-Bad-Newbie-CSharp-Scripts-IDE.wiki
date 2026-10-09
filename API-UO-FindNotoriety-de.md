# UO.FindNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sucht nach einem weiteren mobile, einem body/type und dem erlaubten notoriety. Geeignet, wenn Sie einen bestimmten Charakter mit der richtigen Einstellung benötigen; Erweiterte Formen ermöglichen es Ihnen, den Radius, die Höhe und hue zu begrenzen. Hierbei handelt es sich lediglich um eine Objektauswahl, nicht um einen Angriff.

## Genaue Syntax

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

## Parameter

- `type` — Ein numerischer Körper graphic oder hex-Zeichenfolge; nicht serial, nicht type des getragenen Artikels und kein Array. 0x0190 (400) – männlicher Mensch, 0x0191 (401) – weiblicher Mensch; Dabei handelt es sich um unterschiedliche Präzisionsfilter. Zwei body erfordern separate Aufrufe oder GetMobiles mit einer Maske. -1 oder 0xFFFF – jeder Körper.
- `notoriety` — Vom Server empfangener Charakterbeziehungsstatus: 0 – unbekannt, 1 – Innocent, 2 – Ally, 3 – Gray, 4 – Criminal, 5 – Enemy, 6 – Murderer, 7 – Invulnerable. Die Zahl bedeutet einen Status; "5|6" oder ein Array von Zahlen – eine der oben genannten. Es liegt nicht an der Farbe der Kleidung oder der Klasse. Eine negative Zahl (normalerweise -1), 0xFFFF, "any", eine leere Zeichenfolge oder ein leeres Array deaktiviert diesen Filter separat. Eine ungültige Zeichenfolge ohne gültige Zahlen findet niemanden. Die Reihenfolge der Status legt keine Priorität fest. Der 5-Filter wählt Enemy aus und wählt nicht automatisch ein beliebiges NPC/Monster aus. Die tatsächlichen Werte hängen vom Server ab. Mehrere Werte werden als OR kombiniert: die Zahl 5, die Zeichenfolge "5|6" oder ein flaches Array aus Zahlen/numerischen Zeichenfolgen. Sie können flache Arrays und einzelne Argumente mischen. Die Reihenfolge der Werte gibt keine Priorität. Nicht numerische Token sind ausgeschlossen; Eine völlig fehlerhafte Maske findet nichts. Verschachtelte Arrays sind keine Zahlen und werden als ungültige Elemente ignoriert; Mehrdimensionale Masken werden nicht unterstützt. Merkmal der numerischen Form mit zwei Argumenten: Nur ein negativer Code deaktiviert den Filter, der numerische 0xFFFF gilt als wörtlicher Code und wird normalerweise von niemandem gefunden.
- `distance` — Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt die gleiche Zelle X/Y. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `nearest` — FALSE/0-Standardeinstellung: Erste Übereinstimmung in der weltweiten Auflistungsreihenfolge, keine Garantie für den nächstgelegenen oder kleineren ID. TRUE/1: nächstliegender, wenn gleich, kleinerer serial.
- `maxZ` — Maximales abs(Z Ziel – Z deines Charakters) inklusive, in Einheiten der Z Welt. Dabei handelt es sich nicht um die Anzahl der Stockwerke oder Zellen X/Y. maxZ=4 mit Z-Spieler. 10 ermöglicht Z-Ziele. 6..14; 0 erfordert genau die gleiche Höhe. Standardmäßig/für eine negative Zahl wird UO.FindVertical() verwendet. Auf der Treppe kann gleich Z das gewünschte Ziel eliminiert werden. Auch ein kleiner Unterschied Z beweist nicht die Zugänglichkeit des Bodens.
- `color` — Hue von mobile selbst: Integer oder numerische/hex-Zeichenfolge. Negative Zahl (standardmäßig -1) und 0xFFFF – beliebig hue; 0 ist genau hue 0 und kein Wert. Nicht die Farbe des notoriety-Streifens oder der Farbton der Kleidung. Dieser Parameter überprüft nicht die Farbe des getragenen Artikels.
- `container` — Standardmäßig nicht vorhanden: Welt. Wenn angegeben, sind ground/"ground"/UO.Ground(), die Zahlen 0/1 sowie -1/"my" als kompatible Weltbezeichnungen in diesem speziellen Befehl akzeptabel. Ein expliziter serial-Container oder "backpack" gibt 0 zurück: Im Container befindet sich kein mobiles. Fügt keine Suche nach Dingen hinzu.

## Rückgabewert

Integer - serial des ausgewählten mobile oder 0, falls kein passender vorhanden ist. Dies ist ID, nicht graphic/type, die Anzahl der gefundenen Objekte oder TRUE/FALSE: Verwenden Sie IF found <> 0 THEN, nicht found = TRUE. Sobald ID gefunden wurde, kann es an UO.AddObject, UO.Attack oder UO.Follow übergeben werden, aber jede Spielaktion wird separat aufgerufen.

## Verhalten

- Die Suche liest nur mobiles, das bereits vom Client heruntergeladen wurde; zerstörte Datensätze und Ignore sind ausgeschlossen. Der Aufruf selbst öffnet target nicht, greift nicht an, geht nicht zum Ziel und fordert keine Remote-Objekte vom Server an.
- Die Entfernung ist geometrisch max(abs(dx),abs(dy)), nicht die Routenlänge. Die Nähe garantiert nicht das Fehlen einer Wand oder die Zugänglichkeit einer anderen Etage. Der Zustand kann sich bei der Rückgabe ändern.
- Leben, Tarnung und Sichtlinie werden nicht automatisch überprüft. Wenn sie wichtig sind, verwenden Sie GetMobiles mit aliveOnly/visibleOnly oder Ihre eigenen Schecks. Der Enemy-Status eines Servers macht keinen NPC berechtigt.
- Von den Argumenten 2 bis 7. Um maxZ zu übertragen, müssen Sie die vorherigen distance und nearest angeben. Für mehrere notoriety in diesem Befehl verwenden Sie im zweiten Argument eine einzelne "5|6"-Maske oder ein flaches Array. Das dritte Argument ist distance, nicht der zweite Status.
- Ein wichtiger Unterschied in der Form: Zwei NUMERISCHE Argumente notoriety rufen bridge.FindNotoriety auf, setzen das alte FindItem/FindCount/GetFoundItems zurück und zeichnen alle Übereinstimmungen auf. Zwei STRING/ARAY-Argumente sowie alle Formen mit 3..7-Argumenten geben nur ID zurück und behalten die vorherigen Find*-Felder bei. Lesen Sie FindCount nicht als Ergebnis einer erweiterten Abfrage.
- Alle Formen schließen self und Ignore aus, verwenden Sie den Grenzwert Z; Live-/sichtbare Filter und keine Sichtlinie. Keine Übereinstimmungen geben 0 zurück. Unlesbares type/distance/maxZ/color führt zu einem Konvertierungsfehler.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. RegisterCompactSearchApi

Protokolliert die genaue Anzahl der Argumente und Parameternamen.

Optionen werden nicht zu Optionen für einen anderen Befehl mit einem ähnlichen Namen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. CompactFindNotoriety

Bereitet die Anforderungsmaske und Einschränkungen vor.

Gibt den ersten passenden serial oder Integer 0 zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindNotoriety`.

#### 3. ParseIntMask

Konvertiert Skalare und flache Maskenelemente in eine Reihe von Ganzzahlen.

Eine völlig fehlerhafte Maske erhält einen No-Match-Marker; Das verschachtelte Array wird nicht zu 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. FindNotoriety

Für zwei numerische Argumente setzt notoriety Find* zurück und registriert alle übereinstimmenden mobiles.

Gibt den ersten gefundenen ID zurück; berücksichtigt FindDistance und FindVertical.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindNotoriety`.

#### 5. FindFilteredMobileSerial

Der notoriety-String/das Array oder die erweiterte Form verwendet FilterMobiles und eine optionale Sortierung.

Gibt ID/0 zurück, ohne die gesamten Find*-Ergebnisse zu ändern.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

Die Beispiele zeigen vorgefertigte Prozeduren und vollständige benutzerdefinierte Funktionen; Interne C#-Methoden werden nicht separat von BASIC aufgerufen.


## Beispiele

### Zählen Sie Männer und Frauen mit dem Ruf Enemy

```vb
SUB Main()
    # Numerisch notoriety=5: Jeder Aufruf füllt Find* auf.
    VAR man = UO.FindNotoriety(0x0190, 5)
    VAR menCount = UO.FindCount()
    # Wir speichern die erste Menge VOR der zweiten Suche.
    VAR woman = UO.FindNotoriety(0x0191, 5)
    VAR womenCount = UO.FindCount()
    UO.Print("Male humans: " + CStr(menCount))
    UO.Print("Female humans: " + CStr(womenCount))
    UO.Print("Total humans: " + CStr(menCount + womenCount))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0190 (400) ist ein männlicher menschlicher Körper, 0x0191 (401) ist ein weiblicher menschlicher Körper. 5 - Enemy. Jeder Anruf wird von EINEM body beantwortet; Die Zeichenfolge 0x0190|0x0191 wird an dieser Position nicht unterstützt. Es werden die aktuellen FindDistance/FindVertical verwendet.
- Nach dem zweiten Aufruf beziehen sich FindItem/FindCount/GetFoundItems nur auf weibliche Körper; Die erste Menge wird in menCount gespeichert. Zurückgegebenes man/woman – zuerst serial oder 0, nicht die Menge. NPC mit solchen Körpern können ebenfalls in das Ergebnis einbezogen werden; Geister und andere Rassen sind in diesen beiden body nicht enthalten.

### Näherer von zwei höhenbegrenzten Status

```vb
SUB Main()
    # Beliebig body; Enemy/Murderer; Radius 12; nächste; |dZ|<=4.
    VAR found = UO.FindNotoriety(-1, "5|6", 12, TRUE, 4, -1, ground)
    IF found <> 0 THEN
        UO.AddObject("near_enemy", found)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- -1 im ersten Parameter ist ein beliebiger Körper; -1 im sechsten - irgendein hue. ground – Frieden. FindCount wurde nach diesem Formular nicht aktualisiert; Verwenden Sie found.

### Array von Status im zweiten Parameter

```vb
SUB Main()
    DIM allowed[1]
    allowed[0] = 5
    allowed[1] = 6
    VAR found = UO.FindNotoriety(0x0191, allowed)
    # Diese Option gibt ID zurück, ersetzt jedoch nicht den generischen Satz Find*.
    IF found <> 0 THEN
        UO.AddObject("allowed_mobile", found)
        UO.Print("Selected ID: " + CStr(found))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Array enthält zwei Codes. Fehlende Endargumente bedeuten den aktuellen Radius/Z, nearest=FALSE und jeden hue. Dies ist nicht der Eintrag UO.FindNotoriety(type,5,6): dort wäre 6 der Radius.

---

[ru](API-UO-FindNotoriety) · [en](API-UO-FindNotoriety-en) · [uk](API-UO-FindNotoriety-uk) · [de](API-UO-FindNotoriety-de) · [fr](API-UO-FindNotoriety-fr) · [it](API-UO-FindNotoriety-it) · [es](API-UO-FindNotoriety-es) · [zh-tw](API-UO-FindNotoriety-zh-tw) · [ja](API-UO-FindNotoriety-ja) · [ko](API-UO-FindNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
