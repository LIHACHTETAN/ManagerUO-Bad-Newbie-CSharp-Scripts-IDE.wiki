[Українська](API-UO-GetPathArray) · [Русский](RU-API-UO-GetPathArray) · [English](EN-API-UO-GetPathArray) · [Deutsch](DE-API-UO-GetPathArray) · [Français](FR-API-UO-GetPathArray) · [Italiano](IT-API-UO-GetPathArray) · [Español](ES-API-UO-GetPathArray) · [繁體中文](ZH-TW-API-UO-GetPathArray) · [日本語](JA-API-UO-GetPathArray) · [한국어](KO-API-UO-GetPathArray)

# UO.GetPathArray

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetPathArray(object? arg0, object? arg1, object? arg2, object? arg3);
```

Повертає шлях від поточного положення персонажа X/Y без виконання руху.

## Параметри

- `Xdst` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `x` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `Ydst` - Світова координата Y призначення, 0..65535.
- `y` - Світова координата Y призначення, 0..65535.
- `Optimized` - true дозволяє діагональні переходи; false залишає чотири прямі напрямки у цій сумісній формі. Це відрізняється від сенсу Optimized у MoveXY.
- `Accuracy` — Допуск X і Y у клітинах: обидва відхилення повинні вкладатися в нього. Значення обмежується діапазоном 0..20; 0 вимагає точних X/Y.

## Повернене значення

Array із записів `[x,y,z]`, кожне поле - int. `[0]` зовнішнього масиву - початкова точка; останній запис знаходиться у заданому допуску мети. Кількість кроків дорівнює ArrayLength(path)-1 тільки для непустого масиву. Порожній масив `[]` означає, що повний допустимий шлях не отримано (недоступна мета/картка, обмеження або межа пошуку). Якщо початкова точка вже підходить, повертається один запис і кількість кроків дорівнює 0. Частковий шлях не повертається.

## Поведінка

- Команда лише розраховує маршрут; вона не запускає рух і не відчиняє двері. Для виконання використовуйте NewMoveXY/MoveXYZ та перевіряйте їх власний результат.
- Пошук оминає перешкоди, вважаючи сусідні переміщення однаковими за вартістю; на постійній карті шукається шлях із найменшим числом кроків. Перевіряється реальна прохідність кожного ребра, включаючи висоту та обмеження діагоналей клієнта.
- Не більше 4096 розкритих вузлів і не більше 4096 кроків. Ліміт роботи може дати порожній масив навіть за наявності далекого складного шляху; діліть довгі маршрути на ділянки.
- У клієнті розрахунок розбивається на порції до 32 вузлів з перевіркою бюджету близько 1 мс між вузлами. Скасування перевіряється між порціями. Читання картки залишається на ігровому потоці; це не обіцянка фіксованого часу окремого читання диска.
- Карта може змінитися після перевірки: персонажі переміщуються, двері зачиняються, сервер виправляє положення. Отриманий масив — план доступних локальних даних, не підтвердження сервера.
- SetBadLocation виключає клітини, SetBadObject — зони навколо відповідних завантажених предметів світу. Використовується знімок списків свого runtime на момент запиту; заборони іншого запуску не успадковуються. Початкова клітина не перевіряється на можливість стояти: вона задається кодом, що викликає. Не можна використовувати довільний Z усередині стіни як достовірну вихідну позицію.
- Поточна карта, вихідні X/Y/Z та цільовий Z беруться у персонажа. Допуск Z = 255 ⟧. Додаткових фільтрів mobiles/statics та дозволу зачинених дверей у чотирихаргументній формі немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Дізнатись кількість кроків — прямий скрипт

**Параметри та порядок виконання:**

- Xdst - п'ять клітин на схід; Ydst колишній; Optimized = true; Accuracy=0.
- count включає початкову точку. Віднімання 1 виконується лише після перевірки непустого масиву.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Перебрати координати маршруту – функція сценарію

**Параметри та порядок виконання:**

- Ціль 1445/1690; Optimized=false виключає діагоналі; Accuracy=1 дозволяє найближчу клітину у квадраті допуску.
- point[0]/[1]/[2] - X/Y/Z. Це не graphic, serial або тип поверхні.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Перевірити шлях перед окремою командою руху – клас сценарію

**Параметри та порядок виконання:**

- Перша команда тільки рахує шлях. Друга знову перевіряє/виконує рух, callback=0, timeout=5000.
- Якщо потрібно просто йти, попередній GetPathArray не обов'язковий та додає роботу.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
