# UO.SetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schreibt eine benannte Einstellung für UO.GetGlobal. Ein erneuter Schreibzugriff auf denselben Schlüssel ersetzt den Wert.

## Genaue Syntax

```text
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
```

## Parameter

- `name` — Name der Kurzform. Groß-/Kleinschreibung zählt: "Loot" und "loot" sind verschiedene Schlüssel, keine Dateipfade.
- `GlobalRegion` — GlobalRegion ist eine frei gewählte Bereichsbezeichnung, VarName ihr Schlüssel. Beide werden zu Zeichenfolgen und ohne Beachtung der Groß-/Kleinschreibung verglichen. 0 und 1 sind zulässige Bezeichnungen, aktivieren aber KEINE profilübergreifende Freigabe oder Serverspeicherung. U+001F darf nicht in diesen Namen stehen.
- `VarName` — GlobalRegion ist eine frei gewählte Bereichsbezeichnung, VarName ihr Schlüssel. Beide werden zu Zeichenfolgen und ohne Beachtung der Groß-/Kleinschreibung verglichen. 0 und 1 sind zulässige Bezeichnungen, aktivieren aber KEINE profilübergreifende Freigabe oder Serverspeicherung. U+001F darf nicht in diesen Namen stehen.
- `value` — Zu speichernder Wert. Die Kurzform akzeptiert String, Integer oder Decimal, speichert aber Text. Numerische Überladungen verwenden die aktuelle .NET-Kultur; CStr(number) liefert übertragbaren Zahlentext. Auch VarValue der Bereichsform wird in Text umgewandelt.
- `VarValue` — Zu speichernder Wert. Die Kurzform akzeptiert String, Integer oder Decimal, speichert aber Text. Numerische Überladungen verwenden die aktuelle .NET-Kultur; CStr(number) liefert übertragbaren Zahlentext. Auch VarValue der Bereichsform wird in Text umgewandelt.

## Rückgabewert

Unit — kein Rückgabewert. Als eigene Anweisung aufrufen; Ergebnis weder zuweisen noch mit TRUE vergleichen.

## Verhalten

- Kurz- und Bereichsform verwenden getrennte Speicher im aktuellen Laufzeitzustand. SetGlobal("x", value) schreibt nicht in GetGlobal(0, "x"). Zustandsabbilder enthalten beide Speicher; der Aufruf schreibt selbst keine Datei. Das übernimmt die Profilspeicherung. Andere Profile erhalten die Werte nicht automatisch. Globale VAR/Dim und GList sind getrennt.
- Gespeichertes "N/A" in der Kurzform bzw. "" in der Bereichsform ist mit GetGlobal allein nicht von fehlenden Werten unterscheidbar. Andere Datenwerte oder einen eigenen Vorhanden-Schlüssel verwenden. Text vor einer Zahlenumwandlung prüfen.
- Zu speichernder Wert. Die Kurzform akzeptiert String, Integer oder Decimal, speichert aber Text. Numerische Überladungen verwenden die aktuelle .NET-Kultur; CStr(number) liefert übertragbaren Zahlentext. Auch VarValue der Bereichsform wird in Text umgewandelt.
- [UO.GetGlobal](API-UO-GetGlobal-de) · [UO.SetGlobal](API-UO-SetGlobal-de) · [UO.GListGet](API-UO-GListGet-de)
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Schreibt eine benannte Einstellung für UO.GetGlobal. Ein erneuter Schreibzugriff auf denselben Schlüssel ersetzt den Wert.

#### 1. SetGlobal

name, value

Globals sperrt sein Wörterbuch. SetGlobal wandelt Zahlen in Text um und schreibt den exakten Schlüssel; GetGlobal sucht ihn und liefert bei Fehlen "N/A".

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; Funktion `SetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName, VarValue

ExecuteClientApiCompatibility wandelt Argumente mit Text um und verbindet Bereich und Name durch U+001F. GlobalVariables ignoriert die Groß-/Kleinschreibung. Schreiben ersetzt den Wert; Lesen eines fehlenden Schlüssels liefert eine leere Zeichenfolge.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture kopiert beide Wörterbücher in ein Abbild. Restore ruft Globals.Replace für Kurznamen auf und ersetzt GlobalVariables für Bereiche. Unterschiedliche Schreibweisen kurzer Namen bleiben erhalten; dieser Code schreibt selbst keine Datei.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; Funktion `Capture`.

Gespeichertes "N/A" in der Kurzform bzw. "" in der Bereichsform ist mit GetGlobal allein nicht von fehlenden Werten unterscheidbar. Andere Datenwerte oder einen eigenen Vorhanden-Schlüssel verwenden. Text vor einer Zahlenumwandlung prüfen.


## Beispiele

### SetGlobal — 1

```vb
# SetGlobal — 1
#
# Schreibt eine benannte Einstellung für UO.GetGlobal. Ein erneuter Schreibzugriff auf denselben
# Schlüssel ersetzt den Wert.
#
# Unit — kein Rückgabewert. Als eigene Anweisung aufrufen; Ergebnis weder zuweisen noch mit TRUE
# vergleichen.

SUB Main()
    # Wartezeit: manual.delay ist der Name; 350/600 sind Millisekunden. IsNumeric prüft den Text vor
    # Val. WAIT pausiert nur dieses Skript und ändert nicht die Netzwerkgeschwindigkeit.

    UO.SetGlobal("manual.delay", 350)
    UO.SetGlobal("manual.delay", 600)
    VAR text = UO.GetGlobal("manual.delay")
    IF IsNumeric(text) THEN
        WAIT(Val(text))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Wartezeit: manual.delay ist der Name; 350/600 sind Millisekunden. IsNumeric prüft den Text vor Val. WAIT pausiert nur dieses Skript und ändert nicht die Netzwerkgeschwindigkeit.

### SetGlobal — 2

```vb
# SetGlobal — 2
#
# Schreibt eine benannte Einstellung für UO.GetGlobal. Ein erneuter Schreibzugriff auf denselben
# Schlüssel ersetzt den Wert.
#
# Unit — kein Rückgabewert. Als eigene Anweisung aufrufen; Ergebnis weder zuweisen noch mit TRUE
# vergleichen.

SUB Main()
    # Modus: manual und gather sind getrennte Bereiche, mode ist der Schlüssel. MANUAL/MODE findet
    # manual/mode. Nur hide fordert Hiding an; SetGlobal selbst führt keine Spielaktion aus.

    UO.SetGlobal("manual", "mode", "idle")
    UO.SetGlobal("gather", "mode", "hide")
    UO.SetGlobal("MANUAL", "MODE", "hide")
    IF UO.GetGlobal("manual", "mode") = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Modus: manual und gather sind getrennte Bereiche, mode ist der Schlüssel. MANUAL/MODE findet manual/mode. Nur hide fordert Hiding an; SetGlobal selbst führt keine Spielaktion aus.

### SetGlobal — 3

```vb
# SetGlobal — 3
#
# Schreibt eine benannte Einstellung für UO.GetGlobal. Ein erneuter Schreibzugriff auf denselben
# Schlüssel ersetzt den Wert.
#
# Unit — kein Rückgabewert. Als eigene Anweisung aufrufen; Ergebnis weder zuweisen noch mit TRUE
# vergleichen.

SUB Main()
    # ReadDelay(name, fallback) ist vollständig gezeigt: Bei fehlenden, nichtnumerischen oder
    # außerhalb 50–5000 liegenden Werten gelten 350 ms. Die Schleife wartet dreimal, nicht endlos.

    UO.SetGlobal("manual.delay", "invalid")
    FOR VAR attempt = 1 TO 3
        WAIT(ReadDelay("manual.delay", 350))
    NEXT
END SUB

FUNCTION ReadDelay(name, fallback)
    VAR text = UO.GetGlobal(name)
    IF text = "N/A" THEN
        RETURN fallback
    END IF
    IF NOT IsNumeric(text) THEN
        RETURN fallback
    END IF
    VAR value = Val(text)
    IF value < 50 OR value > 5000 THEN
        RETURN fallback
    END IF
    RETURN value
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- ReadDelay(name, fallback) ist vollständig gezeigt: Bei fehlenden, nichtnumerischen oder außerhalb 50–5000 liegenden Werten gelten 350 ms. Die Schleife wartet dreimal, nicht endlos.

---

[ru](API-UO-SetGlobal) · [en](API-UO-SetGlobal-en) · [uk](API-UO-SetGlobal-uk) · [de](API-UO-SetGlobal-de) · [fr](API-UO-SetGlobal-fr) · [it](API-UO-SetGlobal-it) · [es](API-UO-SetGlobal-es) · [zh-tw](API-UO-SetGlobal-zh-tw) · [ja](API-UO-SetGlobal-ja) · [ko](API-UO-SetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
