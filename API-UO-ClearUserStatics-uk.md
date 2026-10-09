# UO.ClearUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє всі користувача static записи runtime і локальні статичні об'єкти менеджера.

## Точний синтаксис

```text
UO.ClearUserStatics() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- State.UserStatics та менеджерські об'єкти очищаються. Завантажені файли картки та реальні серверні предмети не видаляються.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє всі користувача static записи runtime і локальні статичні об'єкти менеджера. У цій стадії викликаються `ClearUserStatics`. Читається чи змінюється стан `UserStatics`. State.UserStatics та менеджерські об'єкти очищаються. Завантажені файли картки та реальні серверні предмети не видаляються.

```csharp
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ClearUserStatics

Метод `ClearUserStatics` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ClearUserStatics`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Очистити стан

```vb
# Очистити стан
#
# Видаляє всі користувача static записи runtime і локальні статичні об'єкти менеджера.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видаляє всі користувача static записи runtime і локальні статичні об'єкти менеджера.

    # Видаляє всі користувача static записи runtime і локальні статичні об'єкти менеджера.
    UO.ClearUserStatics()
END SUB
```

**Пояснення параметрів і виконання:**

- Видаляє всі користувача static записи runtime і локальні статичні об'єкти менеджера.

### Очистити після налаштування

```vb
# Очистити після налаштування
#
# Видаляє всі користувача static записи runtime і локальні статичні об'єкти менеджера.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Додати локальний статик на поточній клітці, потім видалити всі користувацькі статики.

    # Додати локальний статик на поточній клітці, потім видалити всі користувацькі статики.
    VAR localStatic = UO.AddUserStatic(0x0CCA,UO.GetX(),UO.GetY(),UO.GetZ(),0,UO.WorldNum())
    UO.ClearUserStatics()
END SUB
```

**Пояснення параметрів і виконання:**

- Додати локальний статик на поточній клітці, потім видалити всі користувацькі статики.

### Повторне очищення

```vb
# Повторне очищення
#
# Видаляє всі користувача static записи runtime і локальні статичні об'єкти менеджера.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очистка порожнього набору допустима і не створює нового настроювання.

    # Очистка порожнього набору допустима і не створює нового настроювання.
    UO.ClearUserStatics()
    UO.ClearUserStatics()
END SUB
```

**Пояснення параметрів і виконання:**

- Очистка порожнього набору допустима і не створює нового настроювання.

---

[ru](API-UO-ClearUserStatics) · [en](API-UO-ClearUserStatics-en) · [uk](API-UO-ClearUserStatics-uk) · [de](API-UO-ClearUserStatics-de) · [fr](API-UO-ClearUserStatics-fr) · [it](API-UO-ClearUserStatics-it) · [es](API-UO-ClearUserStatics-es) · [zh-tw](API-UO-ClearUserStatics-zh-tw) · [ja](API-UO-ClearUserStatics-ja) · [ko](API-UO-ClearUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
