[Українська](API-UO-ObjAtLayer) · [Русский](RU-API-UO-ObjAtLayer) · [English](EN-API-UO-ObjAtLayer) · [Deutsch](DE-API-UO-ObjAtLayer) · [Français](FR-API-UO-ObjAtLayer) · [Italiano](IT-API-UO-ObjAtLayer) · [Español](ES-API-UO-ObjAtLayer) · [繁體中文](ZH-TW-API-UO-ObjAtLayer) · [日本語](JA-API-UO-ObjAtLayer) · [한국어](KO-API-UO-ObjAtLayer)

# UO.ObjAtLayer

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.ObjAtLayer(object? arg0);
```

Находит предмет на указанном слое экипировки собственного персонажа.

## Параметры

- `layer` — Один обязательный аргумент: число слоя 1..29 или строковое имя из списка ниже. Число 0 и имя Invalid дают 0. Регистр и крайние пробелы имени игнорируются. Неизвестное строковое имя вызывает ошибку скрипта; числовая строка "1" не заменяет число 1.
- `LayerType` — Один обязательный аргумент: число слоя 1..29 или строковое имя из списка ниже. Число 0 и имя Invalid дают 0. Регистр и крайние пробелы имени игнорируются. Неизвестное строковое имя вызывает ошибку скрипта; числовая строка "1" не заменяет число 1.

## Возвращает

Числовая форма возвращает int — serial предмета, либо 0 для пустого/недопустимого слоя. Строковая форма возвращает string вида "0x40001001", если предмет найден, иначе int 0. Это ID предмета, а не номер слоя, graphic/type или количество. Метаданные object? строковой формы отражают два возможных типа результата.

## Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Проверяются данные экипировки self. Команда не открывает сумку, не надевает предмет и не посылает запрос осмотра.
- Числа вне 1..29 дают 0 без преобразования по модулю 256; например, 257 не может выбрать правую руку.
- Все поддерживаемые числовые слои и строковые имена:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Предмет в правой руке по имени слоя — прямой скрипт

**Параметры и ход выполнения:**

- Rhand выбирает слой 1. При успехе hand — hex-строка; при отсутствии — число 0.
- Convert.ToString позволяет вывести оба возможных типа. Результат нельзя принимать за graphic оружия.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Числовой слой и свойства предмета — функция сценария

**Параметры и ход выполнения:**

- Число 2 выбирает TwoHanded. Эта форма всегда возвращает int.
- Exists проверяет, что предмет доступен для чтения его свойств. GetGraphic возвращает отдельный type.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Получить рюкзак и проверить недопустимый слой — класс сценария

**Параметры и ход выполнения:**

- 21 — слой Backpack; результат 0 возможен до загрузки экипировки.
- 257 за пределами списка и всегда даёт 0. Это не альтернативное обозначение слоя 1.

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```
