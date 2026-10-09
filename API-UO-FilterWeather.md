# UO.FilterWeather

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Включает или выключает клиентский фильтр погоды.

## Точный синтаксис

```text
UO.FilterWeather() -> Unit
UO.FilterWeather(enabled:Any) -> Unit
```

## Параметры

- `enabled` — Необязательное значение: без аргумента фильтр включается; 0 выключает, ненулевое Integer включает.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Записывает нормализованный флаг в runtime state и передаёт его менеджеру. Фильтр влияет на обработку клиентом; серверные события и остальные настройки журнала остаются отдельными.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Включает или выключает клиентский фильтр погоды. В этой стадии вызываются `SetWeatherFilter`. Читается или изменяется состояние `WeatherFilter`. Записывает нормализованный флаг в runtime state и передаёт его менеджеру. Фильтр влияет на обработку клиентом; серверные события и остальные настройки журнала остаются отдельными.

```csharp
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SetWeatherFilter

Метод `SetWeatherFilter` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `SetWeatherFilter`.

```csharp
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetWeatherFilter`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Включить без аргумента

```vb
# Включить без аргумента
#
# Включает или выключает клиентский фильтр погоды.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Нулевое число аргументов означает включение, а не чтение.

    # Нулевое число аргументов означает включение, а не чтение.
    UO.FilterWeather()
END SUB
```

**Разбор параметров и выполнения:**

- Нулевое число аргументов означает включение, а не чтение.

### Выключить

```vb
# Выключить
#
# Включает или выключает клиентский фильтр погоды.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Явный 0 выключает клиентский фильтр.

    # Явный 0 выключает клиентский фильтр.
    UO.FilterWeather(0)
END SUB
```

**Разбор параметров и выполнения:**

- Явный 0 выключает клиентский фильтр.

### Включить и затем выключить

```vb
# Включить и затем выключить
#
# Включает или выключает клиентский фильтр погоды.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Фильтр включается и явно возвращается в выключенное состояние.

    # Фильтр включается и явно возвращается в выключенное состояние.
    UO.FilterWeather(1)
    UO.FilterWeather(0)
END SUB
```

**Разбор параметров и выполнения:**

- Фильтр включается и явно возвращается в выключенное состояние.

---

[ru](API-UO-FilterWeather) · [en](API-UO-FilterWeather-en) · [uk](API-UO-FilterWeather-uk) · [de](API-UO-FilterWeather-de) · [fr](API-UO-FilterWeather-fr) · [it](API-UO-FilterWeather-it) · [es](API-UO-FilterWeather-es) · [zh-tw](API-UO-FilterWeather-zh-tw) · [ja](API-UO-FilterWeather-ja) · [ko](API-UO-FilterWeather-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
