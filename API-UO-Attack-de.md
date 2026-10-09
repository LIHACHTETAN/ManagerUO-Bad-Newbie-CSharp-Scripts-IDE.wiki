# UO.Attack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Leitet eine Angriffsanforderung an einen bestimmten serial. Geeignet, wenn das Ziel bereits vom Benutzer ausgewählt oder von einem anderen Team gefunden wurde; Eine eigenständige Suche nach Kleidung/Entfernung gibt es hier nicht.

## Genaue Syntax

```text
UO.Attack(ObjID:Any) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(id:String) -> Unit
```

## Parameter

- `id` — Serial mobile: Integer, eine dezimale/hex-Zeichenfolge oder ein auflösbarer Objektname (z. B. lasttarget oder der Name AddObject). Nicht graphic/type und nicht der Klassenname. Erforderliches Argument; 0 ist kein Befehl, den Kampf zu beenden. Um ein Ziel ohne ID auszuwählen, verwenden Sie die Suche oder das target im Spiel.
- `ObjID` — Serial mobile: Integer, eine dezimale/hex-Zeichenfolge oder ein auflösbarer Objektname (z. B. lasttarget oder der Name AddObject). Nicht graphic/type und nicht der Klassenname. Erforderliches Argument; 0 ist kein Befehl, den Kampf zu beenden. Um ein Ziel ohne ID auszuwählen, verwenden Sie die Suche oder das target im Spiel.

## Rückgabewert

Unit – kein Wert. Schreiben Sie UO.Attack(enemy) in eine separate Zeile, nicht VAR result=UO.Attack(...). Das Beenden eines Anrufs bestätigt keinen Treffer, Schaden oder Serverakzeptanz.

## Verhalten

- Die Herausforderung selbst wirft keine toten, entfernten, self, Verbündeten, leeren serial oder Gegenstände zurück. Überprüfen Sie das ausgewählte Ziel; vorzugsweise gefiltertes mobile aus GetMobiles/FindMan.
- Es wird der Standard GameActions.Attack verwendet: Möglicherweise besteht die Frage nach einem kriminellen Angriff mit EnabledCriminalActionQuery. Im Normalbetrieb wird LastAttack/NewTargetSystemSerial aktualisiert und ein Angriffsanforderungspaket gesendet.
- Der Befehl schaltet WarMode nicht separat ein, führt keinen Doppelklick mit der Maus aus, zeichnet keine Route auf und startet keinen Zyklus wiederholter Angriffe. Die Handhabung des Kampfmodus und der weiteren Kämpfe hängt vom Server ab.
- Bei einer Zeichenfolge mit einem unbekannten Objektnamen kann ein Auflösungsfehler auftreten. Das Testen von Exists beweist das Vorhandensein des Objekts, nicht jedoch, dass es sich um mobile handelt. GetMobiles erzeugt genau mobiles.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. Attack

Die Zeichenfolgenform löst den Namen in serial auf; Numerisch sendet ID an den Client.

Es gibt keinen Rückgabewert.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Attack`.

#### 2. Attack

Ruft GameActions.Attack im Spielthread auf.

Es gelten die üblichen strafrechtlichen Bestätigungen und Antragseinreichungen.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

Das Zielen, Sortieren und Auswählen von Ausrüstung durch den Benutzer ist nicht Teil dieses Befehls.


## Beispiele

### Greife nach der Überprüfung das zuletzt ausgewählte lebende Ziel an

```vb
SUB Main()
    VAR selected = UO.LastTarget()
    # LastTarget returns an Integer, matching the IDs in the array below.
    # Wir suchen dieses ID unter den lebenden sichtbaren mobiles, aufgelöst durch notoriety.
    VAR allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(allowed)
        IF allowed[i] = selected THEN
            UO.Attack(selected)
            RETURN
        END IF
        i += 1
    WEND
    UO.Print("Selected target does not pass the filters")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- lasttarget kann ein Gegenstand oder ein freundlicher Charakter sein. Die Liste allowed schließt diese Fälle aus; Attack wird höchstens einmal aufgerufen.

### Finden Sie zuerst Enemy und greifen Sie dann in verfügbarer Höhe an

```vb
SUB Main()
    # FindMan: Status=5, Radius=6, nearest=true, maxZ=4, beliebig body/hue.
    VAR enemy = UO.FindMan(5, 6, true, 4, -1, -1, false)
    IF enemy = 0 THEN
        RETURN
    END IF
    IF UO.IsDead(enemy) = 0 THEN
        UO.AddObject("enemy", enemy)
        UO.Attack(enemy)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FindMan gibt serial zurück und greift nicht an. Die IsDead-Prüfung wurde separat hinzugefügt, da FindMan nicht über aliveOnly verfügt.

### Nächstes Ziel mit separater Geometrieprüfung

```vb
SUB Main()
    VAR targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(targets)
        VAR enemy = targets[i]
        # Alle sieben Argumente CheckLOS: von, bis, Kartennummer.
        IF UO.CheckLOS(UO.GetX(self), UO.GetY(self), UO.GetZ(self), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum()) THEN
            UO.Attack(enemy)
            RETURN
        END IF
        i += 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetMobiles ist bereits nach nearest=true geordnet. Befindet sich vor dem ersten Ziel eine Wand, wird das nächste überprüft; Das Vorhandensein von visibleOnly allein ersetzt CheckLOS nicht. Die Serverüberprüfung kann variieren.

---

[ru](API-UO-Attack) · [en](API-UO-Attack-en) · [uk](API-UO-Attack-uk) · [de](API-UO-Attack-de) · [fr](API-UO-Attack-fr) · [it](API-UO-Attack-it) · [es](API-UO-Attack-es) · [zh-tw](API-UO-Attack-zh-tw) · [ja](API-UO-Attack-ja) · [ko](API-UO-Attack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
