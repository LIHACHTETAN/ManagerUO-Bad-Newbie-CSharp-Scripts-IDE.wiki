[Українська](API-UO-MakeFakeItem) · [Русский](RU-API-UO-MakeFakeItem) · [English](EN-API-UO-MakeFakeItem) · [Deutsch](DE-API-UO-MakeFakeItem) · [Français](FR-API-UO-MakeFakeItem) · [Italiano](IT-API-UO-MakeFakeItem) · [Español](ES-API-UO-MakeFakeItem) · [繁體中文](ZH-TW-API-UO-MakeFakeItem) · [日本語](JA-API-UO-MakeFakeItem) · [한국어](KO-API-UO-MakeFakeItem)

# UO.MakeFakeItem

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.MakeFakeItem(object? arg0);
void UO.MakeFakeItem(object? arg0, object? arg1);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Створює чи змінює лише локальний предмет клієнта.

## Параметри

- `type` — Обов'язковий graphic 1..65535; не іменований type через ResolveType: ця legacy-гілка використовує Arg/int.
- `serial` - Необов'язковий serial предмета. 0 (за замовчуванням) виділяє вільний ID з локального діапазону біля 0x7FFEFFFF; явний item serial може збігтися із вже завантаженим предметом та змінити його локальну модель.
- `count` — Необов'язкова кількість за промовчанням 1. Непозитивним стає 1; максимум 65535.
- `color` — Необов'язковий hue, за умовчанням 0; обмежується до 0..65535.
- `x` — Необов'язкові світові координати за промовчанням self; негативні використовують self, потім обмежуються 0..65535. Z завжди поточний Player.Z.
- `y` — Необов'язкові світові координати за промовчанням self; негативні використовують self, потім обмежуються 0..65535. Z завжди поточний Player.Z.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- CreateFakeItem вимагає Player та допустимий graphic/item serial. GetOrCreateItem повертає локальну модель; якщо вона у контейнері, видаляє зв'язок. Призначає ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false та IsMulti=false.
- Legacy-команда відкидає повернутий serial. При 0 виводить повідомлення про помилку. Сервер предмет не створює: дія не дає реального предмета, видобутку чи права перенесення. Для прикладу, залишайте serial=0.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Створює чи змінює лише локальний предмет клієнта.

```csharp
UO.MakeFakeItem(0x0E21);
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- CreateFakeItem вимагає Player та допустимий graphic/item serial. GetOrCreateItem повертає локальну модель; якщо вона у контейнері, видаляє зв'язок. Призначає ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false та IsMulti=false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Legacy-команда відкидає повернутий serial. При 0 виводить повідомлення про помилку. Сервер предмет не створює: дія не дає реального предмета, видобутку чи права перенесення. Для прикладу, залишайте serial=0.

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```
