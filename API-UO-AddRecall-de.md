# UO.AddRecall

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt den übergebenen Wert zur legacy-Liste `AddRecall` des BASIC runtime-Status hinzu. In der aktuellen Implementierung verwendet der Anruf nicht das Buch und löst keine Teleportation aus.

## Genaue Syntax

```text
UO.AddRecall(bookSerial:Any) -> Unit
```

## Parameter

- `bookSerial` — ein Bezeichnerwert, den ein kompatibles Skript als legacy-Listeneintrag speichert. Runtime serialisiert den übergebenen Wert in einen String.

## Rückgabewert

`Unit`. Der Anruf gibt kein Ergebnis zurück und bestätigt nicht das Vorhandensein des Buches.

## Verhalten

- Der Wert wird zur Liste `AddRecall` des aktuellen Zustands runtime hinzugefügt. In ClassicUO sendet dieser compatibility-list selbst keine Spielbefehle und verfügt nicht über einen dokumentierten öffentlichen getter zum Lesen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Fügt den übergebenen Wert zur legacy-Liste `AddRecall` des BASIC runtime-Status hinzu. In der aktuellen Implementierung verwendet der Anruf nicht das Buch und löst keine Teleportation aus. Der Wert wird zur Liste `AddRecall` des aktuellen Zustands runtime hinzugefügt. In ClassicUO sendet dieser compatibility-list selbst keine Spielbefehle und verfügt nicht über einen dokumentierten öffentlichen getter zum Lesen.

```csharp
case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Externes Befehlsergebnis: `Unit`. Der Anruf gibt kein Ergebnis zurück und bestätigt nicht das Vorhandensein des Buches.


## Beispiele

### Wert als compatibility-Daten speichern, Recall nicht ausführen.

```vb
# Wert als compatibility-Daten speichern, Recall nicht ausführen.
#
# Fügt den übergebenen Wert zur legacy-Liste `AddRecall` des BASIC runtime-Status hinzu. In der
# aktuellen Implementierung verwendet der Anruf nicht das Buch und löst keine Teleportation aus.
#
# `Unit`. Der Anruf gibt kein Ergebnis zurück und bestätigt nicht das Vorhandensein des Buches.

SUB Main()
    # Wert als compatibility-Daten speichern, Recall nicht ausführen.

    # Wert als compatibility-Daten speichern, Recall nicht ausführen.
    UO.AddRecall('0x40012345')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Wert als compatibility-Daten speichern, Recall nicht ausführen.

### Übergeben Sie den Bezeichner über eine String-Variable.

```vb
# Übergeben Sie den Bezeichner über eine String-Variable.
#
# Fügt den übergebenen Wert zur legacy-Liste `AddRecall` des BASIC runtime-Status hinzu. In der
# aktuellen Implementierung verwendet der Anruf nicht das Buch und löst keine Teleportation aus.
#
# `Unit`. Der Anruf gibt kein Ergebnis zurück und bestätigt nicht das Vorhandensein des Buches.

SUB Main()
    # Übergeben Sie den Bezeichner über eine String-Variable.

    # Übergeben Sie den Bezeichner über eine String-Variable.
    VAR bookSerial = '0x40012345'
    UO.AddRecall(bookSerial)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Übergeben Sie den Bezeichner über eine String-Variable.

### Jeder Aufruf fügt einen separaten Eintrag zu AddRecall des aktuellen runtime hinzu.

```vb
# Jeder Aufruf fügt einen separaten Eintrag zu AddRecall des aktuellen runtime hinzu.
#
# Fügt den übergebenen Wert zur legacy-Liste `AddRecall` des BASIC runtime-Status hinzu. In der
# aktuellen Implementierung verwendet der Anruf nicht das Buch und löst keine Teleportation aus.
#
# `Unit`. Der Anruf gibt kein Ergebnis zurück und bestätigt nicht das Vorhandensein des Buches.

SUB Main()
    # Jeder Aufruf fügt einen separaten Eintrag zu AddRecall des aktuellen runtime hinzu.

    # Jeder Aufruf fügt einen separaten Eintrag zu AddRecall des aktuellen runtime hinzu.
    UO.AddRecall('0x40012345')
    UO.AddRecall('0x40012346')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Jeder Aufruf fügt einen separaten Eintrag zu AddRecall des aktuellen runtime hinzu.

---

[ru](API-UO-AddRecall) · [en](API-UO-AddRecall-en) · [uk](API-UO-AddRecall-uk) · [de](API-UO-AddRecall-de) · [fr](API-UO-AddRecall-fr) · [it](API-UO-AddRecall-it) · [es](API-UO-AddRecall-es) · [zh-tw](API-UO-AddRecall-zh-tw) · [ja](API-UO-AddRecall-ja) · [ko](API-UO-AddRecall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
