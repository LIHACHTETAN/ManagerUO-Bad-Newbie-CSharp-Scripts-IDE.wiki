[Українська](API-UO-Mount) · [Русский](RU-API-UO-Mount) · [English](EN-API-UO-Mount) · [Deutsch](DE-API-UO-Mount) · [Français](FR-API-UO-Mount) · [Italiano](IT-API-UO-Mount) · [Español](ES-API-UO-Mount) · [繁體中文](ZH-TW-API-UO-Mount) · [日本語](JA-API-UO-Mount) · [한국어](KO-API-UO-Mount)

# UO.Mount

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

Запрашивает посадку на выбранное верховое животное/предмет.

## Параметры

- `mount` — Необязательный serial цели. Без аргумента берётся LastTarget. Это ID, не graphic/type. Живой mobile должен быть загружен и находиться не дальше одной клетки; предмет должен находиться в инвентаре персонажа (например, ethereal mount). Произвольный предмет в инвентаре не становится ездовым: решает сервер.

## Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой, не сравнивайте результат с 1/true. Проверяйте слой 25 после ответа сервера.

## Поведение

- Команда отправляет запрос использования объекта протокола UO (0x06), без эмуляции мыши. Она обходит общий обработчик double-click интерфейса: в war mode запрос не заменяется атакой.
- Состояние верхового животного читается из слоя 25. Оно меняется после данных сервера; возврат из команды не подтверждает завершение посадки/спешивания.
- Повторные mount/dismount запросы временно объединяются: до изменения слоя, смены персонажа или истечения 5 секунд новый запрос не отправляется. Это защищает от дублирования между скриптами.
- При отсутствии персонажа, вне игры или для мёртвого персонажа запрос не отправляется. Окончательные правила владения, доступности и посадки определяет сервер.
- Если персонаж уже верхом, цель равна 0/self, уничтожена, мертва или недоступна по указанным условиям, запрос не отправляется. Предмет на земле отвергается.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Посадка на lasttarget без параметров — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет: используется LastTarget. Print не подтверждает согласие сервера.

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Передать явный ID и проверить слой — функция сценария

**Параметры и ход выполнения:**

- mount=target, номер 25 относится к слою собственного персонажа. Если уже верхом, новый запрос не требуется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- target — ID цели. Один запрос, затем до 20 ожиданий по 50 мс. true/false возвращает наш helper, сама UO.Mount возвращает Unit.
- false означает, что слой не появился за этот срок; запоздалый ответ сервера всё ещё возможен.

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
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
