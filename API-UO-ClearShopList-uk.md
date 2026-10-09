# UO.ClearShopList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє правила автоматичної купівлі та продажу активного профілю.

## Точний синтаксис

```text
UO.ClearShopList() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Очищає BackNewbieAutoBuyRules та BackNewbieAutoSellRules, вимикає загальні AutoBuy/AutoSell, оновлює OptionsGump та зберігає профіль. Список місяця не змінюється; відсутність профілю дає пусту дію.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє правила автоматичної купівлі та продажу активного профілю. У цій стадії викликаються `ClearAutoShopRules`. Очищає BackNewbieAutoBuyRules та BackNewbieAutoSellRules, вимикає загальні AutoBuy/AutoSell, оновлює OptionsGump та зберігає профіль. Список місяця не змінюється; відсутність профілю дає пусту дію.

```csharp
case "clearshoplist":
                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ClearAutoShopRules

Метод `ClearAutoShopRules` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ClearAutoShopRules`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Очистити стан

```vb
# Очистити стан
#
# Видаляє правила автоматичної купівлі та продажу активного профілю.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видаляє правила автоматичної купівлі та продажу активного профілю.

    # Видаляє правила автоматичної купівлі та продажу активного профілю.
    UO.ClearShopList()
END SUB
```

**Пояснення параметрів і виконання:**

- Видаляє правила автоматичної купівлі та продажу активного профілю.

### Очистити після налаштування

```vb
# Очистити після налаштування
#
# Видаляє правила автоматичної купівлі та продажу активного профілю.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видалити правило купівлі бинтів разом із іншими правилами торгівлі.

    # Видалити правило купівлі бинтів разом із іншими правилами торгівлі.
    UO.AutoBuy(0x0E21,-1,10)
    UO.ClearShopList()
END SUB
```

**Пояснення параметрів і виконання:**

- Видалити правило купівлі бинтів разом із іншими правилами торгівлі.

### Повторне очищення

```vb
# Повторне очищення
#
# Видаляє правила автоматичної купівлі та продажу активного профілю.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очистка порожнього набору допустима і не створює нового настроювання.

    # Очистка порожнього набору допустима і не створює нового настроювання.
    UO.ClearShopList()
    UO.ClearShopList()
END SUB
```

**Пояснення параметрів і виконання:**

- Очистка порожнього набору допустима і не створює нового настроювання.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-ClearShopList) · [en](API-UO-ClearShopList-en) · [uk](API-UO-ClearShopList-uk) · [de](API-UO-ClearShopList-de) · [fr](API-UO-ClearShopList-fr) · [it](API-UO-ClearShopList-it) · [es](API-UO-ClearShopList-es) · [zh-tw](API-UO-ClearShopList-zh-tw) · [ja](API-UO-ClearShopList-ja) · [ko](API-UO-ClearShopList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
