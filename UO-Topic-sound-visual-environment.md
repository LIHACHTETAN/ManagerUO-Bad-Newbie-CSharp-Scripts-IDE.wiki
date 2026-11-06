[Українська](UO-Topic-sound-visual-environment) · [Русский](RU-UO-Topic-sound-visual-environment) · [English](EN-UO-Topic-sound-visual-environment) · [Deutsch](DE-UO-Topic-sound-visual-environment) · [Français](FR-UO-Topic-sound-visual-environment) · [Italiano](IT-UO-Topic-sound-visual-environment) · [Español](ES-UO-Topic-sound-visual-environment) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment) · [日本語](JA-UO-Topic-sound-visual-environment) · [한국어](KO-UO-Topic-sound-visual-environment)

# Звук, освітлення та погода

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Докладні сторінки команд: [UO.TicksAnim](API-UO-TicksAnim)

Звуки клієнта, відтворення звукових файлів, освітлення, сезон і погодні ефекти.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Звук | [UO.Sound](UO-Topic-sound-visual-environment#uosound) |
| Відтворення звукового файлу | [UO.PlayWav](UO-Topic-sound-visual-environment#uoplaywav-1) |
| Освітлення | [UO.Light](UO-Topic-sound-visual-environment#uolight-1) |
| Сезон | [UO.SetSeason](UO-Topic-sound-visual-environment#uosetseason) |
| Фільтр погоди | [UO.FilterWeather](UO-Topic-sound-visual-environment#uofilterweather) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Навколишнє середовище

[UO.Sound](UO-Topic-sound-visual-environment#uosound) · [UO.PlayWav](UO-Topic-sound-visual-environment#uoplaywav-1) · [UO.Alarm](UO-Topic-sound-visual-environment#uoalarm) · [UO.Light](UO-Topic-sound-visual-environment#uolight-1) · [UO.SetSeason](UO-Topic-sound-visual-environment#uosetseason) · [UO.FilterWeather](UO-Topic-sound-visual-environment#uofilterweather) · [UO.TicksAnim](UO-Topic-sound-visual-environment#uoticksanim)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.PlayWav

[Параметри, результат та всі сценарії](UO-Topic-sound-visual-environment#uoplaywav-1)

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### UO.Light

[Параметри, результат та всі сценарії](UO-Topic-sound-visual-environment#uolight-1)

```csharp
UO.Light();
```

## Повний опис команд

---

<a name="uo-alarm"></a>
## UO.Alarm

[Українська](UO-Topic-sound-visual-environment#uoalarm) · [Русский](RU-UO-Topic-sound-visual-environment#uoalarm) · [English](EN-UO-Topic-sound-visual-environment#uoalarm) · [Deutsch](DE-UO-Topic-sound-visual-environment#uoalarm) · [Français](FR-UO-Topic-sound-visual-environment#uoalarm) · [Italiano](IT-UO-Topic-sound-visual-environment#uoalarm) · [Español](ES-UO-Topic-sound-visual-environment#uoalarm) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uoalarm) · [日本語](JA-UO-Topic-sound-visual-environment#uoalarm) · [한국어](KO-UO-Topic-sound-visual-environment#uoalarm)

<a name="uo-alarm-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Alarm();
```

Друкує слово Alarm у локальний системний журнал ClassicUO. Використовуйте як замітку про умову в скрипті.

<a name="uo-alarm-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-alarm-повернене-значення"></a>
### Повернене значення

void - значення немає. Виконуйте окремим рядком. Це не bool та не підтвердження, що користувач побачив повідомлення.

<a name="uo-alarm-поведінка"></a>
### Поведінка

- Зареєстровано лише форму UO.Alarm() без параметрів. Для власного тексту використовуйте UO.Print(text).
- Команда не відтворює звук, не блимає значком і не активує вікно. Повідомлення залишається локальним: воно не надсилається до ігрового чату.

<a name="uo-alarm-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-alarm-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="uo-alarm-1-поставити-позначку-в-журналі--прямий-скрипт"></a>
#### 1. Поставити позначку в журналі – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає; у системному журналі з'являється слово Alarm.

```csharp
UO.Alarm();
```

<a name="uo-alarm-2-попередити-за-низького-здоровя--функція-сценарію"></a>
#### 2. Попередити за низького здоров'я — функція сценарію

**Параметри та порядок виконання:**

- Alarm не має параметра тексту. Life повертає число HP; Print додає зрозумілий опис причини.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-alarm-3-відзначити-результат-пошуку---клас-сценарію"></a>
#### 3. Відзначити результат пошуку - клас сценарію

**Параметри та порядок виконання:**

- 0x0EED - тип золота, - 1 - будь-який колір, backpack - рюкзак. Alarm викликається тільки за знайденому serial; не ставте такий виклик у цикл без затримки.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-alarm-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-alarm-uoalarm--uoalarm"></a>
#### `UO.Alarm()` — `UO.Alarm()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e93ee3951357252b).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-filterweather"></a>
## UO.FilterWeather

[Українська](UO-Topic-sound-visual-environment#uofilterweather) · [Русский](RU-UO-Topic-sound-visual-environment#uofilterweather) · [English](EN-UO-Topic-sound-visual-environment#uofilterweather) · [Deutsch](DE-UO-Topic-sound-visual-environment#uofilterweather) · [Français](FR-UO-Topic-sound-visual-environment#uofilterweather) · [Italiano](IT-UO-Topic-sound-visual-environment#uofilterweather) · [Español](ES-UO-Topic-sound-visual-environment#uofilterweather) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uofilterweather) · [日本語](JA-UO-Topic-sound-visual-environment#uofilterweather) · [한국어](KO-UO-Topic-sound-visual-environment#uofilterweather)

<a name="uo-filterweather-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? enabled);
```

Вмикає або вимикає клієнтський погодний фільтр.

<a name="uo-filterweather-параметри"></a>
### Параметри

- `enabled` — Необов'язкове значення: без аргументу фільтр вмикається; 0 вимикає, ненульове int включає.

<a name="uo-filterweather-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-filterweather-поведінка"></a>
### Поведінка

- Записує нормалізований прапор у runtime state та передає його менеджеру. Фільтр впливає обробку клієнтом; серверні події та інші налаштування журналу залишаються окремими.

<a name="uo-filterweather-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-filterweather-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="uo-filterweather-1-включити-без-аргументу--прямий-скрипт"></a>
#### 1. Включити без аргументу – прямий скрипт

**Параметри та порядок виконання:**

- Нульова кількість аргументів означає включення, а чи не читання.

```csharp
UO.FilterWeather();
```

<a name="uo-filterweather-2-вимкнути--функція-сценарію"></a>
#### 2. Вимкнути – функція сценарію

**Параметри та порядок виконання:**

- Явний 0 вимикає клієнтський фільтр.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="uo-filterweather-3-увімкнути-і-потім-вимкнути-клас-сценарію"></a>
#### 3. Увімкнути і потім вимкнути клас сценарію

**Параметри та порядок виконання:**

- Фільтр вмикається і явно повертається у вимкнений стан.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-filterweather-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-filterweather-uofilterweather--uofilterweather"></a>
#### `UO.FilterWeather()` — `UO.FilterWeather()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a name="uo-filterweather-uofilterweatherenabled--uofilterweatherany"></a>
#### `UO.FilterWeather(enabled)` — `UO.FilterWeather(Any)`

**Параметри:** `enabled` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-light"></a>
## UO.Light

[Українська](UO-Topic-sound-visual-environment#uolight-1) · [Русский](RU-UO-Topic-sound-visual-environment#uolight-1) · [English](EN-UO-Topic-sound-visual-environment#uolight-1) · [Deutsch](DE-UO-Topic-sound-visual-environment#uolight-1) · [Français](FR-UO-Topic-sound-visual-environment#uolight-1) · [Italiano](IT-UO-Topic-sound-visual-environment#uolight-1) · [Español](ES-UO-Topic-sound-visual-environment#uolight-1) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uolight-1) · [日本語](JA-UO-Topic-sound-visual-environment#uolight-1) · [한국어](KO-UO-Topic-sound-visual-environment#uolight-1)

<a name="uo-light-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Light();
void UO.Light(object? value);
```

Локально задає загальну освітленість клієнта.

<a name="uo-light-параметри"></a>
### Параметри

- `value` — Необов'язкове ціле: 0..30, обмежується до цього діапазону. Форма без аргументів використовує 0; це запис, не читання.

<a name="uo-light-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-light-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias передає Arg(0), де відсутній аргумент дорівнює 0. SetLight присвоює Light.Overall та Light.RealOverall обмежене значення byte.
- Не змінює освітленість в інших гравців і не вимагає її у сервера. Наступний серверний пакет освітлення може змінити значення.

<a name="uo-light-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-light-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="uo-light-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Локально задає загальну освітленість клієнта.

```csharp
UO.Light();
```

<a name="uo-light-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias передає Arg(0), де відсутній аргумент дорівнює 0. SetLight присвоює Light.Overall та Light.RealOverall обмежене значення byte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Light(15);
    return null;
}
```

<a name="uo-light-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не змінює освітленість в інших гравців і не вимагає її у сервера. Наступний серверний пакет освітлення може змінити значення.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-light-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-light-uolight--uolight"></a>
#### `UO.Light()` — `UO.Light()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a name="uo-light-uolightvalue--uolightany"></a>
#### `UO.Light(value)` — `UO.Light(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-playwav"></a>
## UO.PlayWav

[Українська](UO-Topic-sound-visual-environment#uoplaywav-1) · [Русский](RU-UO-Topic-sound-visual-environment#uoplaywav-1) · [English](EN-UO-Topic-sound-visual-environment#uoplaywav-1) · [Deutsch](DE-UO-Topic-sound-visual-environment#uoplaywav-1) · [Français](FR-UO-Topic-sound-visual-environment#uoplaywav-1) · [Italiano](IT-UO-Topic-sound-visual-environment#uoplaywav-1) · [Español](ES-UO-Topic-sound-visual-environment#uoplaywav-1) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uoplaywav-1) · [日本語](JA-UO-Topic-sound-visual-environment#uoplaywav-1) · [한국어](KO-UO-Topic-sound-visual-environment#uoplaywav-1)

<a name="uo-playwav-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PlayWav(object? file);
```

Відтворює локальний звуковий файл.

<a name="uo-playwav-параметри"></a>
### Параметри

- `file` - Шлях до аудіофайлу. Абсолютний шлях зберігається, відносний дозволяється від CUOEnviroment. ExecutablePath. Розширення саме не перевіряється: файл читає SoundEffect.FromStream.

<a name="uo-playwav-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 — sound.Play() прийнятий, 0 — немає файлу, відмова відтворення або спіймана помилка. Це не завершення відтворення.

<a name="uo-playwav-поведінка"></a>
### Поведінка

- Bridge відкриває файл для читання, декодує SoundEffect.FromStream, зберігає прийняті звуки в обмеженому списку _sounds і видаляє/Dispose старі при досягненні ліміту.
- У разі неіснуючого файлу/помилки виводиться повідомлення, результат 0. Команда не чекає на закінчення звучання і не передає файл серверу.

<a name="uo-playwav-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-playwav-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PlayWav("alert.wav");
UO.Print("PlayWav: " + Convert.ToString(result));
```

<a name="uo-playwav-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відтворює локальний звуковий файл.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

<a name="uo-playwav-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge відкриває файл для читання, декодує SoundEffect.FromStream, зберігає прийняті звуки в обмеженому списку _sounds і видаляє/Dispose старі при досягненні ліміту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

<a name="uo-playwav-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У разі неіснуючого файлу/помилки виводиться повідомлення, результат 0. Команда не чекає на закінчення звучання і не передає файл серверу.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-playwav-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-playwav-uoplaywavfile--uoplaywavany"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(Any)`

**Параметри:** `file` (Any/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8747d5e23e05a90a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "playwav": return new InjectionValue(bridge.PlayWav(Text(0)));
```

<a name="uo-playwav-uoplaywavfile--uoplaywavstring"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(String)`

**Параметри:** `file` (Any/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.PlayWav`](Runtime-Helpers-0#helper-0c56c2e0e2c64b21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(file)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file) => bridge.PlayWav(file);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setseason"></a>
## UO.SetSeason

[Українська](UO-Topic-sound-visual-environment#uosetseason) · [Русский](RU-UO-Topic-sound-visual-environment#uosetseason) · [English](EN-UO-Topic-sound-visual-environment#uosetseason) · [Deutsch](DE-UO-Topic-sound-visual-environment#uosetseason) · [Français](FR-UO-Topic-sound-visual-environment#uosetseason) · [Italiano](IT-UO-Topic-sound-visual-environment#uosetseason) · [Español](ES-UO-Topic-sound-visual-environment#uosetseason) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uosetseason) · [日本語](JA-UO-Topic-sound-visual-environment#uosetseason) · [한국어](KO-UO-Topic-sound-visual-environment#uosetseason)

<a name="uo-setseason-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetSeason(object? season);
```

Локально змінює сезон, що відображається.

<a name="uo-setseason-параметри"></a>
### Параметри

- `season` — int: 0..4; значення нижче 0/вище 4 обмежуються найближчим кордоном. Номер відповідає enum Season клієнта.

<a name="uo-setseason-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-setseason-поведінка"></a>
### Поведінка

- Bridge.SetSeason викликає _world.ChangeSeason((Season)clamp(season,0,4), -1). Це відображення світу клієнта, а не запит зміни серверної пори року.
- Дані сервера можуть пізніше змінити сезон знову. Команда не змінює карту, погоду сервера або календарну дату.

<a name="uo-setseason-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setseason-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetSeason");
UO.SetSeason(0);
```

<a name="uo-setseason-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Локально змінює сезон, що відображається.

```csharp
UO.SetSeason(0);
```

<a name="uo-setseason-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.SetSeason викликає _world.ChangeSeason((Season)clamp(season,0,4), -1). Це відображення світу клієнта, а не запит зміни серверної пори року.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSeason(4);
    return null;
}
```

<a name="uo-setseason-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Дані сервера можуть пізніше змінити сезон знову. Команда не змінює карту, погоду сервера або календарну дату.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setseason-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setseason-uosetseasonseason--uosetseasonany"></a>
#### `UO.SetSeason(season)` — `UO.SetSeason(Any)`

**Параметри:** `season` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-5#helper-58f150932377d959).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`](Runtime-Helpers-1#helper-1a8ab3f50f01fd2c): `bridge.SetSeason(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setseason": bridge.SetSeason(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sound"></a>
## UO.Sound

[Українська](UO-Topic-sound-visual-environment#uosound) · [Русский](RU-UO-Topic-sound-visual-environment#uosound) · [English](EN-UO-Topic-sound-visual-environment#uosound) · [Deutsch](DE-UO-Topic-sound-visual-environment#uosound) · [Français](FR-UO-Topic-sound-visual-environment#uosound) · [Italiano](IT-UO-Topic-sound-visual-environment#uosound) · [Español](ES-UO-Topic-sound-visual-environment#uosound) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uosound) · [日本語](JA-UO-Topic-sound-visual-environment#uosound) · [한국어](KO-UO-Topic-sound-visual-environment#uosound)

<a name="uo-sound-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Sound(object? soundId);
```

Відтворює звук по ID із ресурсів клієнта.

<a name="uo-sound-параметри"></a>
### Параметри

- `soundId` — int ID звуку ресурсів UO; не шлях до WAV та не duration.

<a name="uo-sound-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-sound-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає bridge.PlaySound, де RequireGameView("PlaySound").Audio.PlaySound(sound) виконується на ігровому потоці.
- Потрібне відчинене графічне вікно з audio. Помилка відсутності GUI може перервати виклик; результат відтворення ця void-команда не повертає. Для локального файлу використовуйте PlayWav.

<a name="uo-sound-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-sound-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Sound");
UO.Sound(0x0040);
```

<a name="uo-sound-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відтворює звук по ID із ресурсів клієнта.

```csharp
UO.Sound(0x0040);
```

<a name="uo-sound-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає bridge.PlaySound, де RequireGameView("PlaySound").Audio.PlaySound(sound) виконується на ігровому потоці.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

<a name="uo-sound-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібне відчинене графічне вікно з audio. Помилка відсутності GUI може перервати виклик; результат відтворення ця Unit-команда не повертає. Для локального файлу використовуйте PlayWav.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sound-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-sound-uosoundsoundid--uosoundany"></a>
#### `UO.Sound(soundId)` — `UO.Sound(Any)`

**Параметри:** `soundId` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-3#helper-37309b211b6d5c48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](Runtime-Helpers-A#helper-abbca7b8e344f051): `bridge.PlaySound(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "sound": bridge.PlaySound(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksanim"></a>
## UO.TicksAnim

[Українська](UO-Topic-sound-visual-environment#uoticksanim) · [Русский](RU-UO-Topic-sound-visual-environment#uoticksanim) · [English](EN-UO-Topic-sound-visual-environment#uoticksanim) · [Deutsch](DE-UO-Topic-sound-visual-environment#uoticksanim) · [Français](FR-UO-Topic-sound-visual-environment#uoticksanim) · [Italiano](IT-UO-Topic-sound-visual-environment#uoticksanim) · [Español](ES-UO-Topic-sound-visual-environment#uoticksanim) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uoticksanim) · [日本語](JA-UO-Topic-sound-visual-environment#uoticksanim) · [한국어](KO-UO-Topic-sound-visual-environment#uoticksanim)

<a name="uo-ticksanim-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.TicksAnim();
```

Читає збережену позначку TicksAnim.

<a name="uo-ticksanim-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-ticksanim-повернене-значення"></a>
### Повернене значення

int - позначка UO.Timer в десятих частках секунди від старту runtime. 0 - позначка ще не встановлена ​​або подія була в першу десяту секунди; це не мілісекунди та не календарний час.

<a name="uo-ticksanim-поведінка"></a>
### Поведінка

- Повертає поле ticksAnim. Його оновлює Morph або ненульовий результат Move; це не автоматичне відстеження всіх ручних/серверних дій. Сама команда позначку не змінює.
- UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.

<a name="uo-ticksanim-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-ticksanim-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

<a name="uo-ticksanim-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає збережену позначку TicksAnim.

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

<a name="uo-ticksanim-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Повертає поле ticksAnim. Його оновлює Morph або ненульовий результат Move; це не автоматичне відстеження всіх ручних/серверних дій. Сама команда позначку не змінює.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksAnim();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksanim-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.TicksAnim();
        UO.Wait(250);
        var after = UO.TicksAnim();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksanim-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-ticksanim-uoticksanim--uoticksanim"></a>
#### `UO.TicksAnim()` — `UO.TicksAnim()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksAnim`](Runtime-Helpers-9#helper-957d579448ef70b2).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TicksAnim() => ticksAnim;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
