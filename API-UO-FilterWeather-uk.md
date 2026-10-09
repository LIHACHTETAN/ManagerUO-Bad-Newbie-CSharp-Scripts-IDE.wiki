# UO.FilterWeather

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Вмикає або вимикає клієнтський погодний фільтр.

## Точний синтаксис

```text
UO.FilterWeather() -> Unit
UO.FilterWeather(enabled:Any) -> Unit
```

## Параметри

- `enabled` — Необов'язкове значення: без аргументу фільтр вмикається; 0 вимикає, ненульовий Integer включає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Записує нормалізований прапор у runtime state та передає його менеджеру. Фільтр впливає обробку клієнтом; серверні події та інші налаштування журналу залишаються окремими.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Вмикає або вимикає клієнтський погодний фільтр. У цій стадії викликаються `SetWeatherFilter`. Читається чи змінюється стан `WeatherFilter`. Записує нормалізований прапор у runtime state та передає його менеджеру. Фільтр впливає обробку клієнтом; серверні події та інші налаштування журналу залишаються окремими.

```csharp
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. SetWeatherFilter

Метод `SetWeatherFilter` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `SetWeatherFilter`.

```csharp
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetWeatherFilter`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Увімкнути без аргументу

```vb
# Увімкнути без аргументу
#
# Вмикає або вимикає клієнтський погодний фільтр.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Нульова кількість аргументів означає включення, а чи не читання.

    # Нульова кількість аргументів означає включення, а чи не читання.
    UO.FilterWeather()
END SUB
```

**Пояснення параметрів і виконання:**

- Нульова кількість аргументів означає включення, а чи не читання.

### Вимкнути

```vb
# Вимкнути
#
# Вмикає або вимикає клієнтський погодний фільтр.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Явний 0 вимикає клієнтський фільтр.

    # Явний 0 вимикає клієнтський фільтр.
    UO.FilterWeather(0)
END SUB
```

**Пояснення параметрів і виконання:**

- Явний 0 вимикає клієнтський фільтр.

### Увімкнути і потім вимкнути

```vb
# Увімкнути і потім вимкнути
#
# Вмикає або вимикає клієнтський погодний фільтр.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Фільтр вмикається і явно повертається у вимкнений стан.

    # Фільтр вмикається і явно повертається у вимкнений стан.
    UO.FilterWeather(1)
    UO.FilterWeather(0)
END SUB
```

**Пояснення параметрів і виконання:**

- Фільтр вмикається і явно повертається у вимкнений стан.

---

[ru](API-UO-FilterWeather) · [en](API-UO-FilterWeather-en) · [uk](API-UO-FilterWeather-uk) · [de](API-UO-FilterWeather-de) · [fr](API-UO-FilterWeather-fr) · [it](API-UO-FilterWeather-it) · [es](API-UO-FilterWeather-es) · [zh-tw](API-UO-FilterWeather-zh-tw) · [ja](API-UO-FilterWeather-ja) · [ko](API-UO-FilterWeather-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
