[Українська](API-UO-Equipt-Integer) · [Русский](RU-API-UO-Equipt-Integer) · [English](EN-API-UO-Equipt-Integer) · [Deutsch](DE-API-UO-Equipt-Integer) · [Français](FR-API-UO-Equipt-Integer) · [Italiano](IT-API-UO-Equipt-Integer) · [Español](ES-API-UO-Equipt-Integer) · [繁體中文](ZH-TW-API-UO-Equipt-Integer) · [日本語](JA-API-UO-Equipt-Integer) · [한국어](KO-API-UO-Equipt-Integer)

# UO.Equipt

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Equipt(object? arg0, object? arg1);
```

## Параметри

- `arg0` / layer - цілий номер шару екіпірування. Права рука - 1, ліва - 2. Вибирайте реальний слот речі.
- `arg1` / type - цілий graphic предмета, наприклад 0x0F51 для кинджала. Це не serial. Шукається будь-який hue у завантаженому вмісті рюкзака та вкладених контейнерів.

## Повернене значення

Ця C#-форма повертає int: 1, якщо клієнт прийняв запит екіпіровки, інакше 0. Передавайте два цілих числа (номер шару та graphic); Рядкові значення вибирають інший контракт runtime і не підходять для цієї форми. Виклик не чекає на підтвердження сервера. Для рядкового імені шару використовуйте [UO.EquipT](API-UO-EquipT), яка повертає void.

## Поведінка

- Обидва аргументи є обов'язковими. Спочатку FindType шукає річ у рюкзаку, потім Equip перевіряє її придатність. Пошук оновлює загальні результати FindItem/FindCount/GetFoundItems. При кількох збігах вибирається перша потрібна для пошуку річ; окремого вибору за якістю, hue чи імені немає.
- Клієнт перевіряє wearable-прапор, фактичний шар речі (1..29) та можливість підняти її. Предмет має бути завантажений. Сервер додатково вирішує, чи дозволено його надіти; прийнятий локальний запит не доводить успіху.
- За відсутності речі форма null виводить повідомлення No item found; числова форма повертає 0. При необхідності підібрати конкретну річ за кольором/serial використовуйте окремі FindType та Equip. [UO.Equip](API-UO-Equip) приймає ID знайденої речі.
- В очікуванні відповіді не запускайте одночасно інше перенесення предметів. Перевіряйте зміну шару, а не повторюйте дію нескінченно.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Запросити екіпірування кинджала по graphic - прямий скрипт

**Параметри та порядок виконання:**

- Обидва аргументи – цілі числа: шар 1 та graphic кинджала. Значення 1 підтверджує прийняття запиту клієнтом, а не сервером.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

### 2. Перевірити слот після запиту – функція сценарію

**Параметри та порядок виконання:**

- Очікування не замінює перевірку: читається фактична річ на шарі. Скрипт не повторює перенесення нескінченно.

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

### 3. Одягти лише за відсутності потрібного предмета — клас сценарію

**Параметри та порядок виконання:**

- Спочатку перевіряється поточне екіпірування; після одного запиту перевірка обмежена двадцятьма спробами.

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
