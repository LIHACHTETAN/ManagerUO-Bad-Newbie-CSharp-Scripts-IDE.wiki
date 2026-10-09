# UO.FindAnyType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Findet den am nächsten geladenen mobile mit einem der angegebenen graphic-Körper. Wird verwendet, um nach einer bestimmten Art von Kreatur zu suchen. Dieses Team sucht nicht nach Gegenständen in der Truhe oder auf dem Boden: Sie benötigen FindType/FindList.

## Genaue Syntax

```text
UO.FindAnyType(distance:Any, type:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any, type31:Any) -> Integer
```

## Parameter

- `distance` — Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt die gleiche Zelle X/Y. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `type` — Graphic-Körper mobile, nicht serial und nicht graphic-Artikel. Nummer 0..65534 oder hex-Zeichenfolge, zum Beispiel 0x003B. Mehrere Werte werden als OR kombiniert: die Zahl 5, die Zeichenfolge "5|6" oder ein flaches Array aus Zahlen/numerischen Zeichenfolgen. Sie können flache Arrays und einzelne Argumente mischen. Die Reihenfolge der Werte gibt keine Priorität. Nicht numerische Token sind ausgeschlossen; Eine völlig fehlerhafte Maske findet nichts. Verschachtelte Arrays sind keine Zahlen und werden als ungültige Elemente ignoriert; Mehrdimensionale Masken werden nicht unterstützt.
- `type2` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type3` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type4` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type5` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type6` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type7` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type8` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type9` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type10` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type11` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type12` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type13` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type14` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type15` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type16` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type17` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type18` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type19` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type20` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type21` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type22` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type23` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type24` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type25` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type26` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type27` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type28` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type29` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type30` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type31` — Optionale Zusatzmaske type; gleiche Formen wie type. Kombiniert mit den vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.

## Rückgabewert

Integer - serial des ausgewählten mobile oder 0, falls kein passender vorhanden ist. Dies ist ID, nicht graphic/type, die Anzahl der gefundenen Objekte oder TRUE/FALSE: Verwenden Sie IF found <> 0 THEN, nicht found = TRUE. Sobald ID gefunden wurde, kann es an UO.AddObject, UO.Attack oder UO.Follow übergeben werden, aber jede Spielaktion wird separat aufgerufen.

## Verhalten

- Die Suche liest nur mobiles, das bereits vom Client heruntergeladen wurde; zerstörte Datensätze und Ignore sind ausgeschlossen. Der Aufruf selbst öffnet target nicht, greift nicht an, geht nicht zum Ziel und fordert keine Remote-Objekte vom Server an.
- Die Entfernung ist geometrisch max(abs(dx),abs(dy)), nicht die Routenlänge. Die Nähe garantiert nicht das Fehlen einer Wand oder die Zugänglichkeit einer anderen Etage. Der Zustand kann sich bei der Rückgabe ändern.
- Leben, Tarnung und Sichtlinie werden nicht automatisch überprüft. Wenn sie wichtig sind, verwenden Sie GetMobiles mit aliveOnly/visibleOnly oder Ihre eigenen Schecks. Der Enemy-Status eines Servers macht keinen NPC berechtigt.
- Ändert FindItem, FindCount oder GetFoundItems nicht. Diese Felder können die Ergebnisse eines vorherigen anderen Befehls enthalten: Verwenden Sie den zurückgegebenen ID direkt.
- Von den Argumenten 2 bis 32: distance und bis 31 maskiert type. Mit einem flachen Array können Sie mehr Werte übergeben. Jeder nachfolgende Wert nach type ist immer noch body/type, nicht hue oder notoriety.
- Dieses Team verfügt nicht über einen Z-, notoriety-, Spielerrassen- oder Bekleidungsklassenfilter. Self ist NICHT ausgeschlossen: Wenn Ihr eigenes graphic in der Maske enthalten ist und self nicht in Ignore enthalten ist, können Sie Ihr eigenes serial in einem Abstand von 0 erhalten.
- Wählt den nächstgelegenen aus; Der gleiche Abstand ist bei kleineren serial zulässig. -1/any/0xFFFF/eine leere Maske ohne konkrete Typen ergibt 0: Der Befehl erfordert mindestens ein explizites type. Nahezu spezifisches type wildcard wird ignoriert.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. RegisterCompactSearchApi

Protokolliert die genaue Anzahl der Argumente und Parameternamen.

Optionen werden nicht zu Optionen für einen anderen Befehl mit einem ähnlichen Namen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindAnyType

Bereitet die Anforderungsmaske und Einschränkungen vor.

Gibt den ersten passenden serial oder Integer 0 zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindAnyType`.

#### 3. ParseIntMask

Konvertiert Skalare und flache Maskenelemente in eine Reihe von Ganzzahlen.

Eine völlig fehlerhafte Maske erhält einen No-Match-Marker; Das verschachtelte Array wird nicht zu 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Erweitert einzelne flache Masken zu einem einzelnen Wertearray.

Erstellt keine Paare body/hue; Die Anzahl der Argumente ist durch die Registrierung begrenzt.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. GetMobiles

Gibt serial des geladenen, nicht gelöschten mobiles zurück, einschließlich self.

FindAnyType prüft Ignore, Radius und graphic und sortiert dann nach Entfernung und serial.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMobiles`.

Die Beispiele zeigen vorgefertigte Prozeduren und vollständige benutzerdefinierte Funktionen; Interne C#-Methoden werden nicht separat von BASIC aufgerufen.


## Beispiele

### Rette die nächstgelegene Kreatur des gewünschten Typs

```vb
SUB Main()
    # Ersetzen Sie 0x003B durch graphic auf dem Kreaturenkörper Ihres Servers.
    VAR creature = UO.FindAnyType(10, 0x003B)
    IF creature <> 0 THEN
        UO.AddObject("creature", creature)
        UO.Print("Distance: " + CStr(UO.GetDistance(creature)))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x003B - body, nicht ID. Geben Sie creature - ID des spezifischen gefundenen mobile zurück. Das Team prüft weder Z noch Gesundheit noch Aggressivität.

### Array von Ansichten und zusätzliche Ansicht

```vb
SUB Main()
    DIM bodies[0]
    bodies[0] = 0x003B
    VAR creature = UO.FindAnyType(18, bodies, 0x000C)
    # Schutz vor Ihrem eigenen ID, wenn die Maske später geändert wird.
    IF creature <> 0 AndAlso creature <> ASC(UO.GetSerial("self"), 0) THEN
        UO.AddObject("observed_creature", creature)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- bodies und separate 0x000C werden kombiniert. Wenn self gefunden wird, wird in diesem Beispiel die Aktion einfach übersprungen; Er sucht nicht nach dem nächsten Kandidaten. Um self in der Abfrage selbst auszuschließen, verwenden Sie den entsprechenden GetMobiles-Filter.

### Geben Sie den Abstand zur nächstgelegenen gewünschten Ansicht zurück

```vb
SUB Main()
    VAR distance = DistanceToBody(0x003B, 8)
    # -1 ist hier ein Helfer und keine Rückkehr von FindAnyType.
    IF distance >= 0 AndAlso distance <= 3 THEN
        UO.Print("Creature is within three cells")
    END IF
END SUB

FUNCTION DistanceToBody(body, radius)
    VAR found = UO.FindAnyType(radius, body)
    IF found = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(found)
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- body – graphic, radius – Suchlimit X/Y. Der Assistent gibt die Entfernung oder seinen eigenen Code -1 zurück; UO.FindAnyType selbst gibt serial oder 0 zurück.

---

[ru](API-UO-FindAnyType) · [en](API-UO-FindAnyType-en) · [uk](API-UO-FindAnyType-uk) · [de](API-UO-FindAnyType-de) · [fr](API-UO-FindAnyType-fr) · [it](API-UO-FindAnyType-it) · [es](API-UO-FindAnyType-es) · [zh-tw](API-UO-FindAnyType-zh-tw) · [ja](API-UO-FindAnyType-ja) · [ko](API-UO-FindAnyType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
