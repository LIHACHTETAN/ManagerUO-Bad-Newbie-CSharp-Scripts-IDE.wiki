[Українська](API-UO-Equipt-Integer) · [Русский](RU-API-UO-Equipt-Integer) · [English](EN-API-UO-Equipt-Integer) · [Deutsch](DE-API-UO-Equipt-Integer) · [Français](FR-API-UO-Equipt-Integer) · [Italiano](IT-API-UO-Equipt-Integer) · [Español](ES-API-UO-Equipt-Integer) · [繁體中文](ZH-TW-API-UO-Equipt-Integer) · [日本語](JA-API-UO-Equipt-Integer) · [한국어](KO-API-UO-Equipt-Integer)

# UO.Equipt

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.Equipt(object? arg0, object? arg1);
```

## Параметры

- `arg0` / layer — целый номер слоя экипировки. Правая рука — 1, левая — 2. Выбирайте реальный слот вещи.
- `arg1` / type — целый graphic предмета, например 0x0F51 для кинжала. Это не serial. Ищется любой hue в загруженном содержимом рюкзака и вложенных контейнеров.

## Возвращает

Эта C#-форма возвращает int: 1, если клиент принял запрос экипировки, иначе 0. Передавайте два целых числа (номер слоя и graphic); строковые значения выбирают другой контракт runtime и не подходят для этой формы. Вызов не ждёт подтверждения сервера. Для строкового имени слоя используйте [UO.EquipT](RU-API-UO-EquipT), которая возвращает void.

## Поведение

- Оба аргумента обязательны. Сначала FindType ищет вещь в рюкзаке, затем Equip проверяет её пригодность. Поиск обновляет общие результаты FindItem/FindCount/GetFoundItems. При нескольких совпадениях выбирается первая подходящая для поиска вещь; отдельного выбора по качеству, hue или имени нет.
- Клиент проверяет wearable-флаг, фактический слой вещи (1..29) и возможность поднять её. Предмет должен быть загружен. Сервер дополнительно решает, разрешено ли его надеть; принятый локальный запрос не доказывает успех.
- При отсутствии вещи форма null выводит сообщение No item found; числовая форма возвращает 0. При необходимости подобрать конкретную вещь по цвету/serial используйте отдельные FindType и Equip. [UO.Equip](RU-API-UO-Equip) принимает ID найденной вещи.
- В ожидании ответа не запускайте одновременно другой перенос предметов. Проверяйте изменение слоя, а не повторяйте действие бесконечно.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Запросить экипировку кинжала по graphic — прямой скрипт

**Параметры и ход выполнения:**

- Оба аргумента — целые числа: слой 1 и graphic кинжала. Значение 1 подтверждает принятие запроса клиентом, а не сервером.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

### 2. Проверить слот после запроса — функция сценария

**Параметры и ход выполнения:**

- Ожидание не заменяет проверку: читается фактическая вещь на слое. Скрипт не повторяет перенос бесконечно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

### 3. Надеть только при отсутствии нужного предмета — класс сценария

**Параметры и ход выполнения:**

- Сначала проверяется текущая экипировка; после одного запроса проверка ограничена двадцатью попытками.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```
