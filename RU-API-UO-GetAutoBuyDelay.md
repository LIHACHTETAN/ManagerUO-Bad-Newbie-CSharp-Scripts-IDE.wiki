[Українська](API-UO-GetAutoBuyDelay) · [Русский](RU-API-UO-GetAutoBuyDelay) · [English](EN-API-UO-GetAutoBuyDelay) · [Deutsch](DE-API-UO-GetAutoBuyDelay) · [Français](FR-API-UO-GetAutoBuyDelay) · [Italiano](IT-API-UO-GetAutoBuyDelay) · [Español](ES-API-UO-GetAutoBuyDelay) · [繁體中文](ZH-TW-API-UO-GetAutoBuyDelay) · [日本語](JA-API-UO-GetAutoBuyDelay) · [한국어](KO-API-UO-GetAutoBuyDelay)

# UO.GetAutoBuyDelay

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GetAutoBuyDelay();
```

Читает текущую задержку автоматической покупки из профиля клиента.

## Параметры

Параметров нет.

## Возвращает

int — текущая задержка в миллисекундах. Значения, записанные setter, ограничены 0…65535. 0 означает отсутствие дополнительной задержки; это не ошибка. При отсутствии загруженного профиля возвращается 3. Чтение не возвращает количество товаров и не подтверждает сделку.

## Поведение

- Настройка общая для текущего профиля: изменения в другом скрипте или UI видны при следующем чтении. Ноль — действующая настройка, не признак отсутствия данных и не повод возвращать старый кэш скрипта.
- Значение по умолчанию — 3 мс. После отправки автоматической операции менеджер задаёт время следующей разрешённой операции. Списки вендора, пришедшие раньше, не обрабатываются этим проходом; getter не запускает ожидание и сам не отправляет покупку/продажу.
- Это не задержка MassMove, Drag/Drop или ручной торговли. Новое значение применяется при планировании следующей задержки; уже назначенный момент не пересчитывается.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Вывести действующую задержку — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. delay — время в миллисекундах.
- Значение отражает профиль на момент вызова. Сохранённая var позже сама не обновится.

```csharp
var delay = UO.GetAutoBuyDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

### 2. Изменить настройку и прочитать ограниченное значение — функция сценария

**Параметры и ход выполнения:**

- setter получает 70000 мс; допустимый максимум — 65535. Пример изменяет настройку профиля.
- actual должен содержать 65535 при загруженном профиле. Getter возвращает фактическое ограниченное значение, а не исходный аргумент 70000.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoBuyDelay(70000);
    var actual = UO.GetAutoBuyDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

### 3. Различить нулевую и ненулевую задержку — класс сценария

**Параметры и ход выполнения:**

- Ноль проверяется явно. Этот пример не меняет профиль.
- Нулевая задержка не означает, что операция была выполнена. Для результата сделки проверяйте игровые объекты.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var current = UO.GetAutoBuyDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
