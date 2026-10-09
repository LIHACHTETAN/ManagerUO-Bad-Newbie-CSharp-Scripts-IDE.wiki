# UO.AddDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt der legacy-Liste `AddDir` des BASIC runtime-Status einen Zeichenfolgeneintrag hinzu. In der aktuellen Implementierung handelt es sich hierbei nicht um einen Bewegungsbefehl oder eine Änderung der Zeichenrichtung.

## Genaue Syntax

```text
UO.AddDir(directions:Any) -> Unit
```

## Parameter

- `directions` — eine Zeichenfolge, die in der legacy-Liste gespeichert ist. Die Bedeutung und das Format des Werts hängen vom kompatiblen Skript ab, das ihn verwendet.

## Rückgabewert

`Unit`. Der hinzugefügte Eintrag ist keine Bestätigung der Bewegung.

## Verhalten

- Der Wert wird zur Liste `AddDir` des aktuellen Zustands runtime hinzugefügt. Der Aufruf selbst überträgt kein Bewegungspaket, bewegt den Charakter nicht und verfügt nicht über einen dokumentierten öffentlichen getter zum Lesen dieser Liste.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Fügt der legacy-Liste `AddDir` des BASIC runtime-Status einen Zeichenfolgeneintrag hinzu. In der aktuellen Implementierung handelt es sich hierbei nicht um einen Bewegungsbefehl oder eine Änderung der Zeichenrichtung. Der Wert wird zur Liste `AddDir` des aktuellen Zustands runtime hinzugefügt. Der Aufruf selbst überträgt kein Bewegungspaket, bewegt den Charakter nicht und verfügt nicht über einen dokumentierten öffentlichen getter zum Lesen dieser Liste.

```csharp
case "adddir":
                case "addfindlist":
                case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Externes Befehlsergebnis: `Unit`. Der hinzugefügte Eintrag ist keine Bestätigung der Bewegung.


## Beispiele

### Speichern Sie die Richtung als kompatiblen legacy-Eintrag, ohne das Zeichen zu verschieben.

```vb
# Speichern Sie die Richtung als kompatiblen legacy-Eintrag, ohne das Zeichen zu verschieben.
#
# Fügt der legacy-Liste `AddDir` des BASIC runtime-Status einen Zeichenfolgeneintrag hinzu. In
# der aktuellen Implementierung handelt es sich hierbei nicht um einen Bewegungsbefehl oder eine
# Änderung der Zeichenrichtung.
#
# `Unit`. Der hinzugefügte Eintrag ist keine Bestätigung der Bewegung.

SUB Main()
    # Speichern Sie die Richtung als kompatiblen legacy-Eintrag, ohne das Zeichen zu verschieben.

    # Speichern Sie die Richtung als kompatiblen legacy-Eintrag, ohne das Zeichen zu verschieben.
    UO.AddDir('E')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Speichern Sie die Richtung als kompatiblen legacy-Eintrag, ohne das Zeichen zu verschieben.

### Übergeben Sie den Wert der Variablen an die legacy-Liste AddDir.

```vb
# Übergeben Sie den Wert der Variablen an die legacy-Liste AddDir.
#
# Fügt der legacy-Liste `AddDir` des BASIC runtime-Status einen Zeichenfolgeneintrag hinzu. In
# der aktuellen Implementierung handelt es sich hierbei nicht um einen Bewegungsbefehl oder eine
# Änderung der Zeichenrichtung.
#
# `Unit`. Der hinzugefügte Eintrag ist keine Bestätigung der Bewegung.

SUB Main()
    # Übergeben Sie den Wert der Variablen an die legacy-Liste AddDir.

    # Übergeben Sie den Wert der Variablen an die legacy-Liste AddDir.
    VAR directionEntry = 'north-east'
    UO.AddDir(directionEntry)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Übergeben Sie den Wert der Variablen an die legacy-Liste AddDir.

### Jeder Aufruf fügt dem runtime-Status einen weiteren String-Eintrag hinzu.

```vb
# Jeder Aufruf fügt dem runtime-Status einen weiteren String-Eintrag hinzu.
#
# Fügt der legacy-Liste `AddDir` des BASIC runtime-Status einen Zeichenfolgeneintrag hinzu. In
# der aktuellen Implementierung handelt es sich hierbei nicht um einen Bewegungsbefehl oder eine
# Änderung der Zeichenrichtung.
#
# `Unit`. Der hinzugefügte Eintrag ist keine Bestätigung der Bewegung.

SUB AddLegacyDirection(entry AS String)
    # Jeder Aufruf fügt dem runtime-Status einen weiteren String-Eintrag hinzu.
    UO.AddDir(entry)
END SUB

SUB Main()
    # Jeder Aufruf fügt dem runtime-Status einen weiteren String-Eintrag hinzu.
    # Auch die Hilfsprozedur sendet keinen Bewegungsbefehl.

    # Auch die Hilfsprozedur sendet keinen Bewegungsbefehl.
    AddLegacyDirection('W')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Jeder Aufruf fügt dem runtime-Status einen weiteren String-Eintrag hinzu.
- Auch die Hilfsprozedur sendet keinen Bewegungsbefehl.

---

[ru](API-UO-AddDir) · [en](API-UO-AddDir-en) · [uk](API-UO-AddDir-uk) · [de](API-UO-AddDir-de) · [fr](API-UO-AddDir-fr) · [it](API-UO-AddDir-it) · [es](API-UO-AddDir-es) · [zh-tw](API-UO-AddDir-zh-tw) · [ja](API-UO-AddDir-ja) · [ko](API-UO-AddDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
