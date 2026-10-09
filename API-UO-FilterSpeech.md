# UO.FilterSpeech

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Включает или выключает клиентский фильтр речи.

## Точный синтаксис

```text
UO.FilterSpeech() -> Unit
UO.FilterSpeech(enabled:Any) -> Unit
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

Включает или выключает клиентский фильтр речи. В этой стадии вызываются `SetSpeechFilter`. Читается или изменяется состояние `SpeechFilter`. Записывает нормализованный флаг в runtime state и передаёт его менеджеру. Фильтр влияет на обработку клиентом; серверные события и остальные настройки журнала остаются отдельными.

```csharp
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SetSpeechFilter

Метод `SetSpeechFilter` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `SetSpeechFilter`.

```csharp
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetSpeechFilter`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Включить без аргумента

```vb
# Включить без аргумента
#
# Включает или выключает клиентский фильтр речи.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Нулевое число аргументов означает включение, а не чтение.

    # Нулевое число аргументов означает включение, а не чтение.
    UO.FilterSpeech()
END SUB
```

**Разбор параметров и выполнения:**

- Нулевое число аргументов означает включение, а не чтение.

### Выключить

```vb
# Выключить
#
# Включает или выключает клиентский фильтр речи.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Явный 0 выключает клиентский фильтр.

    # Явный 0 выключает клиентский фильтр.
    UO.FilterSpeech(0)
END SUB
```

**Разбор параметров и выполнения:**

- Явный 0 выключает клиентский фильтр.

### Включить и затем выключить

```vb
# Включить и затем выключить
#
# Включает или выключает клиентский фильтр речи.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Фильтр включается и явно возвращается в выключенное состояние.

    # Фильтр включается и явно возвращается в выключенное состояние.
    UO.FilterSpeech(1)
    UO.FilterSpeech(0)
END SUB
```

**Разбор параметров и выполнения:**

- Фильтр включается и явно возвращается в выключенное состояние.

---

[ru](API-UO-FilterSpeech) · [en](API-UO-FilterSpeech-en) · [uk](API-UO-FilterSpeech-uk) · [de](API-UO-FilterSpeech-de) · [fr](API-UO-FilterSpeech-fr) · [it](API-UO-FilterSpeech-it) · [es](API-UO-FilterSpeech-es) · [zh-tw](API-UO-FilterSpeech-zh-tw) · [ja](API-UO-FilterSpeech-ja) · [ko](API-UO-FilterSpeech-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
