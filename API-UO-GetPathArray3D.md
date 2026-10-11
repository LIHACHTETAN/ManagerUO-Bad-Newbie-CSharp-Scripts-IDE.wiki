[Українська](API-UO-GetPathArray3D) · [Русский](RU-API-UO-GetPathArray3D) · [English](EN-API-UO-GetPathArray3D) · [Deutsch](DE-API-UO-GetPathArray3D) · [Français](FR-API-UO-GetPathArray3D) · [Italiano](IT-API-UO-GetPathArray3D) · [Español](ES-API-UO-GetPathArray3D) · [繁體中文](ZH-TW-API-UO-GetPathArray3D) · [日本語](JA-API-UO-GetPathArray3D) · [한국어](KO-API-UO-GetPathArray3D)

# UO.GetPathArray3D

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Розраховує масив повного шляху між двома точками світу з контролем висоти та додатковими фільтрами.

## Параметри

- `startX` — Вихідний світовий X, 0..65535.
- `startY` — Вихідний світовий Y, 0..65535.
- `startZ` — Вихідна висота -128..127.
- `finishX` — Цільовий світовий X, 0..65535.
- `finishY` — Цільовий світовий Y, 0..65535.
- `finishZ` — Цільова висота -128..127.
- `map` — Номер поточної завантаженої картки, наприклад UO.WorldNum(). Інша карта дає порожній масив, включаючи збігаються X/Y/Z.
- `accuracyXY` — Допуск X і Y у клітинах: обидва відхилення повинні вкладатися в нього. Значення обмежується діапазоном 0..20; 0 вимагає точних X/Y.
- `accuracyZ` — Допуск висоти: abs(фактична Z - потрібна Z), обмежується 0..255. Нуль потребує точної висоти; 255 практично відключає обмеження Z.
- `run` — Обов'язковий сумісний прапор бігу. Запит нічого не рухає; у цій формі Optimized завжди true, тому run не змінює послідовність клітин чи число кроків.
- `maxSteps` — Необов'язкова межа числа ребер шляху без початкової точки. 0/негативне/відсутність використовують спільну межу 4096. Тут вважаються клітини, на відміну від змін, що спостерігаються у NewMoveXY.
- `maxDistance` — Необов'язкова межа вихідної відстані max(abs(dx),abs(dy)) до мети. 0/відсутність відключають його. Це не дозволене відхилення при обході та не довжина знайденого шляху.
- `avoidMobiles` — true виключає X/Y завантажених персонажів, крім self, за знімком на початку виклику; висота цього фільтра не враховується. За замовчуванням false. Традиційна перевірка прохідності клієнта все одно діє.
- `avoidStatics` - true виключає клітину з будь-яким записом static, навіть прохідною або на іншій висоті. За замовчуванням false. Це строгий фільтр, а не лише заборона непрохідних стінок.
- `allowDoors` — true допускає попередній шлях через клітинку знайдених дверей, навіть якщо зачинені двері не пропускають звичайну перевірку. За замовчуванням false. Двері не відчиняються; доступ, Z та прохідність при виконанні треба перевіряти заново.
- `allowDiagonal` — true/відсутність дозволяє вісім напрямків із перевіркою кутів; false — лише чотири прямі напрямки.

## Повернене значення

Array із записів `[x,y,z]`, кожне поле - int. `[0]` зовнішнього масиву - початкова точка; останній запис знаходиться у заданому допуску мети. Кількість кроків дорівнює ArrayLength(path)-1 тільки для непустого масиву. Порожній масив `[]` означає, що повний допустимий шлях не отримано (недоступна мета/картка, обмеження або межа пошуку). Якщо початкова точка вже підходить, повертається один запис і кількість кроків дорівнює 0. Частковий шлях не повертається.

## Поведінка

- Команда лише розраховує маршрут; вона не запускає рух і не відчиняє двері. Для виконання використовуйте NewMoveXY/MoveXYZ та перевіряйте їх власний результат.
- Пошук оминає перешкоди, вважаючи сусідні переміщення однаковими за вартістю; на постійній карті шукається шлях із найменшим числом кроків. Перевіряється реальна прохідність кожного ребра, включаючи висоту та обмеження діагоналей клієнта.
- Не більше 4096 розкритих вузлів і не більше 4096 кроків. Ліміт роботи може дати порожній масив навіть за наявності далекого складного шляху; діліть довгі маршрути на ділянки.
- У клієнті розрахунок розбивається на порції до 32 вузлів з перевіркою бюджету близько 1 мс між вузлами. Скасування перевіряється між порціями. Читання картки залишається на ігровому потоці; це не обіцянка фіксованого часу окремого читання диска.
- Карта може змінитися після перевірки: персонажі переміщуються, двері зачиняються, сервер виправляє положення. Отриманий масив — план доступних локальних даних, не підтвердження сервера.
- SetBadLocation виключає клітини, SetBadObject — зони навколо відповідних завантажених предметів світу. Використовується знімок списків свого runtime на момент запиту; заборони іншого запуску не успадковуються. Початкова клітина не перевіряється на можливість стояти: вона задається кодом, що викликає. Не можна використовувати довільний Z усередині стіни як достовірну вихідну позицію.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Шлях на тій самій висоті з точним допуском – прямий скрипт

**Параметри та порядок виконання:**

- Перші три значення - вихідні X/Y/Z; наступні три - призначення.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 вимагають точної позиції. run=false не запускає ходьбу.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Усі параметри з фільтрами – функція сценарію

**Параметри та порядок виконання:**

- Мета 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true залишається прапором сумісності.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. Масив може бути порожнім.
- Роздільна здатність дверей є припущенням для планування; гарантії відкриття та проходження немає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Прочитати останню досягнуту точку – клас сценарію

**Параметри та порядок виконання:**

- accuracyXY=2/accuracyZ=5 дозволяють найближчу відповідну точку; maxSteps=100.
- last - останній запис плану, а не поточне положення персонажа. Команда не переміщує його.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
