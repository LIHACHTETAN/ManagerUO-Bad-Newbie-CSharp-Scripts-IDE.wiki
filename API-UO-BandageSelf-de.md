# UO.BandageSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Platziert den Charakter als wait-target und verwendet einen aus dem Rucksack ausgewählten Verband des Typs `0x0E21`. Der Vorgang wird vom Client gesendet und vom Server asynchron ausgeführt.

## Genaue Syntax

```text
UO.BandageSelf() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

`Unit`. Die Methode gibt den Behandlungsstatus nicht zurück und wartet nicht, bis der Verband abgeschlossen ist.

## Verhalten

- Runtime setzt das Ziel auf `Self`, durchsucht dann den Rucksack nach dem am besten passenden Artikel vom Typ `0x0E21` mit einem beliebigen hue und verwendet ihn. Wird der Verband nicht gefunden, meldet die Suche dies an das Systemprotokoll; Das Suchergebnis wird nicht an das aufrufende Skript zurückgegeben. Die Möglichkeit und das Ergebnis der Behandlung hängen vom Serverstatus des Charakters ab.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. BandageSelf

Platziert den Charakter als wait-target und verwendet einen aus dem Rucksack ausgewählten Verband des Typs `0x0E21`. Der Vorgang wird vom Client gesendet und vom Server asynchron ausgeführt. Runtime setzt das Ziel auf `Self`, durchsucht dann den Rucksack nach dem am besten passenden Artikel vom Typ `0x0E21` mit einem beliebigen hue und verwendet ihn. Wird der Verband nicht gefunden, meldet die Suche dies an das Systemprotokoll; Das Suchergebnis wird nicht an das aufrufende Skript zurückgegeben. Die Möglichkeit und das Ergebnis der Behandlung hängen vom Serverstatus des Charakters ab.

```csharp
public void BandageSelf()
        {
            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));
            if (foundBandages != string.Empty)
            {
                WaitTargetSelf();
                UseObject(foundBandages);
            }
            else
                SystemMessage("No bandages found.");
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `BandageSelf`.

Externes Befehlsergebnis: `Unit`. Die Methode gibt den Behandlungsstatus nicht zurück und wartet nicht, bis der Verband abgeschlossen ist.


## Beispiele

### Benutzen Sie einmal den Verband aus dem Rucksack für sich selbst.

```vb
# Benutzen Sie einmal den Verband aus dem Rucksack für sich selbst.
#
# Platziert den Charakter als wait-target und verwendet einen aus dem Rucksack ausgewählten
# Verband des Typs `0x0E21`. Der Vorgang wird vom Client gesendet und vom Server asynchron
# ausgeführt.
#
# `Unit`. Die Methode gibt den Behandlungsstatus nicht zurück und wartet nicht, bis der Verband
# abgeschlossen ist.

SUB Main()
    # Benutzen Sie einmal den Verband aus dem Rucksack für sich selbst.

    # Benutzen Sie einmal den Verband aus dem Rucksack für sich selbst.
    UO.BandageSelf()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Benutzen Sie einmal den Verband aus dem Rucksack für sich selbst.

### Überprüfen Sie zunächst die Verbindung und lösen Sie dann die Aktion aus. Der Anruf wartet nicht auf das Ende der Behandlung.

```vb
# Überprüfen Sie zunächst die Verbindung und lösen Sie dann die Aktion aus. Der Anruf wartet
# nicht auf das Ende der Behandlung.
#
# Platziert den Charakter als wait-target und verwendet einen aus dem Rucksack ausgewählten
# Verband des Typs `0x0E21`. Der Vorgang wird vom Client gesendet und vom Server asynchron
# ausgeführt.
#
# `Unit`. Die Methode gibt den Behandlungsstatus nicht zurück und wartet nicht, bis der Verband
# abgeschlossen ist.

SUB Main()
    # Überprüfen Sie zunächst die Verbindung und lösen Sie dann die Aktion aus. Der Anruf wartet
    # nicht auf das Ende der Behandlung.

    # Überprüfen Sie zunächst die Verbindung und lösen Sie dann die Aktion aus. Der Anruf wartet nicht auf das Ende der Behandlung.
    IF UO.Connected THEN
        UO.BandageSelf()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Überprüfen Sie zunächst die Verbindung und lösen Sie dann die Aktion aus. Der Anruf wartet nicht auf das Ende der Behandlung.

### Das Verfahren meldet nur die Verwendung des Verbandes und nicht den Erfolg der Behandlung.

```vb
# Das Verfahren meldet nur die Verwendung des Verbandes und nicht den Erfolg der Behandlung.
#
# Platziert den Charakter als wait-target und verwendet einen aus dem Rucksack ausgewählten
# Verband des Typs `0x0E21`. Der Vorgang wird vom Client gesendet und vom Server asynchron
# ausgeführt.
#
# `Unit`. Die Methode gibt den Behandlungsstatus nicht zurück und wartet nicht, bis der Verband
# abgeschlossen ist.

SUB ApplyBandage()
    # Das Verfahren meldet nur die Verwendung des Verbandes und nicht den Erfolg der Behandlung.
    UO.BandageSelf()
END SUB

SUB Main()
    # Das Verfahren meldet nur die Verwendung des Verbandes und nicht den Erfolg der Behandlung.

    ApplyBandage()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Verfahren meldet nur die Verwendung des Verbandes und nicht den Erfolg der Behandlung.

---

[ru](API-UO-BandageSelf) · [en](API-UO-BandageSelf-en) · [uk](API-UO-BandageSelf-uk) · [de](API-UO-BandageSelf-de) · [fr](API-UO-BandageSelf-fr) · [it](API-UO-BandageSelf-it) · [es](API-UO-BandageSelf-es) · [zh-tw](API-UO-BandageSelf-zh-tw) · [ja](API-UO-BandageSelf-ja) · [ko](API-UO-BandageSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
