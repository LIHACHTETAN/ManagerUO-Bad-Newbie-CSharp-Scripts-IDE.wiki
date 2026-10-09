# UO.DropHere

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überträgt den gesamten angegebenen Gegenstand/Stapel am aktuellen Punkt des Charakters auf den Boden.

## Genaue Syntax

```text
UO.DropHere(object:Any) -> Integer
```

## Parameter

- `object` — Serial eines bestimmten Elements/Zeichens: Zahl, hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Dies ist nicht type. Das Objekt muss geladen sein; Bitte überprüfen Sie Exists, bevor Sie fortfahren.

## Rückgabewert

Integer 1 – die Übertragungsanforderung wurde vom Client akzeptiert; 0 – nicht abgeschlossen. Dies ist weder serial noch eine Serverbestätigung.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Es wurde ein Formular mit genau einem Argument registriert. Verwenden Sie für einen Teil des Stapels Drop(item,count) oder MoveItem.
- X/Y/Z werden während des Aufrufs aus dem Zeichen übernommen. Keine vorherige DragItem erforderlich.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Überträgt den gesamten angegebenen Gegenstand/Stapel am aktuellen Punkt des Charakters auf den Boden. Es wurde ein Formular mit genau einem Argument registriert. Verwenden Sie für einen Teil des Stapels Drop(item,count) oder MoveItem. X/Y/Z werden während des Aufrufs aus dem Zeichen übernommen. Kein vorheriger DragItem erforderlich.

```csharp
case "drophere":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Ergebnis des externen Befehls: Integer 1 – die Übertragungsanforderung wurde vom Client akzeptiert; 0 – nicht abgeschlossen. Dies ist weder serial noch eine Serverbestätigung.


## Beispiele

### Wirf einen bekannten Gegenstand

```vb
# Wirf einen bekannten Gegenstand
#
# Überträgt den gesamten angegebenen Gegenstand/Stapel am aktuellen Punkt des Charakters auf den
# Boden.
#
# Integer 1 – die Übertragungsanforderung wurde vom Client akzeptiert; 0 – nicht abgeschlossen.
# Dies ist weder serial noch eine Serverbestätigung.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # object - serial, durch echtes ersetzen.
    # Der gesamte Stapel wird auf den Charakter übertragen.

    # object - serial, durch echtes ersetzen.
    VAR ok = UO.DropHere(0x40001234)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- object - serial, durch echtes ersetzen.
- Der gesamte Stapel wird auf den Charakter übertragen.

### Gespeicherten Namen verwenden

```vb
# Gespeicherten Namen verwenden
#
# Überträgt den gesamten angegebenen Gegenstand/Stapel am aktuellen Punkt des Charakters auf den
# Boden.
#
# Integer 1 – die Übertragungsanforderung wurde vom Client akzeptiert; 0 – nicht abgeschlossen.
# Dies ist weder serial noch eine Serverbestätigung.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # loot wird über AddObject angegeben.
    # Exists prüft die Verfügbarkeit, nicht die Serverberechtigung zur Migration.

    # loot wird über AddObject angegeben.
    IF UO.Exists('loot') THEN
        VAR ok = UO.DropHere('loot')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- loot wird über AddObject angegeben.
- Exists prüft die Verfügbarkeit, nicht die Serverberechtigung zur Migration.

### Behandeln Sie die Ablehnung des Kunden

```vb
# Behandeln Sie die Ablehnung des Kunden
#
# Überträgt den gesamten angegebenen Gegenstand/Stapel am aktuellen Punkt des Charakters auf den
# Boden.
#
# Integer 1 – die Übertragungsanforderung wurde vom Client akzeptiert; 0 – nicht abgeschlossen.
# Dies ist weder serial noch eine Serverbestätigung.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # ok — Integer 1/0.
    # Um das Serverergebnis zu bestätigen, überprüfen Sie separat die Position und den Container des
    # Artikels.

    # ok — Integer 1/0.
    VAR ok = UO.DropHere('loot')
    IF ok = 0 THEN
        UO.Print('Drop request was not accepted')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ok — Integer 1/0.
- Um das Serverergebnis zu bestätigen, überprüfen Sie separat die Position und den Container des Artikels.

---

[ru](API-UO-DropHere) · [en](API-UO-DropHere-en) · [uk](API-UO-DropHere-uk) · [de](API-UO-DropHere-de) · [fr](API-UO-DropHere-fr) · [it](API-UO-DropHere-it) · [es](API-UO-DropHere-es) · [zh-tw](API-UO-DropHere-zh-tw) · [ja](API-UO-DropHere-ja) · [ko](API-UO-DropHere-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
