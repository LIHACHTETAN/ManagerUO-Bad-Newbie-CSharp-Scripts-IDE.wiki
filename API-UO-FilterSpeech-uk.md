# UO.FilterSpeech

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Вмикає або вимикає клієнтський мовний фільтр.

## Точний синтаксис

```text
UO.FilterSpeech() -> Unit
UO.FilterSpeech(enabled:Any) -> Unit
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

Вмикає або вимикає клієнтський мовний фільтр. У цій стадії викликаються `SetSpeechFilter`. Читається чи змінюється стан `SpeechFilter`. Записує нормалізований прапор у runtime state та передає його менеджеру. Фільтр впливає обробку клієнтом; серверні події та інші налаштування журналу залишаються окремими.

```csharp
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. SetSpeechFilter

Метод `SetSpeechFilter` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `SetSpeechFilter`.

```csharp
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetSpeechFilter`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Увімкнути без аргументу

```vb
# Увімкнути без аргументу
#
# Вмикає або вимикає клієнтський мовний фільтр.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Нульова кількість аргументів означає включення, а чи не читання.

    # Нульова кількість аргументів означає включення, а чи не читання.
    UO.FilterSpeech()
END SUB
```

**Пояснення параметрів і виконання:**

- Нульова кількість аргументів означає включення, а чи не читання.

### Вимкнути

```vb
# Вимкнути
#
# Вмикає або вимикає клієнтський мовний фільтр.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Явний 0 вимикає клієнтський фільтр.

    # Явний 0 вимикає клієнтський фільтр.
    UO.FilterSpeech(0)
END SUB
```

**Пояснення параметрів і виконання:**

- Явний 0 вимикає клієнтський фільтр.

### Увімкнути і потім вимкнути

```vb
# Увімкнути і потім вимкнути
#
# Вмикає або вимикає клієнтський мовний фільтр.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Фільтр вмикається і явно повертається у вимкнений стан.

    # Фільтр вмикається і явно повертається у вимкнений стан.
    UO.FilterSpeech(1)
    UO.FilterSpeech(0)
END SUB
```

**Пояснення параметрів і виконання:**

- Фільтр вмикається і явно повертається у вимкнений стан.

---

[ru](API-UO-FilterSpeech) · [en](API-UO-FilterSpeech-en) · [uk](API-UO-FilterSpeech-uk) · [de](API-UO-FilterSpeech-de) · [fr](API-UO-FilterSpeech-fr) · [it](API-UO-FilterSpeech-it) · [es](API-UO-FilterSpeech-es) · [zh-tw](API-UO-FilterSpeech-zh-tw) · [ja](API-UO-FilterSpeech-ja) · [ko](API-UO-FilterSpeech-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
