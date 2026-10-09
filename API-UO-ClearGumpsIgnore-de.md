# UO.ClearGumpsIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht beide Sätze ignorierter gump ID und gump serial runtime.

## Genaue Syntax

```text
UO.ClearGumpsIgnore() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Schließt die Fenster nicht. Nach dem Löschen kann GetGumpInfo erneut einen Snapshot des zuvor ignorierten gump zurückgeben.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Löscht beide Sätze ignorierter gump ID und gump serial runtime. Der Status von `IgnoredGumpIds`, `IgnoredGumpSerials` wird gelesen oder geändert. Schließt die Fenster nicht. Nach dem Löschen kann GetGumpInfo erneut einen Schnappschuss des zuvor ignorierten gump zurückgeben.

```csharp
case "cleargumpsignore":
                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Klarer Zustand

```vb
# Klarer Zustand
#
# Löscht beide Sätze ignorierter gump ID und gump serial runtime.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Löscht beide Sätze ignorierter gump ID und gump serial runtime.

    # Löscht beide Sätze ignorierter gump ID und gump serial runtime.
    UO.ClearGumpsIgnore()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Löscht beide Sätze ignorierter gump ID und gump serial runtime.

### Nach der Einrichtung löschen

```vb
# Nach der Einrichtung löschen
#
# Löscht beide Sätze ignorierter gump ID und gump serial runtime.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Entfernen Sie die hinzugefügte Ignorierregel.

    # Entfernen Sie die hinzugefügte Ignorierregel.
    UO.AddGumpIgnoreByID(0x1234)
    UO.ClearGumpsIgnore()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Entfernen Sie die hinzugefügte Ignorierregel.

### Nachreinigung

```vb
# Nachreinigung
#
# Löscht beide Sätze ignorierter gump ID und gump serial runtime.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.
    UO.ClearGumpsIgnore()
    UO.ClearGumpsIgnore()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

---

[ru](API-UO-ClearGumpsIgnore) · [en](API-UO-ClearGumpsIgnore-en) · [uk](API-UO-ClearGumpsIgnore-uk) · [de](API-UO-ClearGumpsIgnore-de) · [fr](API-UO-ClearGumpsIgnore-fr) · [it](API-UO-ClearGumpsIgnore-it) · [es](API-UO-ClearGumpsIgnore-es) · [zh-tw](API-UO-ClearGumpsIgnore-zh-tw) · [ja](API-UO-ClearGumpsIgnore-ja) · [ko](API-UO-ClearGumpsIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
