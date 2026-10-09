# UO.BoxHack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt einen Hinweis aus, dass der ältere native Client-Patch BoxHack ClassicUO nicht mehr benötigt wird.

## Genaue Syntax

```text
UO.BoxHack() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Der Zweig ExecuteLegacyManualAlias ruft nur SystemMessage auf. Bewegung, Sprache, Container oder Netzwerkprotokoll werden nicht korrigiert.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Gibt einen Hinweis aus, dass der ältere native Client-Patch BoxHack ClassicUO nicht mehr benötigt wird. Der Zweig ExecuteLegacyManualAlias ruft nur SystemMessage auf. Bewegung, Sprache, Container oder Netzwerkprotokoll werden nicht korrigiert.

```csharp
case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Kompatibilitätshinweis

```vb
# Kompatibilitätshinweis
#
# Gibt einen Hinweis aus, dass der ältere native Client-Patch BoxHack ClassicUO nicht mehr
# benötigt wird.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Meldung beschreibt, dass der alte Patch nicht benötigt wird.

    # Die Meldung beschreibt, dass der alte Patch nicht benötigt wird.
    UO.BoxHack()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Meldung beschreibt, dass der alte Patch nicht benötigt wird.

### Einberufungsvorgang

```vb
# Einberufungsvorgang
#
# Gibt einen Hinweis aus, dass der ältere native Client-Patch BoxHack ClassicUO nicht mehr
# benötigt wird.
#
# Unit – Es gibt keinen Rückgabewert.

SUB CompatibilityNotice()
    # Bei einem kompatiblen Anruf wird nur eine Nachricht gedruckt.
    UO.BoxHack()
END SUB

SUB Main()
    # Das Kompatibilitätsverfahren verändert die Spielwelt nicht.

    CompatibilityNotice()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Kompatibilitätsverfahren verändert die Spielwelt nicht.

### Fortsetzung des Drehbuchs

```vb
# Fortsetzung des Drehbuchs
#
# Gibt einen Hinweis aus, dass der ältere native Client-Patch BoxHack ClassicUO nicht mehr
# benötigt wird.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Nach der Diagnosemeldung wird die Ausführung fortgesetzt.

    # Nach der Diagnosemeldung wird die Ausführung fortgesetzt.
    UO.BoxHack()
    UO.Print('continued')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nach der Diagnosemeldung wird die Ausführung fortgesetzt.

---

[ru](API-UO-BoxHack) · [en](API-UO-BoxHack-en) · [uk](API-UO-BoxHack-uk) · [de](API-UO-BoxHack-de) · [fr](API-UO-BoxHack-fr) · [it](API-UO-BoxHack-it) · [es](API-UO-BoxHack-es) · [zh-tw](API-UO-BoxHack-zh-tw) · [ja](API-UO-BoxHack-ja) · [ko](API-UO-BoxHack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
