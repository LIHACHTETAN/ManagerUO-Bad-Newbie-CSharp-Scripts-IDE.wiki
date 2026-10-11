[Українська](API-UO-SetBadLocation) · [Русский](RU-API-UO-SetBadLocation) · [English](EN-API-UO-SetBadLocation) · [Deutsch](DE-API-UO-SetBadLocation) · [Français](FR-API-UO-SetBadLocation) · [Italiano](IT-API-UO-SetBadLocation) · [Español](ES-API-UO-SetBadLocation) · [繁體中文](ZH-TW-API-UO-SetBadLocation) · [日本語](JA-API-UO-SetBadLocation) · [한국어](KO-API-UO-SetBadLocation)

# UO.SetBadLocation

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, NewMoveXY, MoveXYZ, PMove та запитів GetPathArray/GetPathArray3D.

## Параметри

- `X` — Світовий X клітини, що виключається.
- `Y` — Світовий Y клітини, що виключається.

## Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

## Поведінка

- Ключ складається з X/Y, без карти та Z. Координати мають бути цілими в межах 0..65535; Вихід за діапазон викликає помилку скрипта.
- Заборони відносяться до runtime скрипта. Новий маршрут або запит отримує їхній знімок. Вже маршрут, що йде, зберігає свій знімок, включаючи внутрішній перерахунок. Після зміни списку запустіть новий маршрут.
- Це не зміна карти: звичайний ручний рух та маршрути іншого runtime не отримують цю заборону. Вихідну клітину можна залишити, навіть якщо вона відзначена забороненою.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Виключити сусідню клітинку з розрахунку – прямий скрипт

**Параметри та порядок виконання:**

- X/Y — клітина на схід від персонажа.
- Якщо можливий обхід, повертається інший шлях; персонаж не рухається.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Додати дві клітинки – функція сценарію

**Параметри та порядок виконання:**

- Кожен дзвінок додає одну пару X/Y.
- Повторення пари не створює другої окремої заборони; Z не є параметром.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

### 3. Задати відому перешкоду в сусідній клітині – клас сценарію

**Параметри та порядок виконання:**

- Координати замініть реально непрохідною клітиною. Команда налаштовує локальні дані маршруту та не створює об'єкт у світі.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```
