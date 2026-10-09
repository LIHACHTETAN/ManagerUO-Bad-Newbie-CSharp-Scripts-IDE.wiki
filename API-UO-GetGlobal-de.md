# UO.GetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest eine benannte Skripteinstellung, etwa eine Wartezeit oder einen Modus. Dieser API-Speicher ist von BASIC-Variablen getrennt.

## Genaue Syntax

```text
UO.GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
UO.GetGlobal(name:String) -> String
```

## Parameter

- `name` — Name der Kurzform. Groß-/Kleinschreibung zählt: "Loot" und "loot" sind verschiedene Schlüssel, keine Dateipfade.
- `GlobalRegion` — GlobalRegion ist eine frei gewählte Bereichsbezeichnung, VarName ihr Schlüssel. Beide werden zu Zeichenfolgen und ohne Beachtung der Groß-/Kleinschreibung verglichen. 0 und 1 sind zulässige Bezeichnungen, aktivieren aber KEINE profilübergreifende Freigabe oder Serverspeicherung. U+001F darf nicht in diesen Namen stehen.
- `VarName` — GlobalRegion ist eine frei gewählte Bereichsbezeichnung, VarName ihr Schlüssel. Beide werden zu Zeichenfolgen und ohne Beachtung der Groß-/Kleinschreibung verglichen. 0 und 1 sind zulässige Bezeichnungen, aktivieren aber KEINE profilübergreifende Freigabe oder Serverspeicherung. U+001F darf nicht in diesen Namen stehen.

## Rückgabewert

Immer String: GetGlobal(name) liefert Text oder bei fehlendem Schlüssel "N/A". GetGlobal(GlobalRegion, VarName) liefert tatsächlich Text oder "", obwohl als Any registriert. Kein Boolean und keine automatisch zurückverwandelte Zahl.

## Verhalten

- Kurz- und Bereichsform verwenden getrennte Speicher im aktuellen Laufzeitzustand. SetGlobal("x", value) schreibt nicht in GetGlobal(0, "x"). Zustandsabbilder enthalten beide Speicher; der Aufruf schreibt selbst keine Datei. Das übernimmt die Profilspeicherung. Andere Profile erhalten die Werte nicht automatisch. Globale VAR/Dim und GList sind getrennt.
- Gespeichertes "N/A" in der Kurzform bzw. "" in der Bereichsform ist mit GetGlobal allein nicht von fehlenden Werten unterscheidbar. Andere Datenwerte oder einen eigenen Vorhanden-Schlüssel verwenden. Text vor einer Zahlenumwandlung prüfen.
- Zu speichernder Wert. Die Kurzform akzeptiert String, Integer oder Decimal, speichert aber Text. Numerische Überladungen verwenden die aktuelle .NET-Kultur; CStr(number) liefert übertragbaren Zahlentext. Auch VarValue der Bereichsform wird in Text umgewandelt.
- [UO.GetGlobal](API-UO-GetGlobal-de) · [UO.SetGlobal](API-UO-SetGlobal-de) · [UO.GListGet](API-UO-GListGet-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Liest eine benannte Skripteinstellung, etwa eine Wartezeit oder einen Modus. Dieser API-Speicher ist von BASIC-Variablen getrennt.

#### 1. GetGlobal

name

Globals sperrt sein Wörterbuch. SetGlobal wandelt Zahlen in Text um und schreibt den exakten Schlüssel; GetGlobal sucht ihn und liefert bei Fehlen "N/A".

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; Funktion `GetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName

ExecuteClientApiCompatibility wandelt Argumente mit Text um und verbindet Bereich und Name durch U+001F. GlobalVariables ignoriert die Groß-/Kleinschreibung. Schreiben ersetzt den Wert; Lesen eines fehlenden Schlüssels liefert eine leere Zeichenfolge.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture kopiert beide Wörterbücher in ein Abbild. Restore ruft Globals.Replace für Kurznamen auf und ersetzt GlobalVariables für Bereiche. Unterschiedliche Schreibweisen kurzer Namen bleiben erhalten; dieser Code schreibt selbst keine Datei.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; Funktion `Capture`.

Gespeichertes "N/A" in der Kurzform bzw. "" in der Bereichsform ist mit GetGlobal allein nicht von fehlenden Werten unterscheidbar. Andere Datenwerte oder einen eigenen Vorhanden-Schlüssel verwenden. Text vor einer Zahlenumwandlung prüfen.


## Beispiele

### GetGlobal — 1

```vb
# GetGlobal — 1
#
# Liest eine benannte Skripteinstellung, etwa eine Wartezeit oder einen Modus. Dieser
# API-Speicher ist von BASIC-Variablen getrennt.
#
# Immer String: GetGlobal(name) liefert Text oder bei fehlendem Schlüssel "N/A".
# GetGlobal(GlobalRegion, VarName) liefert tatsächlich Text oder "", obwohl als Any registriert.
# Kein Boolean und keine automatisch zurückverwandelte Zahl.

SUB Main()
    # Wartezeit: manual.delay ist der Name; 350/600 sind Millisekunden. IsNumeric prüft den Text vor
    # Val. WAIT pausiert nur dieses Skript und ändert nicht die Netzwerkgeschwindigkeit.

    VAR text = UO.GetGlobal("manual.delay")
    VAR delayMs = 350
    IF text <> "N/A" AND IsNumeric(text) THEN
        VAR parsed = Val(text)
        IF parsed >= 50 AND parsed <= 5000 THEN
            delayMs = parsed
        END IF
    END IF
    WAIT(delayMs)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Wartezeit: manual.delay ist der Name; 350/600 sind Millisekunden. IsNumeric prüft den Text vor Val. WAIT pausiert nur dieses Skript und ändert nicht die Netzwerkgeschwindigkeit.

### GetGlobal — 2

```vb
# GetGlobal — 2
#
# Liest eine benannte Skripteinstellung, etwa eine Wartezeit oder einen Modus. Dieser
# API-Speicher ist von BASIC-Variablen getrennt.
#
# Immer String: GetGlobal(name) liefert Text oder bei fehlendem Schlüssel "N/A".
# GetGlobal(GlobalRegion, VarName) liefert tatsächlich Text oder "", obwohl als Any registriert.
# Kein Boolean und keine automatisch zurückverwandelte Zahl.

SUB Main()
    # Modus: manual und gather sind getrennte Bereiche, mode ist der Schlüssel. MANUAL/MODE findet
    # manual/mode. Nur hide fordert Hiding an; SetGlobal selbst führt keine Spielaktion aus.

    UO.SetGlobal("manual", "mode", "hide")
    UO.SetGlobal("gather", "mode", "idle")
    VAR mode = UO.GetGlobal("MANUAL", "MODE")
    IF mode = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Modus: manual und gather sind getrennte Bereiche, mode ist der Schlüssel. MANUAL/MODE findet manual/mode. Nur hide fordert Hiding an; SetGlobal selbst führt keine Spielaktion aus.

### GetGlobal — 3

```vb
# GetGlobal — 3
#
# Liest eine benannte Skripteinstellung, etwa eine Wartezeit oder einen Modus. Dieser
# API-Speicher ist von BASIC-Variablen getrennt.
#
# Immer String: GetGlobal(name) liefert Text oder bei fehlendem Schlüssel "N/A".
# GetGlobal(GlobalRegion, VarName) liefert tatsächlich Text oder "", obwohl als Any registriert.
# Kein Boolean und keine automatisch zurückverwandelte Zahl.

SUB Main()
    # ReadDelay(name, fallback) ist vollständig gezeigt: Bei fehlenden, nichtnumerischen oder
    # außerhalb 50–5000 liegenden Werten gelten 350 ms. Die Schleife wartet dreimal, nicht endlos.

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

[ru](API-UO-GetGlobal) · [en](API-UO-GetGlobal-en) · [uk](API-UO-GetGlobal-uk) · [de](API-UO-GetGlobal-de) · [fr](API-UO-GetGlobal-fr) · [it](API-UO-GetGlobal-it) · [es](API-UO-GetGlobal-es) · [zh-tw](API-UO-GetGlobal-zh-tw) · [ja](API-UO-GetGlobal-ja) · [ko](API-UO-GetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
