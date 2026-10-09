# UO.EmoteAction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet den Stringnamen der Aktion/Animation des Charakters an GameActions.EmoteAction.

## Genaue Syntax

```text
UO.EmoteAction(action:Any) -> Unit
```

## Parameter

- `action` — Aktionsname, z. B. bow oder salute; konvertiert in String. Die Aktionserkennung wird von GameActions durchgeführt.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Dies ist eine Charakteraktion, nicht das Abdrucken einer Phrase in einer Zeitschrift. Der Befehl gibt keine Serverbestätigung zurück und wartet nicht auf eine Animation.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Sendet den Zeichenfolgennamen der Aktion/Animation des Charakters an GameActions.EmoteAction. Zu diesem Zeitpunkt werden `EmoteAction` aufgerufen. Dies ist eine Charakteraktion, nicht das Abdrucken einer Phrase in einer Zeitschrift. Der Befehl gibt keine Serverbestätigung zurück und wartet nicht auf eine Animation.

```csharp
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. EmoteAction

Die `EmoteAction`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `EmoteAction`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Verbeuge dich

```vb
# Verbeuge dich
#
# Sendet den Stringnamen der Aktion/Animation des Charakters an GameActions.EmoteAction.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Aktionsname bow wird übergeben.

    # Der Aktionsname bow wird übergeben.
    UO.EmoteAction('bow')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Aktionsname bow wird übergeben.

### Grüße

```vb
# Grüße
#
# Sendet den Stringnamen der Aktion/Animation des Charakters an GameActions.EmoteAction.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Aktionsname salute wird übergeben.

    # Der Aktionsname salute wird übergeben.
    UO.EmoteAction('salute')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Aktionsname salute wird übergeben.

### Name aus Variable

```vb
# Name aus Variable
#
# Sendet den Stringnamen der Aktion/Animation des Charakters an GameActions.EmoteAction.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Zeichenfolge action wird ohne Zuweisung eines Objektziels übergeben.

    # Die Zeichenfolge action wird ohne Zuweisung eines Objektziels übergeben.
    VAR action = 'bow'
    UO.EmoteAction(action)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Zeichenfolge action wird ohne Zuweisung eines Objektziels übergeben.

---

[ru](API-UO-EmoteAction) · [en](API-UO-EmoteAction-en) · [uk](API-UO-EmoteAction-uk) · [de](API-UO-EmoteAction-de) · [fr](API-UO-EmoteAction-fr) · [it](API-UO-EmoteAction-it) · [es](API-UO-EmoteAction-es) · [zh-tw](API-UO-EmoteAction-zh-tw) · [ja](API-UO-EmoteAction-ja) · [ko](API-UO-EmoteAction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
