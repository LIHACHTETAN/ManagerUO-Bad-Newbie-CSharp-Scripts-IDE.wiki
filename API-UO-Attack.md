[Українська](API-UO-Attack) · [Русский](RU-API-UO-Attack) · [English](EN-API-UO-Attack) · [Deutsch](DE-API-UO-Attack) · [Français](FR-API-UO-Attack) · [Italiano](IT-API-UO-Attack) · [Español](ES-API-UO-Attack) · [繁體中文](ZH-TW-API-UO-Attack) · [日本語](JA-API-UO-Attack) · [한국어](KO-API-UO-Attack)

# UO.Attack

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Attack(object? arg0);
```

Надсилає запит атаки на конкретний serial. Підходить, коли ціль вже обрана користувачем або знайдена іншою командою; самостійного пошуку по одягу/дистанції тут немає.

## Параметри

- `id` — Serial mobile: int, десятковий/hex-рядок або ім'я об'єкта (наприклад lasttarget або ім'я AddObject). Чи не graphic/type і не назва класу. Обов'язковий аргумент; 0 не є командою зупинки бою. Для вибору мети без її ID використовуйте пошук або ігровий target.
- `ObjID` — Serial mobile: int, десятковий/hex-рядок або ім'я об'єкта (наприклад lasttarget або ім'я AddObject). Чи не graphic/type і не назва класу. Обов'язковий аргумент; 0 не є командою зупинки бою. Для вибору мети без її ID використовуйте пошук або ігровий target.

## Повернене значення

void - значення немає. Пишіть UO.Attack(enemy) окремим рядком, не var result=UO.Attack(...). Завершення дзвінка не підтверджує попадання, шкоду або згоду сервера.

## Поведінка

- Сам собою виклик не відкидає мертвих, далеких, self, союзників, порожній serial або предмети. Перевіряйте обрану мету; краще відфільтрований mobile з GetMobiles/FindMan.
- Використовується штатний GameActions.Attack: можливе питання про кримінальну атаку при EnabledCriminalActionQuery. При звичайному ході оновлюються LastAttack/NewTargetSystemSerial і надсилається пакет запиту атаки.
- Команда сама не вмикає WarMode, не виконує подвійний клік мишею, не прокладає маршрут і не запускає цикл повторних атак. Обробка бойового режиму та подальшого бою залежить від сервера.
- Для рядка невідомого об'єктного імені можлива помилка дозволу. Перевірка Exists доводить наявність об'єкта, але не те, що це mobile; GetMobiles видає саме mobiles.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Атакувати останню обрану живу мету після перевірки – прямий скрипт

**Параметри та порядок виконання:**

- lasttarget може бути предметом чи дружнім персонажем. Список allowed виключає ці випадки; Attack викликається максимум один раз.

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Спочатку знайти Enemy, потім атакувати при доступній висоті – функція сценарію

**Параметри та порядок виконання:**

- FindMan повертає serial і не атакує. Перевірку IsDead додано окремо, тому що у FindMan немає aliveOnly.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Найближча мета з окремою перевіркою геометрії – клас сценарію

**Параметри та порядок виконання:**

- GetMobiles вже впорядкований nearest=true. Якщо перед першою метою стіна, перевіряється така; наявність visibleOnly сама по собі не замінює CheckLOS. Серверна перевірка може відрізнятись.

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
