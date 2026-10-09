# UO.ContainerOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Setzt den angegebenen Empfangscontainer runtime zurück.

## Genaue Syntax

```text
UO.ContainerOff() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Ruft UnsetReceivingContainer auf und schreibt State.ReceivingContainer=0. Die folgenden Grab-Operationen ohne explizite Zuweisung verwenden den Rucksack, sofern einer verfügbar ist. Elemente werden nicht verschoben und das Containerfenster wird nicht geschlossen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. UnsetReceivingContainer

Setzt den angegebenen Empfangscontainer runtime zurück. Zu diesem Zeitpunkt werden `UnsetReceivingContainer` aufgerufen. Ruft UnsetReceivingContainer auf und schreibt State.ReceivingContainer=0. Die folgenden Grab-Operationen ohne explizite Zuweisung verwenden den Rucksack, sofern einer verfügbar ist. Elemente werden nicht verschoben und das Containerfenster wird nicht geschlossen.

```csharp
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

Die `UnsetReceivingContainer`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `ReceivingContainer` wird gelesen oder geändert.

```csharp
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UnsetReceivingContainer`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Zuordnung zurücksetzen

```vb
# Zuordnung zurücksetzen
#
# Setzt den angegebenen Empfangscontainer runtime zurück.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Zustand ReceivingContainer wird zu 0.

    # Der Zustand ReceivingContainer wird zu 0.
    UO.ContainerOff()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Zustand ReceivingContainer wird zu 0.

### Nach Zuweisung zurücksetzen

```vb
# Nach Zuweisung zurücksetzen
#
# Setzt den angegebenen Empfangscontainer runtime zurück.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Zuweisung wird gelöscht; Durch die Aktion wird der Inhalt nicht verschoben.

    # Die Zuweisung wird gelöscht; Durch die Aktion wird der Inhalt nicht verschoben.
    UO.SetReceivingContainer('backpack')
    UO.ContainerOff()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Zuweisung wird gelöscht; Durch die Aktion wird der Inhalt nicht verschoben.

### Zurücksetzen

```vb
# Zurücksetzen
#
# Setzt den angegebenen Empfangscontainer runtime zurück.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Nullzustand ermöglicht ein wiederholtes Zurücksetzen.

    # Der Nullzustand ermöglicht ein wiederholtes Zurücksetzen.
    UO.ContainerOff()
    UO.ContainerOff()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Nullzustand ermöglicht ein wiederholtes Zurücksetzen.

---

[ru](API-UO-ContainerOff) · [en](API-UO-ContainerOff-en) · [uk](API-UO-ContainerOff-uk) · [de](API-UO-ContainerOff-de) · [fr](API-UO-ContainerOff-fr) · [it](API-UO-ContainerOff-it) · [es](API-UO-ContainerOff-es) · [zh-tw](API-UO-ContainerOff-zh-tw) · [ja](API-UO-ContainerOff-ja) · [ko](API-UO-ContainerOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
