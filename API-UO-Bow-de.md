# UO.Bow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet die Aktion des Charakters bow über GameActions.EmoteAction.

## Genaue Syntax

```text
UO.Bow() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Dies ist die Animation/Aktion des Charakters. Der Befehl gibt keine Serverbestätigung zurück und wartet nicht auf den Abschluss der Animation.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Sendet die Aktion des Charakters bow über GameActions.EmoteAction. Zu diesem Zeitpunkt werden `Bow` aufgerufen. Dies ist die Animation/Aktion des Charakters. Der Befehl gibt keine Serverbestätigung zurück und wartet nicht auf den Abschluss der Animation.

```csharp
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. Bow

Die `Bow`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Bow`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Verbeuge dich

```vb
# Verbeuge dich
#
# Sendet die Aktion des Charakters bow über GameActions.EmoteAction.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Schicken Sie eine Verbeugung.

    # Schicken Sie eine Verbeugung.
    UO.Bow()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Schicken Sie eine Verbeugung.

### Verbeuge dich bei der Verbindung

```vb
# Verbeuge dich bei der Verbindung
#
# Sendet die Aktion des Charakters bow über GameActions.EmoteAction.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Vor dem Absenden der Aktion wird die Verbindung überprüft.

    # Vor dem Absenden der Aktion wird die Verbindung überprüft.
    IF UO.Connected THEN
        UO.Bow()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Vor dem Absenden der Aktion wird die Verbindung überprüft.

### Willkommensprozedur

```vb
# Willkommensprozedur
#
# Sendet die Aktion des Charakters bow über GameActions.EmoteAction.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Greet()
    # Sendet eine Verbeugung, ohne auf die Animation zu warten.
    UO.Bow()
END SUB

SUB Main()
    # Die vollständig deklarierte Prozedur löst dieselbe Aktion aus.

    Greet()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die vollständig deklarierte Prozedur löst dieselbe Aktion aus.

---

[ru](API-UO-Bow) · [en](API-UO-Bow-en) · [uk](API-UO-Bow-uk) · [de](API-UO-Bow-de) · [fr](API-UO-Bow-fr) · [it](API-UO-Bow-it) · [es](API-UO-Bow-es) · [zh-tw](API-UO-Bow-zh-tw) · [ja](API-UO-Bow-ja) · [ko](API-UO-Bow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
