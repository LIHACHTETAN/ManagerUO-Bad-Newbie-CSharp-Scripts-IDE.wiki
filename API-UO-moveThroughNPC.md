[Українська](API-UO-moveThroughNPC) · [Русский](RU-API-UO-moveThroughNPC) · [English](EN-API-UO-moveThroughNPC) · [Deutsch](DE-API-UO-moveThroughNPC) · [Français](FR-API-UO-moveThroughNPC) · [Italiano](IT-API-UO-moveThroughNPC) · [Español](ES-API-UO-moveThroughNPC) · [繁體中文](ZH-TW-API-UO-moveThroughNPC) · [日本語](JA-API-UO-moveThroughNPC) · [한국어](KO-API-UO-moveThroughNPC)

# UO.moveThroughNPC

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? arg0);
```

Дозвіл спроби проходу крізь персонажів.

## Параметри

- `value` — необов'язкове нове значення. Ціле >=0, негативне стає 0; позитивне дозволяє спробу. Явний avoidMobiles визначає зворотне обмеження для окремого дзвінка.

## Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

## Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- За замовчуванням 1000. Значення 0 зберігає завантажених персонажів як перешкоди; значення >0 дозволяє спробу проходу крізь них. Це не поріг витривалості: величини 1 і 1000 включають однаковий режим. Серверна заборона проходу залишається чинною.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=0. Ціле >=0, негативне стає 0; позитивне дозволяє спробу. Явний avoidMobiles визначає зворотне обмеження для окремого дзвінка.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveThroughNPC(0);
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
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
