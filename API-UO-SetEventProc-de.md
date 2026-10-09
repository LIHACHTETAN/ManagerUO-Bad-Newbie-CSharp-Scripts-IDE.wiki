# UO.SetEventProc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Weist eine Prozedur zu, die der Client ausführt, wenn sich ein beobachteter Zustand ändert: beispielsweise wenn Gesundheit verloren geht, Mana sich ändert oder ein neues mobile erscheint. Ermöglicht die Trennung der Reaktion vom Hauptzyklus. Die Registrierung selbst löst nichts aus: Das Hauptskript muss weiterhin UO.Wait ausführen, damit die Engine Zustände vergleichen kann.

## Genaue Syntax

```text
UO.SetEventProc(Eventname:Any, Procname:Any) -> Unit
```

## Parameter

- `Eventname` — Eine Zeichenfolge mit einem von fünf Namen: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Der Fall ist nicht wichtig; Das Präfix ev ist akzeptabel, zum Beispiel evChangeMana. Leerzeichen an den Rändern werden entfernt. Es gibt keinen numerischen Veranstaltungskatalog; Ein beliebiger Name erstellt kein neues Ereignis.
- `Procname` — Die Zeichenfolge ist der Name der geladenen barrierefreien Prozedur SUB ohne erforderliche Argumente, zum Beispiel "OnHealthChanged". Es wird der Name übergeben, nicht der Aufruf mit Klammern. Eine Leer-/Leerzeichenzeile beendet das Abonnement dieses Abonnements. Gültige kompatible Präfixe "exec " und "_exec " werden entfernt; Ein einfacher Name ist vorzuziehen. Die Prozedur muss im geladenen Skript vorhanden sein, darf nicht Private sein und den Test erfolgreich bestehen.

## Rückgabewert

Unit – kein Wert. Aufruf als separate Leitung, ohne VAR result = und ohne Vergleich mit True/1. Durch den Abschluss der Registrierung wird nicht bestätigt, dass der Handler gefunden oder gestartet wurde oder dass der Server eine Aktion ausgeführt hat. Wenn der Prozedurname im Ereignis nicht gefunden wird, erfolgt der Aufruf nicht.

## Verhalten

- Beide Argumente sind erforderlich. Das Abonnement ist wiederkehrend: Neu erkannte Änderungen führen zu neuen Startversuchen. In einem laufenden Skript wird ein Handler einem normalisierten Ereignisnamen zugewiesen; Durch die erneute Registrierung wird dieser ersetzt und der ursprüngliche Snapshot aktualisiert. SetEventProc(event, "") meldet sich im selben Skript ab. Für eine einmalige Reaktion verwenden Sie SetEvent(event, True, False, "Handler").
- ChangeHitPoints vergleicht den aktuellen HP self mit dem vorherigen Snapshot; Löst sowohl beim Verlust als auch bei der Wiederherstellung der Gesundheit aus. ChangeMana und ChangeStamina reagieren in beide Richtungen ähnlich. Es geht nicht nur um Schaden, Manaverbrauch oder Erschöpfung.
- Death wird beim Übergang lebendig → tot ausgelöst. Das Registrieren eines bereits toten Zeichens ruft nicht sofort den Handler auf; Ein erneutes Sterben nach der Auferstehung kann es erneut auslösen.
- SeeNewPlayer vergleicht die Menge der geladenen mobiles, mit Ausnahme von 0 und self. Der Name bedeutet nicht, dass der tatsächliche Spieler getestet wird: Dazu gehören NPC und Kreaturen. Ein oder mehrere neue serial pro Prüfung verursachen einen Startversuch. Auch die Rückkehr des ausgeschiedenen mobile aus dem geladenen Set kann als Neuauftritt gewertet werden. ID wird nicht an den Handler übergeben – die notwendigen Objekte müssen separat gefunden werden.
- UO.Wait unterteilt die Wartezeit in Intervalle von bis zu 25 ms und prüft nach jedem Intervall, ob Ereignisse vorliegen. Wait(0) führt ebenfalls eine Prüfung durch. Hierbei wird der verfügbare Status abgefragt, anstatt jedes Netzwerkpaket abzufangen: Schnelle Änderungen und Rückgaben zwischen Überprüfungen können übersehen werden. In einem Rechenzyklus ohne UO.Wait oder nach Abschluss von Main erfolgt keine ständige Überwachung.
- Der Handler wird über den Prozedurmanager getrennt vom wartenden Main gestartet. Verlassen Sie sich nicht darauf, dass es synchron ausgeführt wird oder lokales VAR gemeinsam nutzt. Das erneute Starten einer bereits laufenden Prozedur und das Festlegen der Prozedur, um überlappende Prozeduren zu verhindern, kann den Start blockieren. Halten Sie die Mitarbeiter kurz; Wenn das Verbot paralleler Verfahren aktiviert ist, überprüfen Sie den Status direkt in der Hauptschleife.
- Ein Abonnement bezieht sich auf eine Instanz eines laufenden Skripts. Schießen Sie es in Main, der es erstellt hat: Der gleichnamige Befehl in einem separat gestarteten Handler ändert seine eigenen Abonnements. Durch das Aufheben der Registrierung wird ein bereits ausgeführter Handler nicht gestoppt. Verwenden Sie TRY/FINALLY für eine normale Ausgabe oder einen behandelbaren Fehler. Force Stop stoppt auch die weitere Abfrage dieses Skripts.
- Ein unbekannter, nicht leerer Ereignisname wird bei der Registrierung mit einer Systemmeldung abgewiesen. Ein leerer Name bringt nichts. Das Vorhandensein eines Handlers wird nur bei Auslösung überprüft. Es ist besser, einen Fehler im Namen im Voraus über SubExists zu erkennen und das Skript in IDE zu überprüfen.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Ein leeres Procname führt zu einer Auslösung über SetEvent. Nicht leer ermöglicht ein wiederkehrendes Abonnement.

Gibt Unit zurück und ruft den Handler während der Registrierung nicht auf.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetEvent

Normalisiert Namen und speichert den ersten Snapshot über CaptureLegacyEventSnapshot.

Ein nicht unterstütztes Ereignis bleibt nicht aktiv; Der neue Handler ersetzt den alten für diesen Namen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 3. CaptureLegacyEventSnapshot

Liest HP, mana, stamina, dead und geladenes mobiles, außer self und 0.

Erstellt Anfangswerte, um spätere Änderungen zu erkennen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 4. WaitWithEvents

Unterteilt die Wartezeit in Intervalle von bis zu 25 ms. Nach jedem Aufruf DispatchLegacyEvents; Zero Wait führt auch eine Prüfung durch.

Das Skript gibt dem Client die Möglichkeit, den Status zu aktualisieren und den Abbruch zu verarbeiten.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 5. DispatchLegacyEvents

Vergleicht das neue Bild mit dem vorherigen. Für eine Gruppe neuer mobiles reicht ein neuer serial. Aktualisiert den Snapshot und prüft, ob die Prozedur vorhanden ist.

Wenn eine Änderung erkannt wird, werden bridge.Exec(handler) aufgerufen. Ereignisparameter werden nicht übergeben; Das wiederkehrende Abonnement bleibt bestehen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 6. Exec

Findet die geladene Prozedur und übergibt sie an den Manager.

Wenn die Prozedur nicht gefunden wird, erfolgt der Start nicht.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 7. RunProcedure

Überprüft Verfügbarkeit, Optionen, Stornierung und gleichzeitige Startlimits.

Asynchron starten; Unit ist keine Bestätigung, dass der Handler den Vorgang abgeschlossen hat.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

Nachfolgend finden Sie eigenständige Skripte mit dem vollständigen Text der Handler, der Beobachtungszeit und der Bereinigung. Laden Sie ein ganzes Beispiel hoch; Handler müssen in der Prozedurliste IDE sichtbar sein.


## Beispiele

### Überwachen Sie Zustandsänderungen für 10 Sekunden

```vb
SUB OnHealthChanged()
    # Separat durchgeführt. Wir lesen HP erneut, es werden keine Argumente empfangen.
    VAR hp = UO.HP()
    IF hp < 40 THEN
        UO.Print("Low health: " + CStr(hp) + ". Check healing or retreat.")
    ELSE
        UO.Print("Health changed: " + CStr(hp))
    END IF
END SUB

SUB Main()
    # 40 im Handler ist der von uns ausgewählte Schwellenwert, kein Ereignisparameter.
    UO.SetEventProc("ChangeHitPoints", "OnHealthChanged")
    TRY
        # 40 * 250 ms = 10 Beobachtungssekunden.
        FOR tick = 1 TO 40
            UO.Wait(250)
        NEXT
    FINALLY
        UO.SetEventProc("ChangeHitPoints", "")
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ChangeHitPoints beobachtet HP seines Charakters. OnHealthChanged – Benennen Sie SUB unter/über Main in derselben hochgeladenen Datei. UO.Wait bedient Veranstaltungen; Ein leeres zweites Argument verhindert die Wiederholung.
- Der Hundeführer warnt nur und wählt die Behandlung nicht automatisch aus. Beim Ändern von HP 60 → 50 → 70 werden zwei Reaktionen durchgeführt; Dies ist kein Trefferzähler.

### Überwachen Sie Ihr Mana und Ihre Ausdauer während der Vorbereitung

```vb
SUB OnManaChanged()
    # Der eigene Schwellenwert des Skripts garantiert nicht die Möglichkeit einer Besetzung.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: postpone expensive spells")
    END IF
END SUB

SUB OnStaminaChanged()
    IF UO.Stamina() < 10 THEN
        UO.Print("Stamina below 10: consider a movement break")
    END IF
END SUB

SUB Main()
    UO.SetEventProc("evChangeMana", "OnManaChanged")
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged")
    TRY
        FOR tick = 1 TO 20
            UO.Wait(250)
        NEXT
    FINALLY
        # Wir entfernen beide Abonnements aus demselben Main.
        UO.SetEventProc("ChangeMana", "")
        UO.SetEventProc("ChangeStamina", "")
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- evChangeMana und ChangeMana sind ein Ereignis. Es gibt zwei unabhängige Abonnements und zwei verschiedene Handler, nicht zwei Handler mit demselben Namen. Die Schwellenwerte 20 und 10 können geändert werden.
- Die Wartezeit dauert 5 Sekunden. Die Ressourcenwiederherstellung wird ebenfalls erkannt, IF gibt jedoch keine Warnung aus, wenn der Wert bereits über dem Schwellenwert liegt.

### Beachten Sie das neue mobiles und schalten Sie dann die Überwachung aus

```vb
SUB OnMobileAppeared()
    # Dies ist nicht unbedingt ein Spieler und nicht unbedingt ein Gegner.
    # Wir erhalten die aktuelle Liste; Es handelt sich nicht um eine Liste nur neuer.
    VAR mobiles = UO.GetMobiles()
    UO.Print("Loaded mobiles now: " + CStr(GetArrayLength(mobiles)))
END SUB

SUB Main()
    UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared")
    TRY
        UO.Wait(5000)
    FINALLY
        UO.SetEventProc("SeeNewPlayer", "")
    END TRY
    # Wir warten noch eine Sekunde: Dieses Abonnement führt den Handler nicht mehr aus.
    UO.Wait(1000)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- SeeNewPlayer erkennt das Vorkommen von serial im geladenen Satz mobiles, einschließlich NPC. Das gleichzeitige Laden von fünf Kreaturen garantiert nicht fünf Beschwörungen.
- GetMobiles() – separates Lesen des aktuellen Satzes, nicht ID vom Ereignis. Um einen Feind auszuwählen, sind explizite Bedingungen erforderlich; Das Beispiel greift niemanden absichtlich an.

---

[ru](API-UO-SetEventProc) · [en](API-UO-SetEventProc-en) · [uk](API-UO-SetEventProc-uk) · [de](API-UO-SetEventProc-de) · [fr](API-UO-SetEventProc-fr) · [it](API-UO-SetEventProc-it) · [es](API-UO-SetEventProc-es) · [zh-tw](API-UO-SetEventProc-zh-tw) · [ja](API-UO-SetEventProc-ja) · [ko](API-UO-SetEventProc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
