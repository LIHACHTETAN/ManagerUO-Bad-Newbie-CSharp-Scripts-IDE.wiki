[Українська](API-UO-Attack) · [Русский](RU-API-UO-Attack) · [English](EN-API-UO-Attack) · [Deutsch](DE-API-UO-Attack) · [Français](FR-API-UO-Attack) · [Italiano](IT-API-UO-Attack) · [Español](ES-API-UO-Attack) · [繁體中文](ZH-TW-API-UO-Attack) · [日本語](JA-API-UO-Attack) · [한국어](KO-API-UO-Attack)

# UO.Attack

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Attack(object? arg0);
```

Направляет запрос атаки на конкретный serial. Подходит, когда цель уже выбрана пользователем или найдена другой командой; самостоятельного поиска по одежде/дистанции здесь нет.

## Параметры

- `id` — Serial mobile: int, десятичная/hex-строка либо разрешаемое имя объекта (например lasttarget или имя AddObject). Не graphic/type и не название класса. Обязательный аргумент; 0 не является командой остановки боя. Для выбора цели без её ID используйте поиск или игровой target.
- `ObjID` — Serial mobile: int, десятичная/hex-строка либо разрешаемое имя объекта (например lasttarget или имя AddObject). Не graphic/type и не название класса. Обязательный аргумент; 0 не является командой остановки боя. Для выбора цели без её ID используйте поиск или игровой target.

## Возвращает

void — значения нет. Пишите UO.Attack(enemy) отдельной строкой, не var result=UO.Attack(...). Завершение вызова не подтверждает попадание, урон или согласие сервера.

## Поведение

- Сам по себе вызов не отбрасывает мёртвых, далёких, self, союзников, пустой serial или предметы. Проверяйте выбранную цель; предпочтительнее отфильтрованный mobile из GetMobiles/FindMan.
- Используется штатный GameActions.Attack: возможен вопрос о криминальной атаке при EnabledCriminalActionQuery. При обычном ходе обновляются LastAttack/NewTargetSystemSerial и отправляется пакет запроса атаки.
- Команда не включает WarMode отдельно, не выполняет двойной клик мышью, не прокладывает маршрут, не запускает цикл повторных атак. Обработка боевого режима и дальнейшего боя зависит от сервера.
- Для строки неизвестного объектного имени возможна ошибка разрешения. Проверка Exists доказывает наличие объекта, но не то, что это mobile; GetMobiles выдаёт именно mobiles.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Атаковать последнюю выбранную живую цель после проверки — прямой скрипт

**Параметры и ход выполнения:**

- lasttarget может быть предметом или дружественным персонажем. Список allowed исключает эти случаи; Attack вызывается максимум один раз.

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Сначала найти Enemy, затем атаковать при доступной высоте — функция сценария

**Параметры и ход выполнения:**

- FindMan возвращает serial и не атакует. Проверка IsDead добавлена отдельно, потому что у FindMan нет aliveOnly.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ближайшая цель с отдельной проверкой геометрии — класс сценария

**Параметры и ход выполнения:**

- GetMobiles уже упорядочен nearest=true. Если перед первой целью стена, проверяется следующая; наличие visibleOnly само по себе не заменяет CheckLOS. Серверная проверка может отличаться.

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
