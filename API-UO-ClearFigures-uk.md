# UO.ClearFigures

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє всі користувача фігури картки та їх записи runtime.

## Точний синтаксис

```text
UO.ClearFigures() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Очищає WorldMapGump.ClearYokoMapFigures та state.MapFigures. Базова карта та UserStatics не змінюються.
- ClearYokoMapFigures очищає статичну колекцію WorldMapGump у процесі, потім команда очищає MapFigures свого runtime state. Ця область очищення визначається загальною клієнтською колекцією, а не тільки ім'ям скрипта, що викликає.
- Звичайні користувацькі позначки карти (userMarkers.usr) зберігаються.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє всі користувача фігури картки та їх записи runtime. У цій стадії викликаються `ClearMapFigures`. Читається чи змінюється стан `MapFigures`. Очищає WorldMapGump.ClearYokoMapFigures та state.MapFigures. Базова карта та UserStatics не змінюються. Звичайні користувацькі позначки карти (userMarkers.usr) зберігаються.

```csharp
case "clearfigures":
                    bridge.ClearMapFigures();
                    state.MapFigures.Clear();
                    return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ClearMapFigures

Метод `ClearMapFigures` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ClearMapFigures`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Очистити стан

```vb
# Очистити стан
#
# Видаляє всі користувача фігури картки та їх записи runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видаляє всі користувача фігури картки та їх записи runtime.

    # Видаляє всі користувача фігури картки та їх записи runtime.
    UO.ClearFigures()
END SUB
```

**Пояснення параметрів і виконання:**

- Видаляє всі користувача фігури картки та їх записи runtime.

### Очистити після налаштування

```vb
# Очистити після налаштування
#
# Видаляє всі користувача фігури картки та їх записи runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Створити локальну фігуру поточної карти, потім видалити всі фігури користувача.

    # Створити локальну фігуру поточної карти, потім видалити всі фігури користувача.
    DIM figure(9)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = figure[2] + 1
    figure[5] = figure[3] + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    VAR figureId = UO.AddFigure(figure)
    UO.ClearFigures()
END SUB
```

**Пояснення параметрів і виконання:**

- Створити локальну фігуру поточної карти, потім видалити всі фігури користувача.

### Повторне очищення

```vb
# Повторне очищення
#
# Видаляє всі користувача фігури картки та їх записи runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очистка порожнього набору допустима і не створює нового настроювання.

    # Очистка порожнього набору допустима і не створює нового настроювання.
    UO.ClearFigures()
    UO.ClearFigures()
END SUB
```

**Пояснення параметрів і виконання:**

- Очистка порожнього набору допустима і не створює нового настроювання.

---

[ru](API-UO-ClearFigures) · [en](API-UO-ClearFigures-en) · [uk](API-UO-ClearFigures-uk) · [de](API-UO-ClearFigures-de) · [fr](API-UO-ClearFigures-fr) · [it](API-UO-ClearFigures-it) · [es](API-UO-ClearFigures-es) · [zh-tw](API-UO-ClearFigures-zh-tw) · [ja](API-UO-ClearFigures-ja) · [ko](API-UO-ClearFigures-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
