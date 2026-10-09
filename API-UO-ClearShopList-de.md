# UO.ClearShopList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils.

## Genaue Syntax

```text
UO.ClearShopList() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Löscht BackNewbieAutoBuyRules und BackNewbieAutoSellRules, deaktiviert allgemeines AutoBuy/AutoSell, aktualisiert OptionsGump und speichert das Profil. Die Liste der Beute ändert sich nicht; Das Fehlen eines Profils führt zu einer leeren Aktion.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils. Zu diesem Zeitpunkt werden `ClearAutoShopRules` aufgerufen. Löscht BackNewbieAutoBuyRules und BackNewbieAutoSellRules, deaktiviert allgemeines AutoBuy/AutoSell, aktualisiert OptionsGump und speichert das Profil. Die Liste der Beute ändert sich nicht; Das Fehlen eines Profils führt zu einer leeren Aktion.

```csharp
case "clearshoplist":
                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ClearAutoShopRules

Die `ClearAutoShopRules`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ClearAutoShopRules() => Invoke(() =>
        {
            Profile profile = ProfileManager.CurrentProfile;
            if (profile == null) return;
            profile.BackNewbieAutoBuyRules.Clear();
            profile.BackNewbieAutoSellRules.Clear();
            profile.BackNewbieAutoBuyEnabled = false;
            profile.BackNewbieAutoSellEnabled = false;
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoBuy, false);
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoSell, false);
            ProfileManager.SaveCurrentProfile();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ClearAutoShopRules`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Klarer Zustand

```vb
# Klarer Zustand
#
# Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils.

    # Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils.
    UO.ClearShopList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils.

### Nach der Einrichtung löschen

```vb
# Nach der Einrichtung löschen
#
# Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Entfernen Sie die Regel für den Kauf von Bandagen zusammen mit den übrigen Handelsregeln.

    # Entfernen Sie die Regel für den Kauf von Bandagen zusammen mit den übrigen Handelsregeln.
    UO.AutoBuy(0x0E21,-1,10)
    UO.ClearShopList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Entfernen Sie die Regel für den Kauf von Bandagen zusammen mit den übrigen Handelsregeln.

### Nachreinigung

```vb
# Nachreinigung
#
# Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.
    UO.ClearShopList()
    UO.ClearShopList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-ClearShopList) · [en](API-UO-ClearShopList-en) · [uk](API-UO-ClearShopList-uk) · [de](API-UO-ClearShopList-de) · [fr](API-UO-ClearShopList-fr) · [it](API-UO-ClearShopList-it) · [es](API-UO-ClearShopList-es) · [zh-tw](API-UO-ClearShopList-zh-tw) · [ja](API-UO-ClearShopList-ja) · [ko](API-UO-ClearShopList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
