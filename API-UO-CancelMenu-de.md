# UO.CancelMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt alle registrierten automatischen hooks alten Client-Server-Menüs.

## Genaue Syntax

```text
UO.CancelMenu() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Ruft den ClearMenuHooks-Manager an. Entfernt einmalige und dauerhafte Auswahlregeln, einschließlich AutoMenu und WaitMenu. Dieser Befehl schließt bereits geöffnete Menüs nicht; Hierzu wird CloseMenu verwendet.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Entfernt alle registrierten automatischen hooks alten Client-Server-Menüs. Zu diesem Zeitpunkt werden `ClearMenuHooks` aufgerufen. Ruft den ClearMenuHooks-Manager an. Entfernt einmalige und dauerhafte Auswahlregeln, einschließlich AutoMenu und WaitMenu. Dieser Befehl schließt bereits geöffnete Menüs nicht; Hierfür wird CloseMenu verwendet.

```csharp
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. ClearMenuHooks

Die `ClearMenuHooks`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ClearMenuHooks`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Entfernen Sie alle hooks

```vb
# Entfernen Sie alle hooks
#
# Entfernt alle registrierten automatischen hooks alten Client-Server-Menüs.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Löschung gilt für die gesamte Mandantengruppe menu hooks.

    # Die Löschung gilt für die gesamte Mandantengruppe menu hooks.
    UO.CancelMenu()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Löschung gilt für die gesamte Mandantengruppe menu hooks.

### Aktion einschränken AutoMenu

```vb
# Aktion einschränken AutoMenu
#
# Entfernt alle registrierten automatischen hooks alten Client-Server-Menüs.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Hook wird sofort gelöscht; Zukünftig passende Menüs werden nicht mehr automatisch ausgewählt.

    # Hook wird sofort gelöscht; Zukünftig passende Menüs werden nicht mehr automatisch ausgewählt.
    UO.AutoMenu('Choose material', 'Iron')
    UO.CancelMenu()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Hook wird sofort gelöscht; Zukünftig passende Menüs werden nicht mehr automatisch ausgewählt.

### Stoppen Sie die automatische Auswahl und schließen Sie das Menü

```vb
# Stoppen Sie die automatische Auswahl und schließen Sie das Menü
#
# Entfernt alle registrierten automatischen hooks alten Client-Server-Menüs.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der erste Befehl entfernt hooks; Der zweite bricht separat geöffnete alte Menüs ab.

    # Der erste Befehl entfernt hooks; Der zweite bricht separat geöffnete alte Menüs ab.
    UO.CancelMenu()
    UO.CloseMenu()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der erste Befehl entfernt hooks; Der zweite bricht separat geöffnete alte Menüs ab.

---

[ru](API-UO-CancelMenu) · [en](API-UO-CancelMenu-en) · [uk](API-UO-CancelMenu-uk) · [de](API-UO-CancelMenu-de) · [fr](API-UO-CancelMenu-fr) · [it](API-UO-CancelMenu-it) · [es](API-UO-CancelMenu-es) · [zh-tw](API-UO-CancelMenu-zh-tw) · [ja](API-UO-CancelMenu-ja) · [ko](API-UO-CancelMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
