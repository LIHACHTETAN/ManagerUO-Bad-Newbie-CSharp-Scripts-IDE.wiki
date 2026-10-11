[Українська](API-UO-moveTurnCost) · [Русский](RU-API-UO-moveTurnCost) · [English](EN-API-UO-moveTurnCost) · [Deutsch](DE-API-UO-moveTurnCost) · [Français](FR-API-UO-moveTurnCost) · [Italiano](IT-API-UO-moveTurnCost) · [Español](ES-API-UO-moveTurnCost) · [繁體中文](ZH-TW-API-UO-moveTurnCost) · [日本語](JA-API-UO-moveTurnCost) · [한국어](KO-API-UO-moveTurnCost)

# UO.moveTurnCost

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? arg0);
```

Додаткова вартість зміни напрямку під час пошуку шляху.

## Параметри

- `value` — необов'язкове нове значення. Ціле >=0, негативне стає 0. Це вага маршруту, не мілісекунди: прямий крок коштує 10, діагональний 14, а це добавка за поворот.

## Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

## Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=14. Ціле >=0, негативне стає 0. Це вага маршруту, не мілісекунди: прямий крок стоїть 10, діагональний 14а це добавка за поворот.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

### 3. Застосувати на одну ділянку скрипта – клас сценарію

**Параметри та порядок виконання:**

- попередній зберігає початкове налаштування; NewMoveXY обмежено 3000 мс.
- Остання команда відновлює налаштування після повернення.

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
        var previous = UO.moveTurnCost();
        UO.moveTurnCost(14);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveTurnCost(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
