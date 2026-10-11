[Українська](API-UO-ClearClassMask) · [Русский](RU-API-UO-ClearClassMask) · [English](EN-API-UO-ClearClassMask) · [Deutsch](DE-API-UO-ClearClassMask) · [Français](FR-API-UO-ClearClassMask) · [Italiano](IT-API-UO-ClearClassMask) · [Español](ES-API-UO-ClearClassMask) · [繁體中文](ZH-TW-API-UO-ClearClassMask) · [日本語](JA-API-UO-ClearClassMask) · [한국어](KO-API-UO-ClearClassMask)

# UO.ClearClassMask

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? arg0);
```

Удаляет одно пользовательское правило экипировки либо все правила текущего скриптового runtime. Полезно перед перенастройкой наборов или отключением временного приоритета.

## Параметры

- `name` — Необязательное имя, переданное SetClassMask. Регистр не важен. Без аргументов удаляются все правила этого runtime. Это не строка приоритетов: "mage|tank" здесь недопустимо; удаляйте по одному или вызовите без аргументов.

## Возвращает

int — количество удалённых правил. С именем 1 означает удалено, 0 — такого правила не было. Без аргументов возвращается 0..N, не логический флаг. Поэтому общий результат сравнивайте с > 0, а не с true.

## Поведение

- Не отменяет уже отправленную атаку и не останавливает скрипт. Не изменяет экипировку персонажей.
- После удаления имя остаётся неизвестным для следующего AttackNearest. Удалите его также из classMask или зарегистрируйте снова; неизвестное имя блокирует весь выбор.
- Чужие runtime и их правила не затрагиваются. Для обычного поиска без классов используйте classMask=-1, а не пустой набор обязательной одежды.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Удалить временный класс и использовать оставшийся — прямой скрипт

**Параметры и ход выполнения:**

- Удаление не переключает оружие и не завершает бой. Оно меняет только дальнейшую классификацию.

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Пересоздать все правила для другой задачи — функция сценария

**Параметры и ход выполнения:**

- removed — число удалённых правил. Новый набор создаётся в том же runtime, без перезапуска клиента.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Сбросить правила и перейти к обычной ближайшей цели — класс сценария

**Параметры и ход выполнения:**

- Не передавайте удалённое имя: результат был бы 0. -1 отключает только одежду; остальные фильтры продолжают работать.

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
