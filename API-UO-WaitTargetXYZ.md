[Українська](API-UO-WaitTargetXYZ) · [Русский](RU-API-UO-WaitTargetXYZ) · [English](EN-API-UO-WaitTargetXYZ) · [Deutsch](DE-API-UO-WaitTargetXYZ) · [Français](FR-API-UO-WaitTargetXYZ) · [Italiano](IT-API-UO-WaitTargetXYZ) · [Español](ES-API-UO-WaitTargetXYZ) · [繁體中文](ZH-TW-API-UO-WaitTargetXYZ) · [日本語](JA-API-UO-WaitTargetXYZ) · [한국어](KO-API-UO-WaitTargetXYZ)

# UO.WaitTargetXYZ

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.WaitTargetXYZ(object? arg0, object? arg1, object? arg2);
```

Готує координатну мету з graphic = 0 для наступного серверного прицілу.

## Параметри

- `X` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `x` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `Y` — Світова координата Y на поточній карті, 0..65535.
- `y` — Світова координата Y на поточній карті, 0..65535.
- `Z` — Висота ігрової точки, для мережного target використовуйте -128..127. Це не поверх і не шар екіпірування.
- `z` — Висота ігрової точки, для мережного target використовуйте -128..127. Це не поверх і не шар екіпірування.

## Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

## Поведінка

- Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.
- Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера її не споживають.
- CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.
- Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Вказати точку світу — прямий скрипт

**Параметри та порядок виконання:**

- X = 1445, Y = 1690, Z = 0. Graphic дорівнює 0.
- Відповідь буде надіслано з появою серверного координатного прицілу.

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

### 2. Використовувати точку під персонажем – функція сценарію

**Параметри та порядок виконання:**

- X/Y/Z зчитуються зі свого персонажа.
- Це координатна мета, а не object target на serial персонажа. Для останнього потрібна WaitTargetSelf.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

### 3. Підготувати точку для інструменту – клас сценарію

**Параметри та порядок виконання:**

- Координати замініть точкою видобутку. UseType шукає лопату type=0x0F39 будь-якого кольору в рюкзаку.
- Якщо відповідного інструменту немає, приберіть підготовку через CancelWaitTarget, перш ніж переходити до іншої дії.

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
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```
