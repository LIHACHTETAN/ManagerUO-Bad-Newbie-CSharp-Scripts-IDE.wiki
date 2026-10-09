# UO.Follow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ermöglicht die Hintergrundverfolgung des geladenen Zeichens/NPC oder die Bewegung zum Punkt X, Y, Z. Während der Fahrt prüft der Kunde die übermittelten Haltebedingungen; Das Skript setzt die Ausführung unmittelbar nach dem Aufruf fort.

## Genaue Syntax

```text
UO.Follow() -> Integer
UO.Follow(target:Any) -> Integer
UO.Follow(target:Any, distance:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
```

## Parameter

- `target` — Serial-Zeichen/NPC: Integer, hex/Dezimalzeichenfolge, lasttarget oder ein zuvor über AddObject gespeicherter Name. Dies sind nicht graphic/type und keine Koordinaten. Sie können weder sich selbst noch einem Objekt folgen. 0 folgt nicht mehr. Ohne Argumente stoppt Follow() es auch; der Anblick erscheint nicht.
- `distance` — Toleranz für X/Y in Zellen: maximal |dx| und |dy|. Für das Zeichen Integer 1..18 ist der Standardwert 1; Der Unterschied zwischen Z und 16 ist akzeptabel. Für den Punkt Integer 0..18 ist das Argument erforderlich: 0 erfordert genaues X/Y, 2 ermöglicht das Stoppen innerhalb von zwei Zellen; Z sollte genau übereinstimmen. Ein ungültiger Wert ersetzt nicht das bisherige Verhalten.
- `running` — Boolean-kompatibler Wert: true/1 – Laufen, false/0 – Gehen; Standard true. Geschwindigkeitsbegrenzungen, Ausdauer, Lähmungen und Hindernisse des Servers bleiben bestehen. Das Flag beschleunigt die Serverschritte nicht.
- `stopConditions` — Optionales Array von Stoppbedingungen: viertes Argument für Zeichen, sechstes für Koordinaten. Jedes Element ist ein Array aus genau drei Werten [field, comparison, threshold]. field und comparison – Linien, threshold – Integer/Decimal; true/false (1/0) sind für Fahnen geeignet. Das Auslösen JEDER Bedingung wird durch Follow (OR) beendet. Ein leeres Array fügt keine Bedingungen hinzu. Die Anzahl der Elemente ist nicht durch feste 3/5/10-Elemente begrenzt, sondern durch den Speicher. Große Listen werden in Blöcken überprüft. Zulässige Felder und Einheiten sind unten aufgeführt; Ein unbekanntes Feld, ein unbekannter Operator oder eine ungültige Array-Form verursacht einen Fehler, bevor das frühere Follow ersetzt wird.
- `x` — Nur Formulare mit 5/6-Argumenten: ganzzahlige Weltkoordinaten auf der aktuellen Karte, 0..65535 und innerhalb geladener Kartengrenzen. Dies sind keine Fensterkoordinaten/gump und nicht serial. Eine Übertragung auf eine andere Karte erfolgt nicht.
- `y` — Nur Formulare mit 5/6-Argumenten: ganzzahlige Weltkoordinaten auf der aktuellen Karte, 0..65535 und innerhalb geladener Kartengrenzen. Dies sind keine Fensterkoordinaten/gump und nicht serial. Eine Übertragung auf eine andere Karte erfolgt nicht.
- `z` — Nur Formulare mit 5/6-Argumenten: ganzzahlige Welthöhe -128..127. Diese Höhe ist für die Fertigstellung erforderlich. Geben Sie daher Z der verfügbaren Fläche des gewünschten Bodens an. Es gibt keine separaten Werte „any Z“ oder eine automatische Höhenauswahl.

## Rückgabewert

Integer 1 (true) – der folgende Modus wurde vom Client akzeptiert oder eine Stoppanforderung wurde abgeschlossen; Integer 0 (false) – Es ist kein passender Charakter geladen, der Spieler ist nicht verfügbar/tot, das Ziel ist außer Sicht, die Entfernung ist falsch oder der Client unterstützt das Team nicht. Dies ist nicht das Ergebnis der Ankunft, nicht serial und nicht die Anzahl der Schritte. Zulässig sind IF result = 1 und IF result = true. Typfehler/unbekannter Objektname können einen Skriptfehler verursachen. Bei Koordinaten bedeutet 0 auch ungültige X/Y/Z oder Toleranz. 1 bedeutet, nur die Hintergrundaufgabe zu akzeptieren; Ankunft und zukünftige Belegung müssen noch bestätigt werden.

## Verhalten

- Genau ein Follow-Modus pro Client: Zeichen oder Koordinaten. Ein erfolgreicher Aufruf ersetzt erneut das Ziel und die Parameter. Eine erfolglose Herausforderung hebt das vorherige Ziel nicht auf. Um einem Charakter zu folgen, muss er bereits in der geladenen Liste Mobiles innerhalb von ClientViewRange enthalten sein; Der Koordinatenpunkt liegt möglicherweise weiter als die Ansicht.
- Wenn distance in der Nähe des Charakters erreicht wird, stoppt das Gehen, aber der Modus bleibt aktiviert und setzt die Bewegung fort, wenn sich das Ziel entfernt. In der Nähe des Koordinatenpunktes ist die Aufgabe vollständig erledigt, wenn die Toleranz X/Y und die exakte Toleranz Z eingehalten werden. Der Befehl meldet beim Start keine garantierte Erreichbarkeit der Route.
- Follow(), Follow(0), MoverStop(), manuelle Maus-/Pfeilbewegungen, eine neue Skriptroute oder Standard-Client-Folgen beenden diesen Modus. TerminateAll/Terminate("all") stoppt ihn ebenfalls. Durch Abbrechen des noch laufenden Besitzerskripts wird es gestoppt Follow.
- Beide Modi enden, wenn sich die Karte oder der Charakter ändert, der Spieler stirbt oder die Verbindung getrennt wird. Das Verfolgen des Charakters stoppt außerdem, wenn das Ziel aus dem Speicher/der Ansicht verschwindet. Das spätere Erscheinen eines Ziels löst den Modus nicht automatisch aus: Es wird ein neues Follow benötigt.
- Durch das Schließen von IDE wird der Modus nicht beendet. Bei normalem Abschluss des laufenden Skripts bleibt Follow aktiviert. Eine Skriptpause ist selbst keine Pause für diesen Clientmodus; Verwenden Sie vor dem Anhalten Follow(0), wenn die Bewegung gestoppt werden muss.
- Pathfinder berechnet den Weg portionsweise im Spielthread; eine laufende Suche wird nicht neu gestartet. Normale Routenänderungen für ein Mobile erfolgen frühestens nach 500 ms. Nach Ablehnung oder Routenende ohne Annäherung betragen die ersten drei Wiederholungsabstände 1000 ms, danach 2000, 4000 und höchstens 5000 ms. Änderungen der Spieler- oder Zielkoordinaten X/Y/Z setzen den Fehlerzähler zurück; eine Zieländerung kann die Wartezeit auf 500 ms verkürzen. Für ein gültiges Mobile gibt es keine Gesamtgrenze der Wiederholungen: Der Modus kann ohne Bewegung aktiv bleiben. Verwenden Sie elapsed oder stoppen Sie ihn ausdrücklich. Eine Koordinatenaufgabe endet bei endgültigem Routenfehler.
- Follow startet keine Suche nach einem vermissten Ziel, teleportiert sich nicht und öffnet auch keine Türen. Bereits an den Server gesendete Schritte können nach einem Stoppbefehl beendet werden. In der Option Classic ohne Basic IDE ist der Skriptbefehl nicht verfügbar.
- Entfernungs-/Zeitfelder: distance – aktuelle Entfernung zum Ziel in Zellen max(abs(dx),abs(dy)); height ist die absolute Differenz Z in Welteinheiten; elapsed – Millisekunden ab Einführung dieses Follow. distance > 12 stoppt, wenn man sich weiter als 12-Zellen bewegt, elapsed >= 30000 – nach 30 Sekunden. Bei wiederholtem Erfolg beginnt Follow erneut zu zählen.
- Der Zustand deines Charakters: self.hp / self.mana / self.stam – aktuelle Werte; self.hppercent / self.manapercent / self.stampercent – Prozentsätze von 0..100 vom entsprechenden Maximum. Unbekanntes Maximum (<=0) bedeutet unbekannter Wert: Die Bedingung für dieses Merkmal funktioniert nicht und erhält nicht den fiktiven 0.
- Logische Felder deines Charakters: self.poisoned (vergiftet), self.paralyzed (gelähmt), self.hidden (versteckt). Werte 1/0. Zum Beispiel hört self.paralyzed = true auf zu folgen, wenn es gelähmt ist.
- Zielfelder: target.dead – tot, mobile, target.hidden – ausgeblendet, target.visible – sichtbar für den Client (nicht CheckLOS), target.hp / target.hppercent – geladen HP/interest. Wenn HP max unbekannt ist, wird die Bedingung HP nicht ausgelöst. Der Server kann die relative Skala HP des Charakters einer anderen Person senden, sodass hppercent für sie bequemer ist.
- Zusätzliche Zielfelder: target.notoriety - Status 0..7 (0 unbekannt, 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body – numerischer graphic des Körpers. Dies ist keine type-Kleidung. Beispielsweise beendet target.notoriety <> 2 die Unterstützung, wenn der Ally-Status verloren geht.
- Operatoren: "=", "<>", "<", "<=", ">", ">=". Die Gleichheit ist genau; Für Zinsen benötigen Sie normalerweise einen Schwellenwert von <= oder >=. Bei den Feldern wird die Groß-/Kleinschreibung nicht beachtet. Bedingungen sind Daten, die nicht von BASIC-Zeilen ausführbar sind: Beliebige Befehle oder Funktionsnamen in field werden nicht aufgerufen.
- Beim Aufruf wird eine Kopie der Bedingungen erfasst, einschließlich numerischer Schwellenwerte. Durch das Ändern des Quellarrays/der Quellvariablen wird der Modus nicht aktualisiert. Wiederholen Sie Follow mit dem neuen Array. Ein abgebrochener Modus wird nicht selbst wieder aufgenommen, wenn die Bedingung nicht mehr erfüllt ist.
- Die Bedingungen werden sowohl während der Bewegung als auch dann überprüft, wenn der Charakter bereits in der Nähe des Ziels steht. Eine reguläre Liste von bis zu 64-Elementen wird in einem Spielrahmen überprüft, die nächste Überprüfung erfolgt frühestens nach 250 ms. Die größere Liste enthält 64-Elemente pro Frame, dann eine Pause von 250 ms. Das elapsed-Feld stoppt möglicherweise später als der Schwellenwert für die Dauer der Prüfung/des Frames: Es handelt sich nicht um einen genauen Timer.
- Bis die erste Prüfung der gesamten Liste abgeschlossen ist, beginnt keine neue Route. Wenn die Bedingung bereits erfüllt ist, gibt Follow 1 für die akzeptierte Anforderung zurück und stoppt dann die Aktualisierung ohne den ersten Schritt. Möglicherweise wurden bereits Pakete mit Schritten aus der vorherigen Bewegung gesendet.
- Durch die neuen Bedingungen werden obligatorische Stoppgründe nicht deaktiviert: Verlust von Ziel/Spieler/Karte/Verbindung, Spielertod, Löschung des Besitzers, Terminate all und manuelle/andere Bewegung. Skriptcode wird im Spielthread nicht ausgeführt; Es werden nur die aufgeführten lokalen Werte überprüft.
- Koordinatenformen: Follow(x,y,z,distance,running) und Follow(x,y,z,distance,running,stopConditions). Die ersten fünf Argumente sind erforderlich. Follow(x,y,z) ist keine Kurzschreibweise für Koordinaten: Die drei Argumente bedeuten immer noch target,distance,running.
- Im Koordinatenmodus bedeutet distance in der Bedingung die verbleibende Entfernung entlang X/Y zum Punkt, height ist die absolute Differenz zu seinem Z; elapsed und alle self.* funktionieren wie gewohnt. Die Felder target.* sind ungültig: Der Punkt hat keinen HP, Körper oder Status. Der Versuch, sie zu übergeben, führt zu einem Skriptfehler, bis der alte Modus ersetzt wird.
- Die Bedingungen werden vor der ersten Route, während ihrer Berechnung und während der Bewegung des Charakters überprüft. Das Auslösen einer beliebigen Bedingung entfernt die Aufgabe und bricht den zugehörigen Pfad ab. Die Häufigkeit und Verarbeitung großer Listen entspricht dem Verfolgen eines Zeichens. Schritte, die bereits an den Server gesendet wurden, werden möglicherweise abgeschlossen.
- Die Koordinatenaufgabe endet, wenn der Punkt erreicht ist oder die Suche und Bewegung fehlschlägt bzw. endet, ohne ihn zu erreichen. Unendliche Wiederholungsversuche zu einem nicht erreichbaren Punkt werden nicht ausgelöst. Die üblichen internen Neuberechnungen von Pathfinder bei Hindernissen bleiben erhalten. Sobald der Vorgang abgeschlossen ist, wird die Aufgabe durch das Verlassen des Standorts nicht fortgesetzt.
- Wenn Pathfinder die letzten Schritte bereits gesendet und den Pfad abgeschlossen hat, diese Schritte jedoch noch ausgeführt werden/auf Bestätigung warten, prüft die Task weiterhin die Bedingungen. Die Warteschlange der gesendeten Schritte selbst wird nicht gelöscht: Sie muss vom normalen Serverbewegungs- und Bestätigungsmechanismus verarbeitet werden.
- Die Liste kann über List.Add in DO...LOOP oder FOR zusammengesetzt und dann einmal als letztes Argument der entsprechenden Form an checks.ToArray() übergeben werden. Es ist nicht erforderlich, Follow bei jeder Iteration erneut aufzurufen: Dadurch wird der Modus ersetzt und elapsed zurückgesetzt. Die Anzahl der Zeilen ist nicht auf eine kleine Anzahl beschränkt, aber der Satz unterstützter field ist auf die oben aufgeführten Felder beschränkt.
- Für Ihre eigenen Berechnungen und UND/ODER-Verknüpfungen verwenden Sie die übliche BASIC-Schleife: LOOP UNTIL (Bedingung1) OrElse (Bedingung2) und für die gleichzeitige Ausführung - AndAlso und Klammern. LOOP beendet nur die Schleife. Rufen Sie danach explizit UO.Follow(0) auf, vorzugsweise auf Finally. Diese Schleife und ihre Prüfungen bestehen, während das Skript ausgeführt wird. Das stopConditions-Array wird vom Client selbst auch nach dem normalen Abschluss des Skripts überprüft.
- Nach 2000 ms ohne Änderung der Spielerkoordinaten X/Y/Z kann Mobile-Follow eine neue Route zum unveränderten Ziel anfordern. Dies geschieht erst zum nächsten Versuchstermin, ohne laufende Suche, nach Abschluss von Player.Steps und der Walker-Warteschlange und sobald die Schrittrate einen weiteren Schritt erlaubt. Langsame Bewegung und ausstehende Bestätigungen bleiben berücksichtigt; gesendete Schritte werden nicht gelöscht. Koordinaten-Follow startet keine solche unbegrenzte äußere Wiederholung; seine Wiederherstellung übernimmt der begrenzte Pathfinder.
- Der gemeinsame Pathfinder speichert höchstens 8 temporäre Ausschlüsse gerichteter X/Y/Z-Übergänge für 2000 ms, ausschließlich aus abgelehnten Bewegungsschritten des aktiven Auftrags. Drehungen, unbekannte Sequenzen, Resynchronisierung und alte oder fremde Aufträge erzeugen keinen solchen Hinweis. Neue externe Aufträge und ungültiger Karten-/Spielerkontext löschen ihn. Die Suche in geladener Geometrie versucht einen Umweg; sie kennt nicht alle Serverhindernisse. Ohne X/Y/Z-Fortschritt des Spielers sind höchstens 8 interne Neuberechnungen mit mindestens 40 ms Abstand erlaubt. Fehlt ein vollständiger Weg oder ist das Budget erschöpft, endet die Route. Die Koordinatenaufgabe endet nach Abschluss gesendeter Schritte; Mobile-Follow kann nach seiner Wartezeit erneut versuchen.
- Der Controller vergleicht die Kennung seines Bewegungsauftrags statt nur AutoWalking: Ein natürliches Routenende gilt nicht als fremder Befehl. StopOwnedPath übergibt die gespeicherte Kennung an StopAutoWalkIfRequestGeneration. Ein neuer externer Auftrag beendet das alte Follow; dessen Stopp bricht die neuere fremde Route nicht ab.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. InjectionApiUO

Der Konstruktor registriert sieben Formen von UO.Follow: 0..4-Argument für Zeichen/Stopp, 5/6 für Punkt. Überprüft in 4/6-Formularen eine Reihe von Bedingungen.

Über IApiFollowBridge / IApiConditionalFollowBridge / IApiCoordinateFollowBridge übermittelt es eine Anfrage an den Client und gibt Integer 1 / 0 zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `InjectionApiUO`.

#### 2. Follow

Im Spielethread prüft es die Verfügbarkeit von Basic und startet den Controller.

Deaktiviert die vorherige Standardverfolgung nach Annahme eines neuen Ziels.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Follow`.

#### 3. Start

Überprüft Ziel und Distanz, merkt sich Karte, Spieler und Besitzer.

Ersetzt den vorherigen Modus erst nach erfolgreicher Überprüfung.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Start`.

#### 4. Update

Pathfinder berechnet den Weg portionsweise im Spielthread; eine laufende Suche wird nicht neu gestartet. Normale Routenänderungen für ein Mobile erfolgen frühestens nach 500 ms. Nach Ablehnung oder Routenende ohne Annäherung betragen die ersten drei Wiederholungsabstände 1000 ms, danach 2000, 4000 und höchstens 5000 ms. Änderungen der Spieler- oder Zielkoordinaten X/Y/Z setzen den Fehlerzähler zurück; eine Zieländerung kann die Wartezeit auf 500 ms verkürzen. Für ein gültiges Mobile gibt es keine Gesamtgrenze der Wiederholungen: Der Modus kann ohne Bewegung aktiv bleiben. Verwenden Sie elapsed oder stoppen Sie ihn ausdrücklich. Eine Koordinatenaufgabe endet bei endgültigem Routenfehler.

Nach 2000 ms ohne Änderung der Spielerkoordinaten X/Y/Z kann Mobile-Follow eine neue Route zum unveränderten Ziel anfordern. Dies geschieht erst zum nächsten Versuchstermin, ohne laufende Suche, nach Abschluss von Player.Steps und der Walker-Warteschlange und sobald die Schrittrate einen weiteren Schritt erlaubt. Langsame Bewegung und ausstehende Bestätigungen bleiben berücksichtigt; gesendete Schritte werden nicht gelöscht. Koordinaten-Follow startet keine solche unbegrenzte äußere Wiederholung; seine Wiederherstellung übernimmt der begrenzte Pathfinder.

In der Nähe des Ziels stoppt es den Weg und wartet auf seine nächste Bewegung, wobei es den Modus beibehält.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 5. Stop

Beschwört StopOwnedPath und reinigt das Ziel/Besitzer.

Der Controller vergleicht die Kennung seines Bewegungsauftrags statt nur AutoWalking: Ein natürliches Routenende gilt nicht als fremder Befehl. StopOwnedPath übergibt die gespeicherte Kennung an StopAutoWalkIfRequestGeneration. Ein neuer externer Auftrag beendet das alte Follow; dessen Stopp bricht die neuere fremde Route nicht ab.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Stop`.

#### 6. Parse

Im Skriptthread wird ein Array aus Zeichenfolgen, Feldnamen, Operatoren und numerischen Schwellenwerten überprüft.

Schafft unveränderliche Bedingungen; Der Fehler ersetzt nicht den vorherigen Modus.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs`; функция `Parse`.

#### 7. CheckStopConditions

Vor der Planung der Bewegung prüft es nicht mehr als 64 Bedingungen pro Frame; wartet nach einem vollständigen Durchlauf auf 250 ms.

Die erste Übereinstimmung ruft Stop auf; Große Listen werden nicht vollständig in einem Frame verarbeitet.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `CheckStopConditions`.

#### 8. StartAt

Überprüft Koordinaten, Toleranz, Spielerzustand und Kompatibilität der Bedingungen; Speichert einen Punkt auf der aktuellen Karte.

Gibt ein Zeichen der Annahme der Aufgabe zurück; Das ist noch nicht der Punkt, an dem wir angekommen sind.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `StartAt`.

#### 9. Update

Prüft die Bedingungen vor der Planung und während der aktiven Reise. Überträgt Pathfinder exakt Z und Toleranz X/Y.

Wenn ein Pfad erreicht, gestoppt oder fehlschlägt, wird die Aufgabe gelöscht. Die Titelnummer schützt das neue Uhrwerk.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 10. DelayRetry

Erhöht _failedPlans bis 32; dies begrenzt den Zähler, nicht die Versuche. Die ersten drei Fehler ergeben 1000 ms, danach 2000, 4000 und 5000 ms. Speichert _nextPlan = now + delay, ohne selbst einen Weg zu suchen oder einen Schritt zu senden.

```csharp
_nextPlan = now + delay;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `DelayRetry`.

#### 11. NotifyWalkDenied

Erhält den gespeicherten StepInfo vor dem Leeren der Warteschlange. Nur ein abgelehnter Bewegungsschritt des aktuellen Auftrags und desselben Spielers/der Karte speichert einen gerichteten XYZ-Übergang für 2000 ms in höchstens 8 Einträgen. Setzt bei AutoWalking _replanRequested; Suche und Schrittversand folgen später.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 12. RebuildPathFromCurrentPosition

Lehnt einen fehlenden Spieler oder 8 Versuche ohne X/Y/Z-Fortschritt ab. Behält Ziel/Regeln, setzt die Suche zurück, aktualisiert den Start, erhöht den Zähler und wartet mindestens 40 ms vor der nächsten Neuberechnung. true nimmt eine portionsweise Suche an, bestätigt keinen vollständigen Weg; false lehnt den Neuaufbau oder die synchrone Suche ab.

true nimmt eine portionsweise Suche an, bestätigt keinen vollständigen Weg; false lehnt den Neuaufbau oder die synchrone Suche ab.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

Für jeden Follow werden keine neuen Threads oder Warteschleifen erstellt. Der Controller wird zusammen mit dem Skriptmanager aktualisiert, unabhängig vom geöffneten IDE-Fenster.


## Beispiele

### Laufen Sie dem letzten Ziel hinterher

```vb
SUB Main()
    # Wählen Sie zunächst den Charakter/NPC mit einem normalen Spielziel aus.
    VAR leader = UO.GetSerial("lasttarget")
    # Nur target: distance=1, running=true.
    VAR accepted = UO.Follow(leader)
    IF accepted = true THEN
        UO.Print("Following is enabled; script continues")
    ELSE
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- leader - serial des letzten Ziels. Die Einheit bestätigt die Annahme des Regimes, nicht die Ankunft. Nach END SUB funktioniert der Modus weiter, bis das Ziel stoppt/verliert.

### Gehen Sie drei Quadrate lang und bleiben Sie dann stehen

```vb
SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    # target=leader, distance=3 Zellen, running=false.
    IF UO.Follow(leader, 3, false) = 1 THEN
        # Das Skript kann frei für andere Arbeiten verwendet werden. Hier warten wir 10 Sekunden.
        WAIT(10000)
        UO.Follow(0)
        UO.Print("Following stopped")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WAIT wird in Millisekunden gemessen. Follow(0) schaltet den allgemeinen Folgemodus aus; Nachfolgende Bewegungen des Ziels verursachen keine Bewegung mehr.

### Begrenzen Sie die Reisezeit und stellen Sie sicher, dass es ausgeschaltet ist

```vb
SUB Main()
    # Der Name leader wird zuvor über AddObject gespeichert.
    VAR leader = UO.GetSerial("leader")
    IF UO.Follow(leader, 2, true) = 0 THEN
        UO.Print("Cannot start following")
        RETURN
    END IF
    TRY
        VAR attempts = 0
        WHILE attempts < 20 AND UO.Exists(leader)
            # Wir veröffentlichen Follow nicht in einem Zyklus erneut – der Modus beobachtet bereits das Ziel.
            WAIT(500)
            attempts = attempts + 1
        WEND
    FINALLY
        # Ohne Argumente – hör auf. Hier geht es nicht darum, ein neues Ziel zu wählen.
        UO.Follow()
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- distance=2, running=true; maximale 20-Erwartungen für 500 ms. Exists prüft, ob ein Objekt vorhanden ist, nicht jedoch, ob der Pfad erreichbar ist. FINALLY stoppt den Modus bei normalem Beenden/Fehler; Die Notfallstornierung durch den Eigentümer erfolgt zusätzlich durch den Kunden.

### Stoppen Sie nach Entfernung, Ihrem HP oder Ihrer Zeit

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Benutzerdefinierte Funktion: Erstellt eine einzelne Bedingungszeile.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    DIM conditions[2] # Drei Bedingungen: Indizes 0, 1, 2.
    conditions[0] = StopWhen("distance", ">", 12)
    conditions[1] = StopWhen("self.hppercent", "<=", 40)
    conditions[2] = StopWhen("elapsed", ">=", 30000)
    # distance=2 ist hier die Verfolgungsentfernung, nicht der Grenzwert. 12 ist höher.
    VAR accepted = UO.Follow(leader, 2, true, conditions)
    IF accepted = 0 THEN
        UO.Print("Cannot follow this target")
    END IF
    # Das Skript endet, der Client setzt die Unterstützung und Prüfung fort.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Anhalten unter JEDER Bedingung: Das Ziel ist weiter als 12-Zellen ODER unser HP ist nicht mehr als 40 % ODER 30 Sekunden sind vergangen. Dies ist nicht AND. StopWhen ist vollständig angegeben, es kann nach Include verschoben werden. Eins bedeutet Akzeptanz, nicht Ankunft.

### Fügen Sie Bedingungen über eine Liste ohne vordefinierte Größe hinzu

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Benutzerdefinierte Funktion: Erstellt eine einzelne Bedingungszeile.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("target.hidden", "=", true))
    checks.Add(StopWhen("target.dead", "=", true))
    checks.Add(StopWhen("target.notoriety", "<>", 2))
    checks.Add(StopWhen("self.stam", "<=", 5))
    checks.Add(StopWhen("height", ">", 16))
    # Sie können checks.Add(...) für andere Bedingungen/Schwellenwerte hinzufügen.
    VAR leader = UO.GetSerial("lasttarget")
    VAR conditions = checks.ToArray()
    UO.Follow(leader, 2, false, conditions)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Wir hören auf, wenn das Ziel verschwunden/gestorben ist/nicht mehr Ally ist, nicht mehr als 5 Ausdauer übrig ist oder der Unterschied in Z 16 überschritten hat. false bedeutet gehen. ToArray übergibt eine Liste von Bedingungszeilen; Die Größe wird nicht im Voraus angegeben. Wenn das Ziel nicht mehr Ally ist, wird die Bewegung nicht beginnen.

### Folgen Sie ihm bis zur Annäherung und schalten Sie den Modus dann vollständig aus

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Benutzerdefinierte Funktion: Erstellt eine einzelne Bedingungszeile.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    DIM conditions[1]
    conditions[0] = StopWhen("distance", "<=", 3)
    conditions[1] = StopWhen("elapsed", ">=", 15000)
    # Der reguläre Follow in der Nähe des Ziels bleibt aktiv. Bedingung distance<=3
    # Schaltet den Modus vollständig aus: Wir verfolgen den weiteren Abgang des Ziels nicht mehr.
    UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eingehaltener Abstand 1, Stoppbedingung <=3; Wenn Sie alle 250 ms überprüfen, wird der Erfolg möglicherweise mit einer Verzögerung festgestellt. Das 15000-ms-Timeout ermöglicht keine unbegrenzte Unterstützung. Die Rückgabe von Follow bedeutet immer noch Akzeptanz und nicht das Erreichen von drei Feldern.

### Sammeln Sie Bedingungen in DO ... LOOP: Stoppen Sie bei Status 5 oder 6

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Benutzerdefinierte Funktion: Erstellt eine einzelne Bedingungszeile.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    # Bearbeiten Sie die Liste: Hier gibt es zwei Status, Sie können jedoch weitere hinzufügen.
    VAR statuses = List()
    statuses.Add(5) # Enemy.
    statuses.Add(6) # Murderer.
    VAR checks = List()
    VAR index = 0
    DO WHILE index < statuses.Count()
        checks.Add(StopWhen("target.notoriety", "=", statuses[index]))
        index += 1
    LOOP
    # Wir fügen der erstellten Liste Bedingungen eines anderen Typs hinzu.
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # Ein Aufruf legt die gesamte Liste fest, nicht nur die letzte Zeile.
    VAR accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray())
    IF accepted = 0 THEN
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- DO WHILE erfasst eine separate Bedingung für jedes Element von statuses. Stoppen Sie bei Status 5 ODER 6, besitzen Sie HP <=40% ODER nach 30000 ms. Ein leerer statuses überspringt die Schleife, die nächsten beiden Bedingungen bleiben jedoch bestehen. Fügen Sie neue Zeilen bis Follow hinzu; Eine nachträgliche Änderung an List ändert nichts an der bereits installierten Kopie. Für background-Prüfungen muss der Schleifenkörper nicht wiederholt werden.

### Eigene Ausdrücke in LOOP UNTIL und ein obligatorischer Stopp in Finally

```vb
FUNCTION StopEscort(leader, startedAt)
    # Skriptfunktion, keine Feldzeichenfolge stopConditions.
    # HP wird hier in Gesundheitseinheiten angegeben, nicht in Prozent.
    RETURN (UO.GetDistance(leader) > 12) OrElse (UO.GetHP("self") <= 30) OrElse (Now() - startedAt >= 30000)
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    VAR startedAt = Now() # Millisekunden; nicht UO.Timer().
    # Wir prüfen auch vor dem ersten Schritt/Warten.
    # GetSerial gibt die Zeichenfolge hex zurück, daher vergleichen wir sie mit der Zeichenfolge Null.
    IF leader = "0x00000000" OrElse StopEscort(leader, startedAt) THEN
        RETURN
    END IF
    IF UO.Follow(leader, 2, true) = 0 THEN
        RETURN
    END IF
    TRY
        DO
            UO.Wait(250) # Wir fragen das Spiel nicht kontinuierlich ab, ohne zu warten.
        LOOP UNTIL StopEscort(leader, startedAt)
    FINALLY
        # Durch das Beenden von LOOP wird die Hintergrundverfolgung nicht automatisch deaktiviert.
        UO.Follow(0)
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- StopEscort(leader, startedAt) gibt Boolean-kompatibel zurück. 1/0: Das Ziel ist weiter als 12-Zellen ODER seine eigenen HP <=30 ODER 30 Sekunden sind vergangen. Fügen Sie OrElse (another_condition) hinzu. Für eine obligatorische Kombination aus zwei Prüfungen verwenden Sie (BedingungA AndAlso BedingungB). Unbekannt HP kann als 0 gelesen werden; Das Beispiel weigert sich dann zu starten. Während das Skript ausgeführt wird, überprüft es Ausdrücke etwa alle 250 ms; Durch das Anhalten des Skripts werden diese Prüfungen angehalten. Finally sendet einen Stopp bei normalem Beenden/Fehler; Die Stornierung durch den Eigentümer wird zusätzlich vom Kunden verfolgt. Wenn das Ziel verschwunden ist und der Client Follow bereits gestoppt hat, endet dieser Zyklus gemäß seinen Bedingungen, spätestens bei der Timeout-Prüfung. Um nach END SUB zu arbeiten, verwenden Sie das vierte Argument wie in den vorherigen Beispielen.

### Führen Sie den genauen Eintrag X, Y, Z aus

```vb
SUB Main()
    # Ersetzen Sie die Koordinaten und Z durch einen zugänglichen Punkt auf Ihrer Karte.
    # distance=0: exakt X/Y; running=true: läuft.
    VAR accepted = UO.Follow(1445, 1690, 0, 0, true)
    IF accepted = 0 THEN
        UO.Print("Coordinate task was not accepted")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Fünf Argumente: X=1445, Y=1690, Z=0, Toleranz X/Y=0, Lauf. Die Rückgabe von 1 weist auf eine Annahme und eine nicht abgeschlossene Ankunft hin. Sobald Sie dort angekommen sind, wird die Aufgabe vollständig deaktiviert. Um manuell vorzeitig zu stoppen, rufen Sie UO.Follow(0) auf.

### Auf den Punkt gebracht mit einem Stopp entsprechend Ihrer HP, Lähmung oder Zeit

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Benutzerdefinierte Funktion: Erstellt eine einzelne Bedingungszeile.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("self.paralyzed", "=", true))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # Eine Herausforderung: Punkt, Eintritt in zwei Zellen, Lauf, die gesamte Reihe von Bedingungen.
    UO.Follow(1445, 1690, 0, 2, true, checks.ToArray())
    # END SUB deaktiviert Kundenprüfungen während der Reise nicht.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Bei HP <=40 %, Lähmung oder nach 30 Sekunden stoppt der Client den aktuellen Pfad. Andernfalls endet die Aufgabe innerhalb von zwei Zellen X/Y von (1445,1690), streng genommen bei Z=0. Die Kontrollen werden sowohl während der Wegfindung als auch während der Bewegung fortgesetzt. Dies ist keine einmalige Kontrolle vor dem Start. target.* gilt hier nicht.

### Gehen Sie zum Punkt, aber beenden Sie die Eskorte drei Zellen davor

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Benutzerdefinierte Funktion: Erstellt eine einzelne Bedingungszeile.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("distance", "<=", 3))
    checks.Add(StopWhen("height", ">", 16))
    checks.Add(StopWhen("elapsed", ">=", 20000))
    # Der Punkt liegt zehn Zellen östlich der aktuellen Position.
    VAR x = UO.GetX("self") + 10
    VAR y = UO.GetY("self")
    VAR z = UO.GetZ("self")
    UO.Follow(x, y, z, 0, false, checks.ToArray())
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- distance=0 im Aufruf gibt eine genaue Ankunft an, aber die Bedingung distance<=3 beendet die Aufgabe früher, wenn die nächste Prüfung eine solche Entfernung feststellt. false bedeutet Gehen. Der Unterschied Z>16 oder 20000 ms stoppt die Aufgabe ebenfalls. Die Richtung garantiert keine Passierbarkeit; Ersetzen Sie den Offset durch Ihren Routenpunkt.

## Normale Bewegungsgeschwindigkeit

Mindestabstand zwischen Schritten: zu Fuß — Gehen 400 ms, Laufen 200 ms; beritten — Gehen 200 ms, Laufen 100 ms.

Dies sind Client-Grenzen, keine automatisch erkannten Shard-Einstellungen. Server-Geschwindigkeitsmodi und Flug werden gesondert berücksichtigt. Skripttimer können verlangsamen, diese Grenzen aber nicht unterschreiten.

Schritte, Routen, Follow, Maus/Tastatur und Karte teilen die Warteschlange der Figur. Routenwechsel, Drehung oder serverseitige Positionskorrektur löschen die verbleibende Pause nach einer Schrittanfrage nicht. Nach einer Verzögerung werden keine beschleunigten Schritte nachgeholt. Bestätigungen, Hindernisse und schlechte Verbindung können die Bewegung verlangsamen.

---

[ru](API-UO-Follow) · [en](API-UO-Follow-en) · [uk](API-UO-Follow-uk) · [de](API-UO-Follow-de) · [fr](API-UO-Follow-fr) · [it](API-UO-Follow-it) · [es](API-UO-Follow-es) · [zh-tw](API-UO-Follow-zh-tw) · [ja](API-UO-Follow-ja) · [ko](API-UO-Follow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
