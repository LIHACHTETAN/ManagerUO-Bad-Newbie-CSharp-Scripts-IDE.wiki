[Українська](API-UO-Terminate) · [Русский](RU-API-UO-Terminate) · [English](EN-API-UO-Terminate) · [Deutsch](DE-API-UO-Terminate) · [Français](FR-API-UO-Terminate) · [Italiano](IT-API-UO-Terminate) · [Español](ES-API-UO-Terminate) · [繁體中文](ZH-TW-API-UO-Terminate) · [日本語](JA-API-UO-Terminate) · [한국어](KO-API-UO-Terminate)

# UO.Terminate

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Terminate();
void UO.Terminate(object? arg0);
```

## Параметри

- `subrutineName` — Необов'язковий рядок: ім'я запущеної процедури, наприклад Harvest; або точний ключ із каталогу, наприклад harvest.csx::Main. Реєстр не важливий. "all" означає зупинку всіх і рівнозначний UO.TerminateAll(). Порожній рядок, як і відсутність аргументу, обирає останню запущену процедуру. Невідоме непусте ім'я нічого не зупиняє.

## Повернене значення

void: команда не повертає число та не очікує завершення робочого потоку. Вона негайно вимагає скасування. Виконання припиняється на найближчій перевірці скасування; паузи, точки зупинки та вбудовані очікування перериваються. Серверні дії, які вже відправлені до скасування, не відкочуються.

## Поведінка

- UO.Terminate() вибирає процедуру по порядку запуску, а не по імені, рядку редактора, часу останньої дії або порядку відображення. Поставлена ​​на паузу процедура також вважається запущеною.
- Очищається локальний приціл, що належить цьому запуску, і скасовується автоматичний маршрут, що залишився. Скасування руху виконується на ігровому потоці; якщо маршрут вже замінено іншим запуском або користувачем, колишній власник його не зупиняє. Надіслані серверу кроки не відгукуються.
- Команда залишається доступною при увімкненому налаштуванні одного одночасного запуску. Скасована процедура звільняє місце лише після очищення свого робочого потоку; раніше новий запуск пропускається.
- При зупинці на ім'я також скасовуються відповідні відкладені запуски. Завершені процедури не змінюються. Про відсутність відповідного запуску клієнт повідомляє статус. Виклик стороннього нативного плагіна, який не підтримує скасування, не можна безпечно перервати примусовим знищенням потоку.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Зупинити харвест на ім'я, залишивши решту процедур — прямий скрипт

**Параметри та порядок виконання:**

- Єдиний параметр subrutineName набуває значення procedureName, тобто рядок Harvest.
- Усі одночасно запущені процедури з ім'ям Harvest отримують скасування, у тому числі з різних файлів. Процедура з іншим ім'ям, наприклад, Heal, продовжує роботу.
- Print повідомляє про надсилання запиту скасування, а не підтверджує завершення всіх потоків. Цей службовий метод повинен мати можливість запуститись; при включеній забороні паралельних процедур використовуйте ту ж UO.Terminate("Harvest") безпосередньо в командному макросі.

```csharp
var procedureName = "Harvest";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for Harvest");
```

### 2. Вибрати Main тільки з певного файлу – функція сценарію

**Параметри та порядок виконання:**

- Параметр subrutineName отримує повний ключ harvest.csx::Main: ім'я файлу щодо Autoload, дві двокрапки та ім'я процедури.
- Замініть зразковий ключ точним ключем вашої процедури. Для другого однойменного оголошення каталог може містити суфікс #2.
- Такий ключ не збігається з heal.csx::Main: інший файл залишається запущеним. Якщо ключ не знайдено, випадкова процедура не вибирається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

### 3. Сумісна консольна форма через Exec – клас сценарію

**Параметри та порядок виконання:**

- UO.Exec отримує один рядковий параметр command. Усередині рядка terminate – команда, а Harvest – її єдиний аргумент з ім'ям процедури.
- Це той же запит зупинки, що UO.Terminate("Harvest"). В ігровому чаті зі стандартним префіксом використовується terminate Harvest.
- Не додавайте ім'я файлу замість імені процедури без роздільника ::; для точного вибору використовуйте форму попереднього прикладу.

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
        var command = "terminate Harvest";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

### 4. Зупинити останній запуск за низького здоров'я — прямий скрипт

**Параметри та порядок виконання:**

- Форма без аргументів вибирає останній запущений скрипт, включаючи поставлений паузу. Це політика прикладу, а чи не обов'язкова реакція низьке здоров'я; повідомлення виводиться до запиту скасування.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```
