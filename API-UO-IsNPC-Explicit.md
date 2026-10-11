[Українська](API-UO-IsNPC-Explicit) · [Русский](RU-API-UO-IsNPC-Explicit) · [English](EN-API-UO-IsNPC-Explicit) · [Deutsch](DE-API-UO-IsNPC-Explicit) · [Français](FR-API-UO-IsNPC-Explicit) · [Italiano](IT-API-UO-IsNPC-Explicit) · [Español](ES-API-UO-IsNPC-Explicit) · [繁體中文](ZH-TW-API-UO-IsNPC-Explicit) · [日本語](JA-API-UO-IsNPC-Explicit) · [한국어](KO-API-UO-IsNPC-Explicit)

# UO.IsNPC

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.IsNPC(object? arg0);
```

Перевіряє завантажений mobile явно переданий serial.

## Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Тільки у IsNpc також зареєстровано форму без аргументів: використовується self.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Тільки у IsNpc також зареєстровано форму без аргументів: використовується self.

## Повернене значення

int 1 - завантажений, не віддалений mobile. int 0 - предмет, невідомий serial або віддалений об'єкт. Назва IsNPC не означає «тільки неігровий персонаж»: власний персонаж та інші гравці теж дають 1.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- Ігровий диспетчер обробляє IsNpc та IsNPC як варіанти одного імені; у вихідному коді C# використовуйте точне написання публічної форми. За цим результатом не можна надійно відрізнити гравця від NPC; правила такого розрізнення залежить від сервера.

У C# регістр символів імені значущий: UO.IsNPC вимагає аргумент; форма UO.IsNpc() без аргументів вибирає self. Обидва імені перевіряють mobile, включаючи гравців, а не тільки NPC.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірити serial власного персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Ця C#-форма потребує аргументу. Власний персонаж також дає 1; це перевірка mobile, а не виключно NPC.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

### 2. Відібрати завантажену мету перед читанням координат – функція сценарію

**Параметри та порядок виконання:**

- Serial береться з lasttarget. Координати читаються лише за наявності відомого клієнта mobile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

### 3. Порівняти персонажа та рюкзак - клас сценарію

**Параметри та порядок виконання:**

- Персонал, що увійшов у світ, є mobile, а рюкзак — предметом. Результат належить моменту локального читання.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```
