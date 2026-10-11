[Українська](API-UO-SetBadObject) · [Русский](RU-API-UO-SetBadObject) · [English](EN-API-UO-SetBadObject) · [Deutsch](DE-API-UO-SetBadObject) · [Français](FR-API-UO-SetBadObject) · [Italiano](IT-API-UO-SetBadObject) · [Español](ES-API-UO-SetBadObject) · [繁體中文](ZH-TW-API-UO-SetBadObject) · [日本語](JA-API-UO-SetBadObject) · [한국어](KO-API-UO-SetBadObject)

# UO.SetBadObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

Виключає з наступних маршрутів та запитів шляху клітини навколо завантажених предметів світу, вибраних graphic та hue.

## Параметри

- `ObjType` — Graphic/type предмета, 0..65535. 0xFFFF або -1 дозволяє будь-який тип. Це не serial конкретного екземпляра.
- `Color` — Hue предмета, 0..65535. 0xFFFF або -1 дозволяє будь-який колір; 0 означає саме hue 0.
- `Radius` — Радіус у клітинах, 0..255 включно. 0 виключає клітину предмета. R виключає квадрат max(abs(dx),abs(dy)) <= R навколо нього, включаючи діагональні клітини.

## Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

## Поведінка

- Параметри є обов'язковими. Невідповідний діапазон викликає помилку скрипта, а не мовчазне усічення числа.
- Правила накопичуються у поточному runtime. Збіглися правила об'єднуються: для одного предмета застосовується найбільший радіус. ClearBadObjectList видаляє всі ці правила.
- Враховуються завантажені динамічні предмети з Container=0, включаючи доступні для клієнта двері. Предмети всередині контейнерів, NPC та статика картки цим фільтром не вибираються. Для персонажів використовуйте avoidMobiles, для окремих клітин - SetBadLocation.
- На початку MoveXY/NewMoveXY/MoveXYZ/PMove або GetPathArray/GetPathArray3D створюється знімок правил та положень предметів. Подальші зміни світу та списку не змінюють цей знімок; новий запуск отримує нові дані.
- Фільтр не надсилає нічого серверу, не змушує закритий контейнер завантажити вміст та не змінює ручний рух. Правила X/Y не мають окремого обмеження Z.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Обійти предмети певного типу – прямий скрипт

**Параметри та порядок виконання:**

- ObjType=0x398C – приклад graphic: замініть типом перешкоди на своєму сервері. Color=0xFFFF вибирає будь-який колір; Radius=1 виключає квадрат 3×3 навколо кожного відповідного предмета.
- NewMoveXY йде на п'ять клітин на схід, з точними X/Y, пішки, без callback і з timeout=5000 мс. ok = 1 означає досягнення мети; 0 не підтверджує обхід.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

### 2. Перевірити шлях з точним кольором без руху – функція сценарію

**Параметри та порядок виконання:**

- Color = 0x0044 вибирає тільки цей hue, а Radius = 0 виключає тільки зайняту предметом клітину. ClearBadObjectList видаляє колишні правила типу та кольору.
- GetPathArray повертає записи [x,y,z], включаючи вихідну точку. Порожній масив означає відсутність повного шляху за поточних обмежень. Персонаж залишається дома.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Тимчасово виключити клітини будь-яких предметів світу – клас сценарію

**Параметри та порядок виконання:**

- ObjType=-1 і Color=-1 — обидва wildcard. Radius=0 виключає клітинки всіх завантажених предметів світу, але не NPC і не вміст сумок.
- Очищення діє на майбутні запити. Вже отриманий path зберігається; це масив координат, а чи не активний маршрут.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
