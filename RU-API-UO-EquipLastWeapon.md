[Українська](API-UO-EquipLastWeapon) · [Русский](RU-API-UO-EquipLastWeapon) · [English](EN-API-UO-EquipLastWeapon) · [Deutsch](DE-API-UO-EquipLastWeapon) · [Français](FR-API-UO-EquipLastWeapon) · [Italiano](IT-API-UO-EquipLastWeapon) · [Español](ES-API-UO-EquipLastWeapon) · [繁體中文](ZH-TW-API-UO-EquipLastWeapon) · [日本語](JA-API-UO-EquipLastWeapon) · [한국어](KO-API-UO-EquipLastWeapon)

# UO.EquipLastWeapon

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.EquipLastWeapon();
```

Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Bridge хранит _lastRightHand и _lastLeftHand. Ненулевой правый serial передаётся Equip(OneHanded), ненулевой левый — Equip(TwoHanded). Пустые записи пропускаются. Это два возможных запроса, а не атомарное подтверждённое восстановление сервером.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Восстановить оружие — прямой скрипт

**Параметры и ход выполнения:**

- Используются только сохранённые bridge serial рук.

```csharp
UO.EquipLastWeapon();
```

### 2. При наличии соединения — функция сценария

**Параметры и ход выполнения:**

- Проверка соединения выполняется перед отправкой запросов.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Процедура восстановления — класс сценария

**Параметры и ход выполнения:**

- Полностью объявленный helper вызывает одно восстановление набора рук.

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```
