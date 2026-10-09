# UO.InParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft die Anwesenheit der aktuellen Gruppe basierend auf dem Party-Status des Clients.

## Genaue Syntax

```text
UO.InParty() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer 1 – in Party ist ein Nicht-Null-Anführer serial bekannt. Integer 0 – es gibt keinen Anführer. Hierbei handelt es sich nicht um die Anzahl der Teilnehmer oder den Index Ihres eigenen Charakters in der Liste.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Dieser Client prüft auf Party.Leader und nicht nur auf die Anzahl der nicht leeren Listenzeilen. Wenn die Einladung angenommen wird, ändert sich der Status nach dem Server-Update.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft die Anwesenheit der aktuellen Gruppe basierend auf dem Party-Status des Clients.

Eingetragene Formulare:
```text
UO.InParty() -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
case "inparty": return new InjectionValue(bridge.InParty());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. InParty

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `InParty`.

Integer 1 – in Party ist ein Nicht-Null-Anführer serial bekannt. Integer 0 – es gibt keinen Anführer. Hierbei handelt es sich nicht um die Anzahl der Teilnehmer oder den Index Ihres eigenen Charakters in der Liste.


## Beispiele

### Verzweigungsskript basierend auf der Gruppenverfügbarkeit

```vb
# Verzweigungsskript basierend auf der Gruppenverfügbarkeit
#
# Überprüft die Anwesenheit der aktuellen Gruppe basierend auf dem Party-Status des Clients.
#
# Integer 1 – in Party ist ein Nicht-Null-Anführer serial bekannt. Integer 0 – es gibt keinen Anführer. Das ist keine Zahl
# Teilnehmer und nicht der Index Ihres eigenen Charakters in der Liste.

SUB Main()
    # Es gibt keine Argumente. Die Gruppe des aktuellen Charakters wird überprüft.
    # Das Team erstellt keine Gruppe und nimmt die Einladung nicht an.

    IF UO.InParty() THEN
        UO.Print('Party is active')
    ELSE
        UO.Print('No active party')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente. Die Gruppe des aktuellen Charakters wird überprüft.
- Das Team erstellt keine Gruppe und nimmt die Einladung nicht an.

### Zustand einmal speichern

```vb
# Zustand einmal speichern
#
# Überprüft die Anwesenheit der aktuellen Gruppe basierend auf dem Party-Status des Clients.
#
# Integer 1 – in Party ist ein Nicht-Null-Anführer serial bekannt. Integer 0 – es gibt keinen Anführer. Das ist keine Zahl
# Teilnehmer und nicht der Index Ihres eigenen Charakters in der Liste.

SUB Main()
    # inParty – numerischer Wert Boolean, nicht die Anzahl der Teilnehmer.
    # Durch die Wiederverwendung einer Variablen wird die geänderte Gruppe nicht erneut gelesen.

    VAR inParty = UO.InParty()
    UO.Print('Party 1/0: ' + STR(inParty))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- inParty – numerischer Wert Boolean, nicht die Anzahl der Teilnehmer.
- Durch die Wiederverwendung einer Variablen wird die geänderte Gruppe nicht erneut gelesen.

### Warten Sie nicht länger als ein paar Überprüfungen auf das Update

```vb
# Warten Sie nicht länger als ein paar Überprüfungen auf das Update
#
# Überprüft die Anwesenheit der aktuellen Gruppe basierend auf dem Party-Status des Clients.
#
# Integer 1 – in Party ist ein Nicht-Null-Anführer serial bekannt. Integer 0 – es gibt keinen Anführer. Das ist keine Zahl
# Teilnehmer und nicht der Index Ihres eigenen Charakters in der Liste.

SUB Main()
    # Nicht mehr als 10 pausiert über 200 ms; Der Zyklus ist auf etwa zwei Sekunden plus Befehlsausführung begrenzt.
    # Durch das Warten werden keine Einladungen versendet oder die Mitgliedschaft in der Gruppe garantiert.

    VAR attempts = 0
    WHILE UO.InParty() = 0 AND attempts < 10
        WAIT(200)
        attempts = attempts + 1
    WEND
    IF UO.InParty() THEN
        UO.Print('Party state received')
    ELSE
        UO.Print('Party still absent')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nicht mehr als 10 pausiert über 200 ms; Der Zyklus ist auf etwa zwei Sekunden plus Befehlsausführung begrenzt.
- Durch das Warten werden keine Einladungen versendet oder die Mitgliedschaft in der Gruppe garantiert.

---

[ru](API-UO-InParty) · [en](API-UO-InParty-en) · [uk](API-UO-InParty-uk) · [de](API-UO-InParty-de) · [fr](API-UO-InParty-fr) · [it](API-UO-InParty-it) · [es](API-UO-InParty-es) · [zh-tw](API-UO-InParty-zh-tw) · [ja](API-UO-InParty-ja) · [ko](API-UO-InParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
