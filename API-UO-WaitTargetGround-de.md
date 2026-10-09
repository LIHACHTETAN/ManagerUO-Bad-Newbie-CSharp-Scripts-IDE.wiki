# UO.WaitTargetGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sucht nach einem Element bei graphic/hue und stellt es in die Warteschlange des nächsten Ziels.

## Genaue Syntax

```text
UO.WaitTargetGround(type:Any) -> Unit
UO.WaitTargetGround(type:Any, color:Any) -> Unit
```

## Parameter

- `type` — Graphic/type Integer, hex-String oder installiert mit dem Namen type. Dies ist kein serial-Artikel.
- `color` — Optional Integer hue; Standardmäßig ist -1 eine beliebige Farbe.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Region: ground/container selector 1 ohne rekursive Suche. Bridge.FindType gibt den gefundenen serial zurück; wenn serial>0 heißt bridge.WaitTargetObject. Diese Methoden aktualisieren runtime TicksTarget nicht direkt.
- Kein Artikel – Meldung und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern; Das Team verwendet den gefundenen Gegenstand nicht und wartet nicht auf cursor.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WaitTargetGround

Sucht nach einem Element bei graphic/hue und stellt es in die Warteschlange des nächsten Ziels.

Region: ground/container selector 1 ohne rekursive Suche. Bridge.FindType gibt den gefundenen serial zurück; wenn serial>0 heißt bridge.WaitTargetObject. Diese Methoden aktualisieren runtime TicksTarget nicht direkt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetGround`.

#### 2. FindType

Region: ground/container selector 1 ohne rekursive Suche. Bridge.FindType gibt den gefundenen serial zurück; wenn serial>0 heißt bridge.WaitTargetObject. Diese Methoden aktualisieren runtime TicksTarget nicht direkt.

Kein Artikel – Meldung und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern; Das Team verwendet den gefundenen Gegenstand nicht und wartet nicht auf cursor.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `FindType`.

#### 3. WaitTargetObject

Kein Artikel – Meldung und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern; Das Team verwendet den gefundenen Gegenstand nicht und wartet nicht auf cursor.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetObject`.

Kein Artikel – Meldung und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern; Das Team verwendet den gefundenen Gegenstand nicht und wartet nicht auf cursor.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Sucht nach einem Element bei graphic/hue und stellt es in die Warteschlange des nächsten Ziels.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Sucht nach einem Element bei graphic/hue und stellt es in die Warteschlange des nächsten Ziels.

    # Sucht nach einem Element bei graphic/hue und stellt es in die Warteschlange des nächsten Ziels.
    UO.WaitTargetGround("0x0E21")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Sucht nach einem Element bei graphic/hue und stellt es in die Warteschlange des nächsten Ziels.

### Explizite Option

```vb
# Explizite Option
#
# Sucht nach einem Element bei graphic/hue und stellt es in die Warteschlange des nächsten Ziels.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Region: ground/container selector 1 ohne rekursive Suche. Bridge.FindType kehrt zurück
    # gefunden serial; wenn serial>0 heißt bridge.WaitTargetObject. Diese Methoden funktionieren nicht direkt
    # Aktualisieren Sie runtime TicksTarget.

    # Region: ground/container selector 1 ohne rekursive Suche. Bridge.FindType gibt den gefundenen serial zurück; wenn serial>0 heißt bridge.WaitTargetObject. Diese Methoden aktualisieren runtime TicksTarget nicht direkt.
    UO.WaitTargetGround("0x0E21", -1)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Region: ground/container selector 1 ohne rekursive Suche. Bridge.FindType gibt den gefundenen serial zurück; wenn serial>0 heißt bridge.WaitTargetObject. Diese Methoden aktualisieren runtime TicksTarget nicht direkt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Sucht nach einem Element bei graphic/hue und stellt es in die Warteschlange des nächsten Ziels.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Kein Artikel – Meldung und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern;
    # Das Team verwendet den gefundenen Gegenstand nicht und wartet nicht auf cursor.

    # Kein Artikel – Meldung und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern; Das Team verwendet den gefundenen Gegenstand nicht und wartet nicht auf cursor.
    UO.WaitTargetGround("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Kein Artikel – Meldung und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern; Das Team verwendet den gefundenen Gegenstand nicht und wartet nicht auf cursor.

---

[ru](API-UO-WaitTargetGround) · [en](API-UO-WaitTargetGround-en) · [uk](API-UO-WaitTargetGround-uk) · [de](API-UO-WaitTargetGround-de) · [fr](API-UO-WaitTargetGround-fr) · [it](API-UO-WaitTargetGround-it) · [es](API-UO-WaitTargetGround-es) · [zh-tw](API-UO-WaitTargetGround-zh-tw) · [ja](API-UO-WaitTargetGround-ja) · [ko](API-UO-WaitTargetGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
