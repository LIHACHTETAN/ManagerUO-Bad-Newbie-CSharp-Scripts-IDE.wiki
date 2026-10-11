[Українська](API-UO-LastStepQUsedDoor) · [Русский](RU-API-UO-LastStepQUsedDoor) · [English](EN-API-UO-LastStepQUsedDoor) · [Deutsch](DE-API-UO-LastStepQUsedDoor) · [Français](FR-API-UO-LastStepQUsedDoor) · [Italiano](IT-API-UO-LastStepQUsedDoor) · [Español](ES-API-UO-LastStepQUsedDoor) · [繁體中文](ZH-TW-API-UO-LastStepQUsedDoor) · [日本語](JA-API-UO-LastStepQUsedDoor) · [한국어](KO-API-UO-LastStepQUsedDoor)

# UO.LastStepQUsedDoor

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? arg0);
```

Читає або вручну змінює позначку спроби відкриття дверей останньою командою StepQ.

## Параметри

- `value` — Необов'язкове ціле. З аргументом зберігається це число; без аргументу виконується читання.

## Повернене значення

int - збережена позначка. Звичайний StepQ скидає її в 0 і при включеному moveOpenDoor записує результат TryOpenDoorForStep: при 1 при виявленій спробі, 0 інакше. Ручна форма припускає й інші числа. Це не serial двері та не підтвердження її відкриття.

## Поведінка

- Перевірка не читає стан дверей із сервера. Резервний виклик OpenDoor не змінює нульову позначку.
- У разі ранньої відмови StepQ через з'єднання/витривалість скидання ще не виконується, тому може залишитися попереднє значення.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати позначку — прямий скрипт

**Параметри та порядок виконання:**

- Без аргументів читається збережене число.
- Не використовуйте його як ID для UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

### 2. Скинути перед спробою кроку – функція сценарію

**Параметри та порядок виконання:**

- value=0 очищає колишню позначку. direction = 2 - E; run = false.
- Результат StepQ та позначка дверей мають різні значення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

### 3. Зберегти та відновити позначку – клас сценарію

**Параметри та порядок виконання:**

- previous - збережене значення.
- Ручне відновлення не виконує жодних дій із дверима.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```
