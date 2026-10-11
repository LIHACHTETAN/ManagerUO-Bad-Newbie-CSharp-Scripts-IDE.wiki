[Українська](API-UO-Hide) · [Русский](RU-API-UO-Hide) · [English](EN-API-UO-Hide) · [Deutsch](DE-API-UO-Hide) · [Français](FR-API-UO-Hide) · [Italiano](IT-API-UO-Hide) · [Español](ES-API-UO-Hide) · [繁體中文](ZH-TW-API-UO-Hide) · [日本語](JA-API-UO-Hide) · [한국어](KO-API-UO-Hide)

# UO.Hide

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Hide();
void UO.Hide(object? arg0);
```

Убирает загруженный предмет или другого персонажа с экрана ClassicUO. Помогает убрать мешающий объект; работает с предметами внутри контейнеров и торговли, надетыми вещами на paperdoll и в его маленьких слотах экипировки.

## Параметры

- `serial` — Числовой serial или его hex/десятичная строка. Это не type. Для именованного объекта сначала получите числовую строку через GetSerial(name). Без аргумента появляется локальный прицел.

## Возвращает

void — возвращаемого значения нет. Результат нельзя присвоить как serial, graphic/type, количество или true/false. Информация выводится в интерфейс/журнал, а не возвращается скрипту.

## Поведение

- Hide() открывает локальный прицел и сразу возвращает управление скрипту. Щёлкните по вещи на paperdoll, предмету в открытом контейнере или объекту в мире. Escape отменяет выбор.
- Hide(serial) действует сразу на известный загруженный объект. Передавайте serial конкретной стопки/предмета, а не graphic/type. Выбранная стопка скрывается целиком независимо от Amount.
- Предмет остаётся в контейнере: количество, владелец, содержимое и серверное состояние не меняются. FindType/GetContent по-прежнему могут его найти. Скрытие не является фильтром поиска, переносом, удалением, навыком Hiding или серверной невидимостью.
- Обычный контейнер, торговое окно и сетка добычи не рисуют скрытый предмет и не принимают по нему клики/перетаскивание. Флаг сохраняется при перестройке и повторном открытии окна, пока используется тот же загруженный объект.
- Надетая вещь исчезает с paperdoll, из маленького слота и с изображения персонажа. Она остаётся надетой: слой, броня и состояние на сервере не меняются. Скрытая роба больше не перекрывает нижнюю одежду. Изображение персонажа в менеджере обновляется по тому же флагу; список настоящей экипировки остаётся доступным.
- Собственного персонажа, землю и статику Hide не скрывает. Несуществующий serial даёт сообщение. Если скрыть саму сумку, это не закрывает уже открытое окно её содержимого и не скрывает каждый вложенный предмет автоматически.
- Отдельной команды Unhide в текущем API нет. Скрытие принадлежит загруженному экземпляру объекта: его удаление из мира клиента и новая загрузка (например, при переподключении) сбрасывают флаг. Простое закрытие/открытие сундука не является гарантированным способом вернуть предмет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Скрыть предмет в открытом сундуке — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет. После щелчка исчезает только выбранный предмет; содержимое сундука на сервере не меняется.

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

### 2. Скрыть найденную стопку в рюкзаке — функция сценария

**Параметры и ход выполнения:**

- Hide получает ID результата поиска, не 0x0EED. При отсутствии результата вызов не выполняется. Unit от Hide нельзя сравнивать с true/false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Скрыть конкретный предмет из сохранённого объекта — класс сценария

**Параметры и ход выполнения:**

- Именованный объект сначала разрешается через GetSerial. Проверка Exists означает наличие в памяти, а не успешное скрытие или доступность для переноса.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Убрать робу с изображения, оставив её надетой — прямой скрипт

**Параметры и ход выполнения:**

- 22 — номер слоя, а не serial или type. Сначала ObjAtLayer получает serial, затем Hide скрывает изображение именно этой вещи. Снятие и передача предмета не выполняются; повторное открытие paperdoll не отменяет скрытие.

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
