# UO.Cast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert die Verwendung eines Zauberspruchs mit Namen an. Genau ein Parameter: spellName, zum Beispiel UO.Cast("Heal"). Die Zielauswahl erfolgt separat: mit der Maus über das erscheinende Fadenkreuz oder über WaitTargetObject vor Cast. Das Akzeptieren einer Anfrage bestätigt keinen erfolgreichen Effekt.

## Genaue Syntax

```text
UO.Cast(spellName:String) -> Integer
```

## Parameter

- `spellName` — Die erforderliche Zeile ist der englische Name des Zauberspruchs in Anführungszeichen: "Heal", "Cure", "Greater Heal". Namen werden nicht zusammen mit der Schnittstelle übersetzt. Das Wörterbuch erkennt auch integrierte Aliase und Buchstabierwörter. Numerisches ID einschließlich der Zeichenfolge "29", target, Abstand, notoriety, maxZ und Warten sind keine Parameter von Cast. [Alle Namen und Schulen](Spell-Catalog).

## Rückgabewert

Integer: 1/TRUE – der Client hat die Anfrage akzeptiert; 0/FALSE – der Name wird nicht erkannt oder die Anfrage wurde lokal abgelehnt. Sie können IF UO.Cast("Heal") THEN schreiben oder mit 1/TRUE vergleichen. Dabei handelt es sich nicht um ID-Zaubersprüche oder Heilungs-/Schadensnachweise. Ein fehlendes oder zusätzliches Argument verursacht einen Fehler. Der Befehl erwartet nicht das Zielen und die Vollendung des Zaubers.

## Verhalten

- Einzelform: UO.Cast(spellName). Es gibt keine zweiten oder nachfolgenden Argumente. Die Suche nach einem Ziel, das Vorbereiten einer Antwort, das Warten und das Löschen werden durch separate Befehle ausgeführt.
- Um eine manuelle Auswahl durchzuführen, löschen Sie Ihre vorherige CancelWaitTarget-Warteschlange, rufen Sie Cast auf und klicken Sie mit Ihrem Fadenkreuz auf das gewünschte Objekt. Cast selbst löscht die Warteschlange nicht: Das Skript hätte sie im Voraus vorbereiten können.
- Rufen Sie für ein automatisches Ziel zuerst WaitTargetObject(serial/alias) und dann Cast(name) auf. Mit diesem Befehl können Sie auf das schnelle Ziel des Servers reagieren. Bereiten Sie für Zaubersprüche ohne Wirkungsbereich keine Antwort vor.
- Der Server bestimmt die Verfügbarkeit, Ressourcen, gültiges Ziel, Reichweite und Wirkung des Zaubers. Ein positives Ergebnis bestätigt lediglich die lokale Annahme der Anfrage.
- Die vorbereitete Warteschlange bleibt möglicherweise unbeaufsichtigt, wenn der Server ausfällt. Entfernen Sie es CancelWaitTarget nach einer begrenzten Wartezeit oder einem lokalen Fehler. Führen Sie keine anderen Skripte parallel zu target aus.
- Eine akzeptierte Anfrage aktualisiert TicksSpell. Cast wartet nicht auf die Animation, Heilung oder Änderung von HP. Der Katalog ID erläutert das interne Protokoll, ersetzt jedoch nicht den Namen im Argument.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. Cast

Lehnt die numerische Bezeichnung anstelle des Namens ab und ruft CastCore auf.

Gibt 1/0 zurück; Parameter target sind nicht registriert.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Cast`.

#### 2. ConvertSpellName

Löst Namen/Aliasnamen in Kundenbüchern und im integrierten Wörterbuch auf.

Beim Senden wird intern ID verwendet.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSpellName`.

#### 3. CastCore

Ruft bridge.Cast auf und aktualisiert TicksSpell bei Annahme.

Die Warteschlange des Ziels ändert sich nicht.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastCore`.

#### 4. Cast

Überprüft ID, Verbindung und Tod, überträgt CastSpell an den Spielstream.

Das Akzeptieren einer Anfrage bestätigt die Wirkung nicht.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

CastAtObject unten ist eine vollständige benutzerdefinierte Funktion. Es hat seine eigenen Parameter und UO.Cast enthält nur einen Namen.


## Beispiele

### Cure: Ziel mit der Maus auswählen

```vb
SUB Main()
    # Cure ist das einzige Argument für Cast. Wählen Sie nach dem Start den Charakter mit dem Spielvisier aus. Überprüfen Sie den Serverausfall und das Ergebnis im Spiel.
    UO.CancelWaitTarget()
    IF UO.Cast("Cure") THEN
        UO.Print("Choose the character with the spell cursor")
    ELSE
        UO.Print("Cure request rejected")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Cure ist das einzige Argument für Cast. Wählen Sie nach dem Start den Charakter mit dem Spielvisier aus. Überprüfen Sie den Serverausfall und das Ergebnis im Spiel.

### Heal: separates Ziel für sich

```vb
SUB Main()
    UO.CancelWaitTarget()
    TRY
        # Das Ziel wird durch einen anderen Befehl vor der Cast-Anfrage festgelegt.
        UO.WaitTargetObject("self")
        IF UO.Cast("Heal") THEN
            WAIT(3000)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- self — Argument WaitTargetObject; Heal ist das einzige Argument von Cast. 3000 – drei Sekunden für das Oszilloskop in diesem Beispiel, keine Garantie für den Abschluss der Behandlung. Finally löscht die verbleibende Antwort, auch wenn sie fehlschlägt.

### Volle Funktion für ausgewählten Verbündeten

```vb
SUB Main()
    # Wählen Sie zunächst den Charakter aus, den Sie heilen möchten.
    VAR target = ASC(UO.GetSerial("lasttarget"), 0)
    IF CastAtObject("Greater Heal", target, 4000) THEN
        UO.Print("Request sent; verify healing in the game")
    END IF
END SUB

FUNCTION CastAtObject(spellName, target, cleanupDelayMs)
    IF NOT UO.Connected() OrElse UO.Dead() OrElse target <= 0 OrElse NOT UO.Exists(target) THEN
        RETURN FALSE
    END IF
    VAR accepted = FALSE
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(target)
        accepted = UO.Cast(spellName)
        IF accepted THEN
            WAIT(cleanupDelayMs)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
    RETURN accepted
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- spellName, target, cleanupDelayMs – Parameter Ihrer Funktion CastAtObject, ohne UO.Cast zu überladen. Intern akzeptiert Cast nur spellName. ASC wandelt die Zeichenfolge ID in eine Zahl um; 4000 – Verzögerung beim Löschen der Warteschlange. TRUE bedeutet die Annahme der Anfrage, nicht den Erfolg der Behandlung.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-Cast) · [en](API-UO-Cast-en) · [uk](API-UO-Cast-uk) · [de](API-UO-Cast-de) · [fr](API-UO-Cast-fr) · [it](API-UO-Cast-it) · [es](API-UO-Cast-es) · [zh-tw](API-UO-Cast-zh-tw) · [ja](API-UO-Cast-ja) · [ko](API-UO-Cast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
