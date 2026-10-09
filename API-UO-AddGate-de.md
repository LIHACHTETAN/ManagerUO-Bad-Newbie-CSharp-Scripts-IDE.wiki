# UO.AddGate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt den übergebenen Wert zur legacy-Liste `AddGate` des BASIC runtime-Status hinzu. In der aktuellen Implementierung öffnet der Anruf weder das Tor noch löst er eine Teleportation aus.

## Genaue Syntax

```text
UO.AddGate(bookSerial:Any) -> Unit
```

## Parameter

- `bookSerial` — ein Bezeichnerwert, den ein kompatibles Skript als legacy-Listeneintrag speichert. Im aktuellen runtime wird der Wert in eine Zeichenfolge serialisiert; Der Befehl prüft nicht, ob ein Objekt in der Welt existiert.

## Rückgabewert

`Unit`. Das Team bestätigt weder die Verfügbarkeit des Buches noch die Erstellung des Spieleportals.

## Verhalten

- Der Wert wird zur Liste `AddGate` des aktuellen Zustands runtime hinzugefügt. In ClassicUO löst dieser compatibility-list keine Spielaktion aus und verfügt nicht über einen dokumentierten öffentlichen getter zum Lesen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Fügt den übergebenen Wert zur legacy-Liste `AddGate` des BASIC runtime-Status hinzu. In der aktuellen Implementierung öffnet der Anruf weder das Tor noch löst er eine Teleportation aus. Der Wert wird zur Liste `AddGate` des aktuellen Zustands runtime hinzugefügt. In ClassicUO löst dieser compatibility-list keine Spielaktion aus und verfügt nicht über einen dokumentierten öffentlichen getter zum Lesen.

```csharp
case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Externes Befehlsergebnis: `Unit`. Das Team bestätigt weder die Verfügbarkeit des Buches noch die Erstellung des Spieleportals.


## Beispiele

### Speichern Sie die ID als legacy-Daten, ohne das Tor zu öffnen.

```vb
# Speichern Sie die ID als legacy-Daten, ohne das Tor zu öffnen.
#
# Fügt den übergebenen Wert zur legacy-Liste `AddGate` des BASIC runtime-Status hinzu. In der
# aktuellen Implementierung öffnet der Anruf weder das Tor noch löst er eine Teleportation aus.
#
# `Unit`. Das Team bestätigt weder die Verfügbarkeit des Buches noch die Erstellung des
# Spieleportals.

SUB Main()
    # Speichern Sie die ID als legacy-Daten, ohne das Tor zu öffnen.

    # Speichern Sie die ID als legacy-Daten, ohne das Tor zu öffnen.
    UO.AddGate('0x40012345')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Speichern Sie die ID als legacy-Daten, ohne das Tor zu öffnen.

### Verwenden Sie den Wert aus der Zeichenfolge, die an ein kompatibles Skript übergeben wurde.

```vb
# Verwenden Sie den Wert aus der Zeichenfolge, die an ein kompatibles Skript übergeben wurde.
#
# Fügt den übergebenen Wert zur legacy-Liste `AddGate` des BASIC runtime-Status hinzu. In der
# aktuellen Implementierung öffnet der Anruf weder das Tor noch löst er eine Teleportation aus.
#
# `Unit`. Das Team bestätigt weder die Verfügbarkeit des Buches noch die Erstellung des
# Spieleportals.

SUB Main()
    # Verwenden Sie den Wert aus der Zeichenfolge, die an ein kompatibles Skript übergeben wurde.

    # Verwenden Sie den Wert aus der Zeichenfolge, die an ein kompatibles Skript übergeben wurde.
    VAR bookSerial = '0x40012345'
    UO.AddGate(bookSerial)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Verwenden Sie den Wert aus der Zeichenfolge, die an ein kompatibles Skript übergeben wurde.

### Schreiben Sie den Wert in die runtime-Liste AddGate.

```vb
# Schreiben Sie den Wert in die runtime-Liste AddGate.
#
# Fügt den übergebenen Wert zur legacy-Liste `AddGate` des BASIC runtime-Status hinzu. In der
# aktuellen Implementierung öffnet der Anruf weder das Tor noch löst er eine Teleportation aus.
#
# `Unit`. Das Team bestätigt weder die Verfügbarkeit des Buches noch die Erstellung des
# Spieleportals.

SUB RememberGateBook(bookSerial AS String)
    # Schreiben Sie den Wert in die runtime-Liste AddGate.
    UO.AddGate(bookSerial)
END SUB

SUB Main()
    # Schreiben Sie den Wert in die runtime-Liste AddGate.
    # Der Anruf speichert compatibility-Daten; Er benutzt das Buch nicht auf der Welt.

    # Der Anruf speichert compatibility-Daten; Er benutzt das Buch nicht auf der Welt.
    RememberGateBook('0x40012345')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Schreiben Sie den Wert in die runtime-Liste AddGate.
- Der Anruf speichert compatibility-Daten; Er benutzt das Buch nicht auf der Welt.

---

[ru](API-UO-AddGate) · [en](API-UO-AddGate-en) · [uk](API-UO-AddGate-uk) · [de](API-UO-AddGate-de) · [fr](API-UO-AddGate-fr) · [it](API-UO-AddGate-it) · [es](API-UO-AddGate-es) · [zh-tw](API-UO-AddGate-zh-tw) · [ja](API-UO-AddGate-ja) · [ko](API-UO-AddGate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
