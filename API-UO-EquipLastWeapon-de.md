# UO.EquipLastWeapon

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert die Neuausrüstung der zuletzt gespeicherten Gegenstände für die rechte und linke Hand an.

## Genaue Syntax

```text
UO.EquipLastWeapon() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Bridge speichert _lastRightHand und _lastLeftHand. Ein rechter serial ungleich Null wird an Equip(OneHanded) übertragen, ein linker ungleich Null wird an Equip(TwoHanded) übertragen. Leere Einträge werden übersprungen. Dabei handelt es sich um zwei mögliche Anfragen, nicht um eine atomar bestätigte Wiederherstellung durch den Server.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Fordert die Neuausrüstung der zuletzt gespeicherten Gegenstände für die rechte und linke Hand an. Zu diesem Zeitpunkt werden `EquipLastWeapon` aufgerufen. Bridge speichert _lastRightHand und _lastLeftHand. Ein rechter serial ungleich Null wird an Equip(OneHanded) übertragen, ein linker ungleich Null wird an Equip(TwoHanded) übertragen. Leere Einträge werden übersprungen. Dabei handelt es sich um zwei mögliche Anfragen, nicht um eine atomar bestätigte Wiederherstellung durch den Server.

```csharp
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. EquipLastWeapon

Die `EquipLastWeapon`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void EquipLastWeapon()
        {
            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);
            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `EquipLastWeapon`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Waffe wiederherstellen

```vb
# Waffe wiederherstellen
#
# Fordert die Neuausrüstung der zuletzt gespeicherten Gegenstände für die rechte und linke Hand
# an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Es werden nur gespeicherte bridge serial-Zeiger verwendet.

    # Es werden nur gespeicherte bridge serial-Zeiger verwendet.
    UO.EquipLastWeapon()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es werden nur gespeicherte bridge serial-Zeiger verwendet.

### Wenn es einen Zusammenhang gibt

```vb
# Wenn es einen Zusammenhang gibt
#
# Fordert die Neuausrüstung der zuletzt gespeicherten Gegenstände für die rechte und linke Hand
# an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Verbindungstests werden durchgeführt, bevor Anfragen gesendet werden.

    # Verbindungstests werden durchgeführt, bevor Anfragen gesendet werden.
    IF UO.Connected THEN
        UO.EquipLastWeapon()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Verbindungstests werden durchgeführt, bevor Anfragen gesendet werden.

### Wiederherstellungsverfahren

```vb
# Wiederherstellungsverfahren
#
# Fordert die Neuausrüstung der zuletzt gespeicherten Gegenstände für die rechte und linke Hand
# an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB RestoreWeapons()
    # Gibt keine Ausrüstungsbestätigung zurück.
    UO.EquipLastWeapon()
END SUB

SUB Main()
    # Ein vollständig deklariertes helper führt dazu, dass ein Zeigersatz wiederhergestellt wird.

    RestoreWeapons()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein vollständig deklariertes helper führt dazu, dass ein Zeigersatz wiederhergestellt wird.

---

[ru](API-UO-EquipLastWeapon) · [en](API-UO-EquipLastWeapon-en) · [uk](API-UO-EquipLastWeapon-uk) · [de](API-UO-EquipLastWeapon-de) · [fr](API-UO-EquipLastWeapon-fr) · [it](API-UO-EquipLastWeapon-it) · [es](API-UO-EquipLastWeapon-es) · [zh-tw](API-UO-EquipLastWeapon-zh-tw) · [ja](API-UO-EquipLastWeapon-ja) · [ko](API-UO-EquipLastWeapon-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
