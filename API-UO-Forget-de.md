# UO.Forget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht ohne Meldung den gespeicherten Namen aus runtime Objects.

## Genaue Syntax

```text
UO.Forget(name:Any) -> Unit
```

## Parameter

- `name` — Der Datensatzname, der in String konvertiert wird.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Der Thread ruft state.Objects.Remove auf. Im Gegensatz zu DeleteObject druckt dieses Formular keine Bestätigung aus und meldet auch keinen fehlenden Namen. Das Spielweltobjekt wird nicht gelöscht.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Ohne Meldung wird der gespeicherte Name aus runtime Objects gelöscht. Der Status von `Objects` wird gelesen oder geändert. Der Thread ruft state.Objects.Remove auf. Im Gegensatz zu DeleteObject druckt dieses Formular keine Bestätigung aus und meldet auch keinen fehlenden Namen. Das Spielweltobjekt wird nicht gelöscht.

```csharp
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Temporären Namen entfernen

```vb
# Temporären Namen entfernen
#
# Löscht ohne Meldung den gespeicherten Namen aus runtime Objects.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Lediglich die Zuordnung des Namens zu serial wird entfernt.

    # Lediglich die Zuordnung des Namens zu serial wird entfernt.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Lediglich die Zuordnung des Namens zu serial wird entfernt.

### Fehlender Name

```vb
# Fehlender Name
#
# Löscht ohne Meldung den gespeicherten Namen aus runtime Objects.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Ein fehlender Name ist ohne Nachricht zulässig.

    # Ein fehlender Name ist ohne Nachricht zulässig.
    UO.Forget('missing-example-name')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein fehlender Name ist ohne Nachricht zulässig.

### Name aus Variable

```vb
# Name aus Variable
#
# Löscht ohne Meldung den gespeicherten Namen aus runtime Objects.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Löschung betrifft genau die Zeile name.

    # Die Löschung betrifft genau die Zeile name.
    VAR name = 'temporary'
    UO.EasyObject(name,UO.Self())
    UO.Forget(name)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Löschung betrifft genau die Zeile name.

---

[ru](API-UO-Forget) · [en](API-UO-Forget-en) · [uk](API-UO-Forget-uk) · [de](API-UO-Forget-de) · [fr](API-UO-Forget-fr) · [it](API-UO-Forget-it) · [es](API-UO-Forget-es) · [zh-tw](API-UO-Forget-zh-tw) · [ja](API-UO-Forget-ja) · [ko](API-UO-Forget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
