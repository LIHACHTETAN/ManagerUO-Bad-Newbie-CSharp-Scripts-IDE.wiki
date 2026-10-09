# UO.SetEvent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Aktiviert oder deaktiviert die Überwachung von Änderungen im Zustand des Charakters und ermöglicht Ihnen die Auswahl einer einmaligen oder sich wiederholenden Reaktion. Sie können beispielsweise die verbleibenden target nach dem Tod einmalig abbrechen oder Warnungen bei geringer Ausdauer erhalten. Der Handler wird getrennt von der Bedingung angegeben. Das Hauptskript sollte weiterhin UO.Wait ausführen.

## Genaue Syntax

```text
UO.SetEvent(name:Any, stateValue:Any) -> Unit
UO.SetEvent(name:Any, stateValue:Any, repeatOrHandler:Any) -> Unit
UO.SetEvent(nameValue:Any, stateValue:Any, repeatValue:Any, subNameValue:Any) -> Unit
```

## Parameter

- `name` — Eine Zeichenfolge mit einem von fünf Namen: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Der Fall ist nicht wichtig; Das Präfix ev ist akzeptabel, zum Beispiel evChangeMana. Leerzeichen an den Rändern werden entfernt. Es gibt keinen numerischen Veranstaltungskatalog; Ein beliebiger Name erstellt kein neues Ereignis.
- `nameValue` — Gleicher Ereignisname wie name; Dies ist der Name des ersten Parameters in einer Form mit vier Argumenten, kein optionaler Wert.
- `stateValue` — True/1 schaltet die Überwachung ein, False/0 meldet sich ab. Übergeben Sie boolesche Werte ohne Anführungszeichen. Bei einer numerischen Konvertierung enthält jede Ganzzahl ungleich Null eine Beobachtung. Beim Deaktivieren wird nicht gewartet oder ein bereits ausgeführter Handler gestoppt.
- `repeatOrHandler` — Das dritte Argument verfolgt zwei Zwecke. Eine nicht numerische, nicht leere Zeichenfolge, z. B. "OnManaChanged", gibt einen Handler für die automatische Wiederholung an. Zahl/Boolean gibt nur Wiederholung an: False/0 – eine Operation, True/1 – Wiederholung; In diesem Formular ist kein Handler zugewiesen. Die Zeichenfolge "1" ist ebenfalls numerisch und nicht der Name der Prozedur. Verwenden Sie für einen einmaligen Handler vier Argumente.
- `repeatValue` — In einem Formular mit vier Argumenten: False/0 – löscht das Abonnement nach dem ersten erkannten Übergang, True/1 – belässt es für die nächsten Änderungen. Ein einmaliges Abonnement wird auch gekündigt, wenn der Handler nicht gefunden wird oder der Manager den Start ablehnt; Verwechseln Sie die Erkennung eines Ereignisses nicht mit dem erfolgreichen Abschluss eines Verfahrens.
- `subNameValue` — Die Zeichenfolge ist der Name der geladenen barrierefreien Prozedur SUB ohne erforderliche Argumente, zum Beispiel "OnHealthChanged". Es wird der Name übergeben, nicht der Aufruf mit Klammern. Eine Leer-/Leerzeichenzeichenfolge mit stateValue=True ermöglicht die Beobachtung OHNE Handler. Übergeben Sie zum Deaktivieren stateValue=False. Gültige kompatible Präfixe "exec " und "_exec " werden entfernt; Ein einfacher Name ist vorzuziehen. Die Prozedur muss im geladenen Skript vorhanden sein, darf nicht Private sein und den Test erfolgreich bestehen.

## Rückgabewert

Unit – kein Wert. Aufruf als separate Leitung, ohne VAR result = und ohne Vergleich mit True/1. Durch den Abschluss der Registrierung wird nicht bestätigt, dass der Handler gefunden oder gestartet wurde oder dass der Server eine Aktion ausgeführt hat. Wenn der Prozedurname im Ereignis nicht gefunden wird, erfolgt der Aufruf nicht.

## Verhalten

- Zwei Argumente: False deaktiviert das Ereignis; True ermöglicht eine wiederholbare Beobachtung ohne Handler. Eine Prozedur mit einem übereinstimmenden Namen wird nicht automatisch ersetzt. Dieses Formular gibt keinen Befund zurück und ersetzt nicht die HP/Mana/Dead-Prüfung.
- Drei Argumente: eine nicht leere Zeichenfolge, die nicht als Ganzzahl erkannt wird, als Prozedurname behandelt wird und Wiederholungen enthält; numerischer Wert/Boolean gibt repeat ohne Handler an. Übergeben Sie für ein klares Arbeitsszenario den Namen SUB oder verwenden Sie alle vier Argumente.
- Die vier Argumente geben explizit den Ereignisnamen, die Aktivierung, die Wiederholung und den Handler an. Beide booleschen Parameter werden ohne Anführungszeichen geschrieben. FALSE/0 = one-shot: Das Abonnement wird nach dem ersten erkannten Übergang abgemeldet, nicht nach Beendigung des Handlers.
- Durch die erneute Registrierung eines Ereignisses werden dessen vorherige Einstellungen ersetzt und der aktuelle Status als neuer Referenzpunkt gespeichert. Abonnements SetEvent und SetEventProc für einen normalisierten Namen innerhalb eines Skripts verwenden einen Datensatz und werden nicht kumuliert.
- ChangeHitPoints vergleicht den aktuellen HP self mit dem vorherigen Snapshot; Löst sowohl beim Verlust als auch bei der Wiederherstellung der Gesundheit aus. ChangeMana und ChangeStamina reagieren in beide Richtungen ähnlich. Es geht nicht nur um Schaden, Manaverbrauch oder Erschöpfung.
- Death wird beim Übergang lebendig → tot ausgelöst. Das Registrieren eines bereits toten Zeichens ruft nicht sofort den Handler auf; Ein erneutes Sterben nach der Auferstehung kann es erneut auslösen.
- SeeNewPlayer vergleicht die Menge der geladenen mobiles, mit Ausnahme von 0 und self. Der Name bedeutet nicht, dass der tatsächliche Spieler getestet wird: Dazu gehören NPC und Kreaturen. Ein oder mehrere neue serial pro Prüfung verursachen einen Startversuch. Auch die Rückkehr des ausgeschiedenen mobile aus dem geladenen Set kann als Neuauftritt gewertet werden. ID wird nicht an den Handler übergeben – die notwendigen Objekte müssen separat gefunden werden.
- UO.Wait unterteilt die Wartezeit in Intervalle von bis zu 25 ms und prüft nach jedem Intervall, ob Ereignisse vorliegen. Wait(0) führt ebenfalls eine Prüfung durch. Hierbei wird der verfügbare Status abgefragt, anstatt jedes Netzwerkpaket abzufangen: Schnelle Änderungen und Rückgaben zwischen Überprüfungen können übersehen werden. In einem Rechenzyklus ohne UO.Wait oder nach Abschluss von Main erfolgt keine ständige Überwachung.
- Der Handler wird über den Prozedurmanager getrennt vom wartenden Main gestartet. Verlassen Sie sich nicht darauf, dass es synchron ausgeführt wird oder lokales VAR gemeinsam nutzt. Das erneute Starten einer bereits laufenden Prozedur und das Festlegen der Prozedur, um überlappende Prozeduren zu verhindern, kann den Start blockieren. Halten Sie die Mitarbeiter kurz; Wenn das Verbot paralleler Verfahren aktiviert ist, überprüfen Sie den Status direkt in der Hauptschleife.
- Ein Abonnement bezieht sich auf eine Instanz eines laufenden Skripts. Schießen Sie es in Main, der es erstellt hat: Der gleichnamige Befehl in einem separat gestarteten Handler ändert seine eigenen Abonnements. Durch das Aufheben der Registrierung wird ein bereits ausgeführter Handler nicht gestoppt. Verwenden Sie TRY/FINALLY für eine normale Ausgabe oder einen behandelbaren Fehler. Force Stop stoppt auch die weitere Abfrage dieses Skripts.
- Ein unbekannter, nicht leerer Ereignisname wird bei der Registrierung mit einer Systemmeldung abgewiesen. Ein leerer Name bringt nichts. Das Vorhandensein eines Handlers wird nur bei Auslösung überprüft. Es ist besser, einen Fehler im Namen im Voraus über SubExists zu erkennen und das Skript in IDE zu überprüfen.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. SetEvent

Normalisiert Namen und speichert den ersten Snapshot über CaptureLegacyEventSnapshot.

Ein nicht unterstütztes Ereignis bleibt nicht aktiv; Der neue Handler ersetzt den alten für diesen Namen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 2. CaptureLegacyEventSnapshot

Liest HP, mana, stamina, dead und geladenes mobiles, außer self und 0.

Erstellt Anfangswerte, um spätere Änderungen zu erkennen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 3. WaitWithEvents

Unterteilt die Wartezeit in Intervalle von bis zu 25 ms. Nach jedem Aufruf DispatchLegacyEvents; Zero Wait führt auch eine Prüfung durch.

Das Skript gibt dem Client die Möglichkeit, den Status zu aktualisieren und den Abbruch zu verarbeiten.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 4. DispatchLegacyEvents

Vergleicht das neue Bild mit dem vorherigen. Für eine Gruppe neuer mobiles reicht ein neuer serial. Aktualisiert den Snapshot und prüft, ob die Prozedur vorhanden ist.

Wenn eine Änderung erkannt wird, werden bridge.Exec(handler) aufgerufen. Ereignisparameter werden nicht übergeben; Das wiederkehrende Abonnement bleibt bestehen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 5. Exec

Findet die geladene Prozedur und übergibt sie an den Manager.

Wenn die Prozedur nicht gefunden wird, erfolgt der Start nicht.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 6. RunProcedure

Überprüft Verfügbarkeit, Optionen, Stornierung und gleichzeitige Startlimits.

Asynchron starten; Unit ist keine Bestätigung, dass der Handler den Vorgang abgeschlossen hat.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

Formulare mit zwei und drei Argumenten werden auf SetEvent(name, state, repeat, handler) reduziert. Die folgenden Beispiele enthalten alle Handler und deaktivieren Abonnements beim Beenden.


## Beispiele

### Unvollendetes target einmal nach dem Tod abbrechen

```vb
SUB OnFirstDeath()
    # Der Handler wird separat ausgeführt und erhält keine Argumente.
    IF UO.Targeting() THEN
        UO.CancelTarget()
        UO.Print("Death detected: active targeting cancelled")
    ELSE
        UO.Print("Death detected: no active target")
    END IF
END SUB

SUB Main()
    # True – aktivieren; False – nur die erste Änderung lebendig -> tot.
    UO.SetEvent("Death", True, False, "OnFirstDeath")
    TRY
        UO.Wait(8000)
    FINALLY
        # Dies ist auch nützlich, wenn kein Todesfall vorliegt: Wir lassen das Abonnement nicht aktiv.
        UO.SetEvent("Death", False)
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Beobachtung dauert acht Sekunden. Death ruft nicht sofort einen Handler für einen bereits toten Charakter auf. Das zweite Todesereignis nach der Auferstehung wird in diesem Beispiel nicht mehr verarbeitet.
- Der Handler überprüft den aktiven Cursor des Ziels zur Ausführungszeit und ruft erst dann CancelTarget auf. Eine vorbereitete Warteschlange ohne aktiven Cursor wird in diesem Beispiel nicht abgebrochen. Das Skript lässt den Charakter nicht wieder auferstehen, stoppt nicht alle Skripte und beendet Main nicht. Führen Sie das Beispiel nicht aus, wenn Sie das Ziel aktiv halten möchten.

### Wiederholte Ausdauerwarnung: Kurzform

```vb
SUB OnFatigue()
    # Ereignis bedeutet jede Änderung und IF wählt einen niedrigen Wert.
    VAR staminaNow = UO.Stamina()
    IF staminaNow < 10 THEN
        UO.Print("Stamina is " + CStr(staminaNow) + ": consider resting")
    END IF
END SUB

SUB Main()
    # Die Zeichenfolge im dritten Argument gibt SUB an; Wiederholung aktiviert.
    UO.SetEvent("evChangeStamina", True, "OnFatigue")
    TRY
        FOR tick = 1 TO 24
            UO.Wait(250)
        NEXT
    FINALLY
        # evChangeStamina und ChangeStamina sind ein normalisierter Name.
        UO.SetEvent("ChangeStamina", False)
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 24 × 250 ms – sechs Sekunden. 10 ist unser Schwellenwert im Handler, nicht das zusätzliche Argument SetEvent. Die Erhöhung der Ausdauer wird ebenfalls durch den Handler verursacht, bei einem Wert von 10 wird die Meldung jedoch nicht angezeigt.
- True, "OnFatigue" unterscheidet sich von True, True: Die letztere Option spezifiziert eine Wiederholung ohne Prozedur. Das Skript erhöht weder die Ausdauer noch verändert es die Servergeschwindigkeit.

### Wechseln Sie den Mana-Handler, ohne Abonnements anzusammeln

```vb
SUB OnManaLog()
    UO.Print("Mana now: " + CStr(UO.Mana()))
END SUB

SUB OnLowMana()
    # In der zweiten Phase warnen wir nur vor einem niedrigen Wert.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: check the cost before casting")
    END IF
END SUB

SUB Main()
    UO.SetEvent("ChangeMana", True, True, "OnManaLog")
    TRY
        UO.Wait(2000)
        # Ersetzen Sie den Handler. OnManaLog startet nicht mehr.
        UO.SetEvent("ChangeMana", True, True, "OnLowMana")
        UO.Wait(3000)
    FINALLY
        UO.SetEvent("ChangeMana", False)
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- In den ersten zwei Sekunden löst jede erkannte Änderung OnManaLog aus. Für die nächsten drei Sekunden wird OnLowMana verwendet. Durch die Registrierung eines zweiten Handlers wird dieser nicht selbst ausgelöst.
- Durch den Austausch wird der bereits laufende alte Vorgang nicht unterbrochen. Diese kurzen Handler verwenden keine lokalen Variablen Main. Wenn die Auferlegung von Verfahren verboten ist, kann der Manager den Start ablehnen. Überprüfen Sie für diesen Modus Mana direkt in Main.

---

[ru](API-UO-SetEvent) · [en](API-UO-SetEvent-en) · [uk](API-UO-SetEvent-uk) · [de](API-UO-SetEvent-de) · [fr](API-UO-SetEvent-fr) · [it](API-UO-SetEvent-it) · [es](API-UO-SetEvent-es) · [zh-tw](API-UO-SetEvent-zh-tw) · [ja](API-UO-SetEvent-ja) · [ko](API-UO-SetEvent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
