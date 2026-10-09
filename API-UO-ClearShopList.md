# UO.ClearShopList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет правила автоматической покупки и продажи активного профиля.

## Точный синтаксис

```text
UO.ClearShopList() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Очищает BackNewbieAutoBuyRules и BackNewbieAutoSellRules, выключает общие AutoBuy/AutoSell, обновляет OptionsGump и сохраняет профиль. Список лута не меняется; отсутствие профиля даёт пустое действие.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Удаляет правила автоматической покупки и продажи активного профиля. В этой стадии вызываются `ClearAutoShopRules`. Очищает BackNewbieAutoBuyRules и BackNewbieAutoSellRules, выключает общие AutoBuy/AutoSell, обновляет OptionsGump и сохраняет профиль. Список лута не меняется; отсутствие профиля даёт пустое действие.

```csharp
case "clearshoplist":
                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClearAutoShopRules

Метод `ClearAutoShopRules` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClearAutoShopRules`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Очистить состояние

```vb
# Очистить состояние
#
# Удаляет правила автоматической покупки и продажи активного профиля.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удаляет правила автоматической покупки и продажи активного профиля.

    # Удаляет правила автоматической покупки и продажи активного профиля.
    UO.ClearShopList()
END SUB
```

**Разбор параметров и выполнения:**

- Удаляет правила автоматической покупки и продажи активного профиля.

### Очистить после настройки

```vb
# Очистить после настройки
#
# Удаляет правила автоматической покупки и продажи активного профиля.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удалить правило покупки бинтов вместе с остальными правилами торговли.

    # Удалить правило покупки бинтов вместе с остальными правилами торговли.
    UO.AutoBuy(0x0E21,-1,10)
    UO.ClearShopList()
END SUB
```

**Разбор параметров и выполнения:**

- Удалить правило покупки бинтов вместе с остальными правилами торговли.

### Повторная очистка

```vb
# Повторная очистка
#
# Удаляет правила автоматической покупки и продажи активного профиля.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очистка пустого набора допустима и не создаёт новую настройку.

    # Очистка пустого набора допустима и не создаёт новую настройку.
    UO.ClearShopList()
    UO.ClearShopList()
END SUB
```

**Разбор параметров и выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-ClearShopList) · [en](API-UO-ClearShopList-en) · [uk](API-UO-ClearShopList-uk) · [de](API-UO-ClearShopList-de) · [fr](API-UO-ClearShopList-fr) · [it](API-UO-ClearShopList-it) · [es](API-UO-ClearShopList-es) · [zh-tw](API-UO-ClearShopList-zh-tw) · [ja](API-UO-ClearShopList-ja) · [ko](API-UO-ClearShopList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
