# UO.FindByNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Findet das nächstgelegene andere Zeichen/NPC mit einem der angegebenen Status notoriety. Nützlich, wenn Sie zunächst einen Feind, Verbündeten oder ein beobachtetes Ziel auswählen und erst dann separat entscheiden müssen, ob Sie es angreifen oder ihm folgen möchten.

## Genaue Syntax

```text
UO.FindByNotoriety(distance:Any, notoriety:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any, notoriety31:Any) -> Integer
```

## Parameter

- `distance` — Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt die gleiche Zelle X/Y. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `notoriety` — Vom Server empfangener Charakterbeziehungsstatus: 0 – unbekannt, 1 – Innocent, 2 – Ally, 3 – Gray, 4 – Criminal, 5 – Enemy, 6 – Murderer, 7 – Invulnerable. Die Zahl bedeutet einen Status; "5|6" oder ein Array von Zahlen – eine der oben genannten. Es liegt nicht an der Farbe der Kleidung oder der Klasse. Eine negative Zahl (normalerweise -1), 0xFFFF, "any", eine leere Zeichenfolge oder ein leeres Array deaktiviert diesen Filter separat. Eine ungültige Zeichenfolge ohne gültige Zahlen findet niemanden. Die Reihenfolge der Status legt keine Priorität fest. Der 5-Filter wählt Enemy aus und wählt nicht automatisch ein beliebiges NPC/Monster aus. Die tatsächlichen Werte hängen vom Server ab. Mehrere Werte werden als OR kombiniert: die Zahl 5, die Zeichenfolge "5|6" oder ein flaches Array aus Zahlen/numerischen Zeichenfolgen. Sie können flache Arrays und einzelne Argumente mischen. Die Reihenfolge der Werte gibt keine Priorität. Nicht numerische Token sind ausgeschlossen; Eine völlig fehlerhafte Maske findet nichts. Verschachtelte Arrays sind keine Zahlen und werden als ungültige Elemente ignoriert; Mehrdimensionale Masken werden nicht unterstützt.
- `notoriety2` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety3` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety4` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety5` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety6` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety7` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety8` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety9` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety10` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety11` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety12` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety13` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety14` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety15` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety16` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety17` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety18` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety19` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety20` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety21` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety22` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety23` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety24` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety25` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety26` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety27` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety28` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety29` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety30` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety31` — Optionale Zusatzmaske notoriety; gleiche Formen wie notoriety. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.

## Rückgabewert

Integer - serial des ausgewählten mobile oder 0, falls kein passender vorhanden ist. Dies ist ID, nicht graphic/type, die Anzahl der gefundenen Objekte oder TRUE/FALSE: Verwenden Sie IF found <> 0 THEN, nicht found = TRUE. Sobald ID gefunden wurde, kann es an UO.AddObject, UO.Attack oder UO.Follow übergeben werden, aber jede Spielaktion wird separat aufgerufen.

## Verhalten

- Die Suche liest nur mobiles, das bereits vom Client heruntergeladen wurde; zerstörte Datensätze und Ignore sind ausgeschlossen. Der Aufruf selbst öffnet target nicht, greift nicht an, geht nicht zum Ziel und fordert keine Remote-Objekte vom Server an.
- Die Entfernung ist geometrisch max(abs(dx),abs(dy)), nicht die Routenlänge. Die Nähe garantiert nicht das Fehlen einer Wand oder die Zugänglichkeit einer anderen Etage. Der Zustand kann sich bei der Rückgabe ändern.
- Leben, Tarnung und Sichtlinie werden nicht automatisch überprüft. Wenn sie wichtig sind, verwenden Sie GetMobiles mit aliveOnly/visibleOnly oder Ihre eigenen Schecks. Der Enemy-Status eines Servers macht keinen NPC berechtigt.
- Ändert FindItem, FindCount oder GetFoundItems nicht. Diese Felder können die Ergebnisse eines vorherigen anderen Befehls enthalten: Verwenden Sie den zurückgegebenen ID direkt.
- Mindestens zwei Argumente: distance, notoriety. Maximaler 32: Radius und bis zu 31 der Maske. Für weitere Werte übergeben Sie das flache Array als ein Argument. Filter entfernen: -1/any/0xFFFF/leerer String oder leeres Array separat. Wenn bestimmte Codes nebeneinander aufgeführt sind, bleibt die Einschränkung bestehen.
- Ausgenommen self. Entspricht UO.FindVertical() als Grenze der Differenz Z; In diesem Befehl gibt es keinen maxZ-Parameter. Wählt bei Gleichheit immer den nächstgelegenen aus – den kleineren serial. Das Argument nach notoriety ist immer noch notoriety, nicht nearest und nicht body.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. RegisterCompactSearchApi

Protokolliert die genaue Anzahl der Argumente und Parameternamen.

Optionen werden nicht zu Optionen für einen anderen Befehl mit einem ähnlichen Namen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindFilteredMobileSerial

Bereitet die Anforderungsmaske und Einschränkungen vor.

Gibt den ersten passenden serial oder Integer 0 zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

#### 3. ParseIntMask

Konvertiert Skalare und flache Maskenelemente in eine Reihe von Ganzzahlen.

Eine völlig fehlerhafte Maske erhält einen No-Match-Marker; Das verschachtelte Array wird nicht zu 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Verkettet einzelne Argumente und Elemente übergebener flacher Arrays.

Der erste distance ist nicht in der Maske enthalten.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. FilterMobiles

Eliminiert self/Ignore, überprüft die Entfernung, Z und erlaubt notoriety.

Das Ergebnis wird nach Entfernung sortiert, dann serial; FindItem wird nicht aktualisiert.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

Die Beispiele zeigen vorgefertigte Prozeduren und vollständige benutzerdefinierte Funktionen; Interne C#-Methoden werden nicht separat von BASIC aufgerufen.


## Beispiele

### Wählen Sie das nächstgelegene Ziel aus und speichern Sie seinen Namen

```vb
SUB Main()
    # 12 ist der Radius, 5|6 ist Enemy oder Murderer, nicht body.
    VAR found = UO.FindByNotoriety(12, "5|6")
    IF found <> 0 THEN
        UO.AddObject("opponent", found)
        UO.Print("Selected: " + UO.GetName(found))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der gespeicherte opponent kann später verwendet werden; Dieses Beispiel greift nicht an. Es gilt auch das aktuelle FindVertical, auch wenn das Ziel nahe bei X/Y liegt.

### Liste der Status aus einem Array plus separatem Code

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 5
    VAR found = UO.FindByNotoriety(8, allowed, 6)
    # Dies ist eine separate Spielaktion und nicht Teil der Suche.
    IF found <> 0 AndAlso NOT UO.IsDead(found) THEN
        UO.Attack(found)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- allowed enthält Enemy, ein separates 6 fügt Murderer hinzu. Status werden kombiniert und nicht nach Priorität sortiert. Das Beispiel fordert einen Angriff auf einen gefundenen lebenden mobile; Serverregeln bestimmen, was akzeptabel ist.

### Vollständige Suchfunktion auf gleicher Höhe

```vb
SUB Main()
    VAR found = FindOpponentAtSameLevel(10)
    IF found <> 0 THEN
        UO.AddObject("same_level", found)
    END IF
END SUB

FUNCTION FindOpponentAtSameLevel(radius)
    # Wir speichern die Einstellung dieses runtime und stellen sie nach der Suche wieder her.
    VAR previous = UO.FindVertical()
    TRY
        UO.FindVertical(0)
        RETURN UO.FindByNotoriety(radius, "5|6")
    FINALLY
        UO.FindVertical(previous)
    END TRY
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- radius – Radius von X/Y in Zellen. FindVertical(0) erfordert dasselbe Z; Dies ist keine Boden- oder Wandinspektion. Die Funktion gibt ID/0 zurück und Finally speichert die Einstellungen für andere Teile des Skripts.

---

[ru](API-UO-FindByNotoriety) · [en](API-UO-FindByNotoriety-en) · [uk](API-UO-FindByNotoriety-uk) · [de](API-UO-FindByNotoriety-de) · [fr](API-UO-FindByNotoriety-fr) · [it](API-UO-FindByNotoriety-it) · [es](API-UO-FindByNotoriety-es) · [zh-tw](API-UO-FindByNotoriety-zh-tw) · [ja](API-UO-FindByNotoriety-ja) · [ko](API-UO-FindByNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
