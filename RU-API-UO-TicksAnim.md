[Українська](API-UO-TicksAnim) · [Русский](RU-API-UO-TicksAnim) · [English](EN-API-UO-TicksAnim) · [Deutsch](DE-API-UO-TicksAnim) · [Français](FR-API-UO-TicksAnim) · [Italiano](IT-API-UO-TicksAnim) · [Español](ES-API-UO-TicksAnim) · [繁體中文](ZH-TW-API-UO-TicksAnim) · [日本語](JA-API-UO-TicksAnim) · [한국어](KO-API-UO-TicksAnim)

# UO.TicksAnim

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.TicksAnim();
```

Читает сохранённую отметку TicksAnim.

## Параметры

Параметров нет.

## Возвращает

int — отметка UO.Timer в десятых долях секунды от старта runtime. 0 — отметка ещё не установлена либо событие было в первую десятую секунды; это не миллисекунды и не календарное время.

## Поведение

- Возвращает поле ticksAnim. Его обновляет Morph либо ненулевой результат Move; это не автоматическое наблюдение всех ручных/серверных действий. Сама команда отметку не меняет.
- UO.Timer() - отметка вычисляет возраст в десятых секунды. Между разными runtime отметки не сравниваются.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает сохранённую отметку TicksAnim.

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Возвращает поле ticksAnim. Его обновляет Morph либо ненулевой результат Move; это не автоматическое наблюдение всех ручных/серверных действий. Сама команда отметку не меняет.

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

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- UO.Timer() - отметка вычисляет возраст в десятых секунды. Между разными runtime отметки не сравниваются.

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
## Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

### `UO.TicksAnim()` — `UO.TicksAnim()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksAnim`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoticksanim).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int TicksAnim() => ticksAnim;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
