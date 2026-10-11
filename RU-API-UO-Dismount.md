[Українська](API-UO-Dismount) · [Русский](RU-API-UO-Dismount) · [English](EN-API-UO-Dismount) · [Deutsch](DE-API-UO-Dismount) · [Français](FR-API-UO-Dismount) · [Italiano](IT-API-UO-Dismount) · [Español](ES-API-UO-Dismount) · [繁體中文](ZH-TW-API-UO-Dismount) · [日本語](JA-API-UO-Dismount) · [한국어](KO-API-UO-Dismount)

# UO.Dismount

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Dismount();
```

Запрашивает спешивание, если персонаж сейчас верхом.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой, не сравнивайте результат с 1/true. Проверяйте слой 25 после ответа сервера.

## Поведение

- Команда отправляет запрос использования объекта протокола UO (0x06), без эмуляции мыши. Она обходит общий обработчик double-click интерфейса: в war mode запрос не заменяется атакой.
- Состояние верхового животного читается из слоя 25. Оно меняется после данных сервера; возврат из команды не подтверждает завершение посадки/спешивания.
- Повторные mount/dismount запросы временно объединяются: до изменения слоя, смены персонажа или истечения 5 секунд новый запрос не отправляется. Это защищает от дублирования между скриптами.
- При отсутствии персонажа, вне игры или для мёртвого персонажа запрос не отправляется. Окончательные правила владения, доступности и посадки определяет сервер.
- Если слой 25 пуст, запроса нет и paperdoll не открывается. Служебный boat item с graphic 0x3E96 не считается обычным верховым животным для этой команды.
- UO.Exec("dismount") вызывает тот же обработчик и использует ту же защиту от повторных запросов. В строке dismount нельзя передавать параметры: лишний аргумент вызывает ошибку и не отправляет запрос.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Запросить спешивание — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет. Возвращаемого значения тоже нет.

```csharp
UO.Dismount();
```

### 2. Проверить наличие верхового предмета до запроса — функция сценария

**Параметры и ход выполнения:**

- ridden — ID предмета слоя, не цель для повторного вызова Mount. Dismount принимает ноль аргументов.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ridden = UO.ObjAtLayer(25);
    if (Truth(ridden == 0))
    {
        UO.Print("No loaded mount layer");
        return null;
    }

    UO.Print("Mounted item ID: " + Convert.ToString(ridden));
    UO.Dismount();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная функция ожидания пустого слоя — класс сценария

**Параметры и ход выполнения:**

- Helper возвращает true, если слой уже пуст или стал пустым в пределах ожидания. Он посылает не более одного запроса.
- Это проверка клиентского состояния после ответа сервера, а не возвращаемое значение UO.Dismount.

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
        var dismounted = await TryDismount();
        UO.Print("Mount layer empty: " + Convert.ToString(dismounted));
        return null;
    }

    async Task<dynamic> TryDismount()
    {
        if (Truth(UO.ObjAtLayer(25) == 0))
        {
            return true;
        }

        UO.Dismount();
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) == 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
