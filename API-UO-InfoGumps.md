[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

Без аргументу відкриває список активних серверних гампів; з аргументом – докладний інспектор вибраного гампа.

## Параметри

- `gump` — Необов'язковий селектор вікна. int або числовий рядок: спочатку шукається точний збіг GumpID/serial, потім індекс з 0. -1 - вибраний цим скриптом гамп, а якщо його немає - останній у поточному списку. Інші негативні int зберігають 32-бітний ID. Це селектор, на відміну від суворого GumpIndex в NumGump*.

## Повернене значення

void – нічого не повертає. Не можна інтерпретувати результат як підтвердження сервера чи bool.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Інспектор показує serial/GumpID, положення, розміри, сторінки, кнопки та їх ButtonID, перемикачі, поля введення та дерево контролів. Текст можна виділяти та копіювати.
- InfoGump без аргументів використовує вибране/останнє вікно. InfoGumps без аргументів показує таблицю індексів та ID всіх вікон. Аргумент обох команд відкриває докладний інспектор одного вікна.
- Відкриття докладного інспектора робить досліджуваний гамп обраним для SendGumpSelect (buttonId). За відсутності вікна виводиться повідомлення; це не повертає bool.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Відкрити інспектор - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає: InfoGump показує вибране/останнє вікно, InfoGumps — список вікон.

```csharp
UO.InfoGumps();
```

### 2. Дослідити конкретний ID - функція сценарію

**Параметри та порядок виконання:**

- 0x87654321 — приклад ID зі старшим бітом. Він порівнюється точно, а чи не замінюється останнім вікном.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

### 3. Переглянути список, а потім конкретне вікно — клас сценарію

**Параметри та порядок виконання:**

- Перший дзвінок показує список. Потім читається GumpID першого вікна та відкривається докладний інспектор; при однакових ID буде обрано перший збіг.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
