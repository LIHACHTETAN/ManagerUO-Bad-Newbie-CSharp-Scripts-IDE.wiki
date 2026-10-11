[Українська](API-UO-ApiNameExists) · [Русский](RU-API-UO-ApiNameExists) · [English](EN-API-UO-ApiNameExists) · [Deutsch](DE-API-UO-ApiNameExists) · [Français](FR-API-UO-ApiNameExists) · [Italiano](IT-API-UO-ApiNameExists) · [Español](ES-API-UO-ApiNameExists) · [繁體中文](ZH-TW-API-UO-ApiNameExists) · [日本語](JA-API-UO-ApiNameExists) · [한국어](KO-API-UO-ApiNameExists)

# UO.ApiNameExists

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.ApiNameExists(object? arg0);
```

Перевіряє реєстрацію імені викликаної нативної функції.

## Параметри

- `name` — Обов'язкова string: точне зареєстроване ім'я, не відображення виклику. Регістр і прогалини з обох боків не важливі; UO. автоматично не додається. Порожнє чи невідоме ім'я дає 0. Процедури користувача не враховуються.

## Повернене значення

int 1, якщо реєстрація існує, інакше 0. Допустимі порівняння з true/false або 1/0. Результат не підтверджує існування ігрового об'єкта, успіху дії або дозвіл сервера.

## Поведінка

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. UO.ApiNameExists - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Перший приклад перевіряє ігрове ім'я з явним UO. та повертає 1. Точне ім'я, що перевіряється, і кількість аргументів, коли воно потрібно, видно у виклику.

```csharp
return UO.ApiNameExists("UO.GetType");
```

### 2. UO.ApiNameExists — 2 — функція сценарію

**Параметри та порядок виконання:**

- Другий приклад перевіряє C# або збережений селектор аргументу. Int(value) існує, Int() - ні; backpack є селектором. Скрипт повертає 1 або "1:0" згідно з показаними викликами.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

### 3. UO.ApiNameExists - 3 - клас сценарію

**Параметри та порядок виконання:**

- Третій приклад містить повну допоміжну функцію. Він порівнює віддалену коротку форму або арність, що не підтримується, з доступною формою. Параметри name, first, second та count передають імена/кількість без змін. Результат – 0 для перевірок дзвінка та "0:1" для перевірки значень.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) && UO.ApiNameExists(second);
    }
}
```
