# UO.AddStep

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt den übergebenen Wert zur legacy-Liste `AddStep` des BASIC runtime-Status hinzu. In der aktuellen Implementierung verschiebt der Aufruf weder das Zeichen noch ändert er die Richtung.

## Genaue Syntax

```text
UO.AddStep(directions:Any) -> Unit
```

## Parameter

- `directions` — ein Wert, der runtime in Text umwandelt und zur compatibility-Liste `AddStep` hinzufügt. Die Richtung selbst ist nicht interpretierbar.

## Rückgabewert

`Unit`. Der Aufruf gibt keinen Wert zurück und bestätigt den Umzug nicht.

## Verhalten

- Jeder Aufruf fügt eine Zeichenfolgendarstellung des Arguments zur Liste `AddStep` des aktuellen Status runtime hinzu. Dieser legacy-Eintrag sendet keinen Bewegungsbefehl und verfügt in der aktuellen Implementierung nicht über einen öffentlichen getter.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Fügt den übergebenen Wert zur legacy-Liste `AddStep` des BASIC runtime-Status hinzu. In der aktuellen Implementierung verschiebt der Aufruf weder das Zeichen noch ändert er die Richtung. Jeder Aufruf fügt eine Zeichenfolgendarstellung des Arguments zur Liste `AddStep` des aktuellen Status runtime hinzu. Dieser legacy-Eintrag sendet keinen Bewegungsbefehl und verfügt in der aktuellen Implementierung nicht über einen öffentlichen getter.

```csharp
case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Externes Befehlsergebnis: `Unit`. Der Aufruf gibt keinen Wert zurück und bestätigt den Umzug nicht.


## Beispiele

### Schreiben Sie den Wert in die legacy-Liste; Der Charakter bewegt sich nicht.

```vb
# Schreiben Sie den Wert in die legacy-Liste; Der Charakter bewegt sich nicht.
#
# Fügt den übergebenen Wert zur legacy-Liste `AddStep` des BASIC runtime-Status hinzu. In der
# aktuellen Implementierung verschiebt der Aufruf weder das Zeichen noch ändert er die Richtung.
#
# `Unit`. Der Aufruf gibt keinen Wert zurück und bestätigt den Umzug nicht.

SUB Main()
    # Schreiben Sie den Wert in die legacy-Liste; Der Charakter bewegt sich nicht.

    # Schreiben Sie den Wert in die legacy-Liste; Der Charakter bewegt sich nicht.
    UO.AddStep(2)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Schreiben Sie den Wert in die legacy-Liste; Der Charakter bewegt sich nicht.

### Textwert übergeben: Er wird als Datensatz gespeichert und nicht als Richtung ausgeführt.

```vb
# Textwert übergeben: Er wird als Datensatz gespeichert und nicht als Richtung ausgeführt.
#
# Fügt den übergebenen Wert zur legacy-Liste `AddStep` des BASIC runtime-Status hinzu. In der
# aktuellen Implementierung verschiebt der Aufruf weder das Zeichen noch ändert er die Richtung.
#
# `Unit`. Der Aufruf gibt keinen Wert zurück und bestätigt den Umzug nicht.

SUB Main()
    # Textwert übergeben: Er wird als Datensatz gespeichert und nicht als Richtung ausgeführt.

    # Textwert übergeben: Er wird als Datensatz gespeichert und nicht als Richtung ausgeführt.
    VAR legacyValue = 'east'
    UO.AddStep(legacyValue)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Textwert übergeben: Er wird als Datensatz gespeichert und nicht als Richtung ausgeführt.

### Jeder Aufruf fügt einen separaten Eintrag zu AddStep des aktuellen runtime hinzu.

```vb
# Jeder Aufruf fügt einen separaten Eintrag zu AddStep des aktuellen runtime hinzu.
#
# Fügt den übergebenen Wert zur legacy-Liste `AddStep` des BASIC runtime-Status hinzu. In der
# aktuellen Implementierung verschiebt der Aufruf weder das Zeichen noch ändert er die Richtung.
#
# `Unit`. Der Aufruf gibt keinen Wert zurück und bestätigt den Umzug nicht.

SUB Main()
    # Jeder Aufruf fügt einen separaten Eintrag zu AddStep des aktuellen runtime hinzu.

    # Jeder Aufruf fügt einen separaten Eintrag zu AddStep des aktuellen runtime hinzu.
    UO.AddStep(1)
    UO.AddStep(2)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Jeder Aufruf fügt einen separaten Eintrag zu AddStep des aktuellen runtime hinzu.

---

[ru](API-UO-AddStep) · [en](API-UO-AddStep-en) · [uk](API-UO-AddStep-uk) · [de](API-UO-AddStep-de) · [fr](API-UO-AddStep-fr) · [it](API-UO-AddStep-it) · [es](API-UO-AddStep-es) · [zh-tw](API-UO-AddStep-zh-tw) · [ja](API-UO-AddStep-ja) · [ko](API-UO-AddStep-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
