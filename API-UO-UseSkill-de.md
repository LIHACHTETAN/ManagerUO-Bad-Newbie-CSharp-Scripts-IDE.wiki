# UO.UseSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert den Server auf, den Skill namentlich zu verwenden. Genau ein Parameter: skillName. UO.UseSkill("Hiding") versucht, seinen eigenen Charakter zu verbergen. Wenn die Fertigkeit ein Ziel benötigt, wählen Sie es mit dem Visier oder im Voraus mit einem separaten Befehl WaitTargetObject aus.

## Genaue Syntax

```text
UO.UseSkill(skillName:String) -> Integer
```

## Parameter

- `skillName` — Die erforderliche Zeile ist der genaue englische Name des Skills, z. B. "Hiding", "Anatomy" oder "Meditation". Der Fall ist nicht wichtig; Leerzeichen und Unterstriche werden nicht automatisch korrigiert. Skillnummer, serial, self, Distanz, notoriety, maxZ und Warten werden hier nicht übertragen. [Alle Namen](Skill-Catalog).

## Rückgabewert

Integer: 1/TRUE – der Client hat die Anfrage akzeptiert; 0/FALSE – unbekannter Name oder lokaler Fehler. Dies ist kein Fähigkeitserfolg, keine Fähigkeitsentwicklung oder ein Zeichen von Heimlichkeit. Für Stealth lesen Sie Hidden(). Sie können IF UO.UseSkill("Hiding") THEN schreiben oder mit 1/TRUE vergleichen. Ein fehlendes oder zusätzliches Argument ist ein Aufruffehler.

## Verhalten

- Einzelform: UO.UseSkill(skillName). Es gibt keine zweiten oder nachfolgenden Parameter. Suchen, Zielen und Warten werden von anderen Befehlen ausgeführt.
- Für Hiding und Meditation muss kein weiteres Objekt ausgewählt werden. Bereiten Sie WaitTargetObject nicht auf sie vor: Der verbleibende Ausbruch könnte auf den Anblick des nächsten Außenstehenden reagieren.
- Anatomy verwendet einen Bereich. Rufen Sie UseSkill("Anatomy") auf und wählen Sie das Zeichen mit der Maus aus. Für eine automatische Antwort führen Sie zuerst WaitTargetObject und dann UseSkill aus: Auf diese Weise verpassen Sie die schnelle Antwort des Servers nicht.
- UseSkill erstellt oder löscht die target-Warteschlange nicht. Wenn Sie eine Antwort vorbereitet haben, löschen Sie diese bei Fehler/Zeitüberschreitung CancelWaitTarget. Führen Sie keine anderen Sichtungsszenarien gleichzeitig durch.
- Poisoning, Provocation und andere mehrstufige Fertigkeiten erfordern eine separate Verarbeitung zusätzlicher Ziele/Werkzeuge. Ein vorausgewähltes Objekt vervollständigt keine Fertigkeit.
- Der Name im Wörterbuch garantiert keine Verwendung ohne Werkzeug. Für den Bergbau ist ein Werkzeug erforderlich. Zauber werden von Cast gewirkt. Die Regeln und der Erfolg werden vom Server bestimmt.
- Eine akzeptierte Anfrage aktualisiert TicksSkill. Das Team erwartet keine Stealth-, Effekt-, Fertigkeitssteigerung oder Warteschlangenverbrauch.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ConvertSkillName

Sucht im integrierten Wörterbuch nach einem Namen, bei dem die Groß-/Kleinschreibung nicht berücksichtigt wird.

Konvertiert die Nummer nicht in den Titel.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSkillName`.

#### 2. UseSkillCore

Löst den Namen auf, ruft bridge auf und aktualisiert TicksSkill bei Annahme.

Sucht nicht nach einem Zeichen und ändert target nicht.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseSkillCore`.

#### 3. UseSkill

Überprüft die Verbindung und leitet die Anfrage GameActions.UseSkill an den Game-Stream weiter.

Die Annahme beweist keinen Erfolg auf dem Server.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseSkill`.

Nachfolgend finden Sie eigenständige Szenarien. UseSkill erhält immer nur den Namen.


## Beispiele

### Über Hiding ausblenden

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() OrElse UO.Hidden() THEN
        RETURN
    END IF
    IF NOT UO.UseSkill("Hiding") THEN
        UO.Print("Hiding request rejected")
        RETURN
    END IF
    # Eine Beispielpause, kein Skill-Parameter.
    WAIT(1000)
    IF UO.Hidden() THEN
        UO.Print("Character is hidden")
    ELSE
        UO.Print("Not hidden yet; check the game journal")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Hiding ist das einzige Argument. WAIT(1000) gibt Zeit für eine Antwort; Hidden liest das Empfangsflag. Die Rückkehr von 1 zu UseSkill bedeutet nicht, dass Sie entkommen sind.

### Anatomy mit einem separat vorbereiteten Target

```vb
SUB Main()
    # Wählen Sie zunächst mit dem Visier den gewünschten Charakter aus.
    VAR mobile = ASC(UO.GetSerial("lasttarget"), 0)
    IF mobile <= 0 OrElse mobile >= 0x40000000 OrElse NOT UO.Exists(mobile) THEN
        RETURN
    END IF
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(mobile)
        IF UO.UseSkill("Anatomy") THEN
            WAIT(1500)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Anatomy ist der einzige Parameter UseSkill; mobile bezieht sich auf WaitTargetObject. ASC wandelt die hex-Zeichenfolge GetSerial zur Bereichsprüfung in eine Zahl um. 1500 – Wartezeit in Millisekunden im Beispiel. Finally löscht die verbleibende Warteschlange; Sehen Sie sich das Ergebnis Anatomy im Spiel an.

### Meditation und Manaüberwachung

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    VAR before = UO.Mana()
    IF NOT UO.UseSkill("Meditation") THEN
        UO.Print("Meditation request rejected")
        RETURN
    END IF
    # Beeinträchtigen Sie die Meditation nicht durch Bewegung oder andere Aktivitäten.
    WAIT(2000)
    IF UO.Mana() > before THEN
        UO.Print("Mana increased")
    ELSE
        UO.Print("No mana increase observed yet")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Meditation wird ohne Ziel aufgerufen. before speichert das gleiche Mana, 2000 speichert den Beobachtungszeitraum. Manawachstum kann andere Gründe haben; Dies ist kein Beweis für Meditation oder ein Versprechen einer festen Genesungsrate.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-UseSkill) · [en](API-UO-UseSkill-en) · [uk](API-UO-UseSkill-uk) · [de](API-UO-UseSkill-de) · [fr](API-UO-UseSkill-fr) · [it](API-UO-UseSkill-it) · [es](API-UO-UseSkill-es) · [zh-tw](API-UO-UseSkill-zh-tw) · [ja](API-UO-UseSkill-ja) · [ko](API-UO-UseSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
