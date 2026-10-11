[Українська](API-UO-SetCatchBag) · [Русский](RU-API-UO-SetCatchBag) · [English](EN-API-UO-SetCatchBag) · [Deutsch](DE-API-UO-SetCatchBag) · [Français](FR-API-UO-SetCatchBag) · [Italiano](IT-API-UO-SetCatchBag) · [Español](ES-API-UO-SetCatchBag) · [繁體中文](ZH-TW-API-UO-SetCatchBag) · [日本語](JA-API-UO-SetCatchBag) · [한국어](KO-API-UO-SetCatchBag)

# UO.SetCatchBag

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? arg0);
```

## Параметри

- `container` - Serial контейнера, його збережене ім'я, "backpack" або "my". 0 знімає призначення. Без аргументів використовується lastobject — останній застосований об'єкт, а чи не скидання. Якщо ім'я не дозволилося у позитивний serial, призначення знімається. Сама установка не перевіряє серверну доступність та придатність об'єкта для перенесення.

## Повернене значення

void: значення, що повертається, немає. Не можна використовувати var result = UO.SetCatchBag(...), if UO.SetCatchBag(...) або очікувати число 1 як підтвердження. Реальне переміщення виконує окрема команда, наприклад Grab.

## Поведінка

- UO.SetCatchBag() та UO.SetReceivingContainer() мають різні значення форми без аргументів: перша бере lastobject, друга скидає контейнер.
- Явний скидання: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() або UO.SetCatchBag(0). Після скидання Grab без окремого призначення використовує рюкзак.
- Установлений serial не означає, що сервер дозволить покласти туди предмет. Відстань, існування та доступність перевіряються під час фактичного перенесення.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Явно призначити свій рюкзак - прямий скрипт

**Параметри та порядок виконання:**

- Єдиний параметр container отримує рядок "backpack". Runtime дозволяє її в serial свого рюкзака.
- Виклик записано окремим рядком без var result, тому що повертає Unit. Повідомлення Print описує налаштування, а не підтверджує перенесення предмета.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

### 2. Вибрати останній використаний контейнер – функція сценарію

**Параметри та порядок виконання:**

- Це навантаження параметрів немає: всередині використовується ім'я lastobject.
- Порожні дужки не означають скидання. Попередньо оберіть відповідний контейнер звичайним подвійним кліком. Доступність сумки для перенесення залежить від поточного стану гри.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

### 3. Задати конкретний serial і потім повернути стандартне призначення – клас сценарію

**Параметри та порядок виконання:**

- У першому викликі container=bag містить hex-рядок serial. 0x40001234 - приклад, його потрібно замінити своїм значенням.
- У другому дзвінку container=0 знімає призначення. Наступні Grab без явного контейнера використовують рюкзак.
- Скидання знаходиться після передбачуваного блоку переносів. Встановлення та скидання не повертають результат і не переміщують предмети власними силами.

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```
