[Українська](API-UO-GetStaticArt) · [Русский](RU-API-UO-GetStaticArt) · [English](EN-API-UO-GetStaticArt) · [Deutsch](DE-API-UO-GetStaticArt) · [Français](FR-API-UO-GetStaticArt) · [Italiano](IT-API-UO-GetStaticArt) · [Español](ES-API-UO-GetStaticArt) · [繁體中文](ZH-TW-API-UO-GetStaticArt) · [日本語](JA-API-UO-GetStaticArt) · [한국어](KO-API-UO-GetStaticArt)

# UO.GetStaticArt

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GetStaticArt(object? arg0, object? arg1);
```

Получает изображение одного Graphic из установленных файлов графики Ultima Online и возвращает его в памяти в формате BMP. Пригодится для проверки своих игровых ресурсов, размеров иконки, чтения цвета пикселя и сравнения окрашенных вариантов предмета. Команда сама не открывает окно, не сохраняет файл и не ищет предметы в мире.

## Параметры

- `ObjType` — Обязательный Graphic/type из раздела static art: целое 0..65535, строка с таким числом или сохранённое имя AddType. Например 0x0EED — арт стопки золота. Это не serial предмета, не map/tile координата и не номер анимации тела. Чтобы получить арт загруженного предмета, передайте UO.GetType(item), где item — его serial. При числовом type вне диапазона получается пустой массив; неизвестное строковое имя вызывает ошибку преобразования.
- `Hue` — Обязательное целое значение окраски: 0 — исходные цвета арта; положительное значение — hue из файлов клиента. Числовые строки допустимы, в том числе результат UO.GetColor(item). Значение ограничивается диапазоном 0..65535: отрицательное превращается в 0, слишком большое — в 65535. Здесь -1 НЕ означает любой цвет. Для арта с флагом PartialHue используется частичное окрашивание; для остальных — полное. Результат конкретного hue зависит от загруженной таблицы цветов.

## Возвращает

Array — одномерный массив int, каждый элемент 0..255 представляет один байт полного BMP-файла, начиная с заголовка. Индексация с 0. Это не bool, не ID, не путь, не объект Bitmap и не массив цветов RGB. Пустой массив означает, что числовой type недопустим, арт отсутствует или необходимые игровые файлы не загружены. Перед чтением заголовка проверяйте ArrayLength; пустой массив не равен числу 0.

## Поведение

- Нужно ровно два аргумента. Чтение выполняется из локальных ресурсов клиента, без запроса к серверу. Существование предмета в мире не требуется. Для mobile число из GetType означает body; здесь то же число адресует другой раздел ресурсов и не даёт изображение анимации персонажа.
- Формат результата: несжатый 24-bit BMP. Байты [0]=66 и [1]=77 — BM; [2..5] — размер всего файла; [10..13] — начало пикселей, сейчас 54; [14..17] — размер DIB-заголовка, сейчас 40; [18..21] — ширина; [22..25] — положительная высота; [26..27] — 1 плоскость; [28..29] — 24 бита. Многобайтовые числа записаны little-endian.
- Каждый пиксель занимает три байта в порядке B, G, R. Строки идут снизу вверх и дополняются нулевыми байтами до кратности 4. Длина строки = Int((width * 3 + 3) / 4) * 4. Для координат x,y от левого верхнего угла смещение = 54 + (height - 1 - y) * stride + x * 3. Перед доступом проверяйте границы и размер массива.
- Прозрачность исходного арта не сохраняется: BMP здесь не содержит alpha. Прозрачный фон становится чёрным, и отличить его от исходного чёрного пикселя по результату нельзя. Скриншот экрана, масштабирование игрового окна, свет, дальность видимости и координаты предмета не участвуют.
- На каждый вызов формируется массив изображения. Если арт нужен много раз, сохраните результат в переменную и обрабатывайте его повторно. Не вызывайте загрузку/окрашивание для каждого пикселя внутри цикла. Одинаковые параметры и неизменные файлы дают одинаковый результат; разные hue не обязаны менять каждый пиксель, особенно при PartialHue.
- Для реального .bmp нужен двоичный вывод точных байтов без текстового кодирования. Обычный File.WriteLine или JsonSave не создаёт BMP. Примеры ниже обрабатывают массив в памяти и не обещают наличие несуществующего File.WriteBytes.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Проверить размер иконки перед собственной обработкой — прямой скрипт

**Параметры и ход выполнения:**

- ObjType=0x0EED выбирает ресурс, Hue=0 оставляет исходные цвета. Массив проверяется до чтения смещений 18 и 22. 64 — собственный предел примера, не ограничение команды.
- ArtSizeField — пользовательская функция C#, не команда UO. Складывает четыре байта с весами 1, 256, 65536, 16777216. Скрипт помогает выбрать размер своей ячейки; автоматически гамп не создаёт.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Вычислить RGB пикселя с учётом перевёрнутых строк BMP — функция сценария

**Параметры и ход выполнения:**

- GetStaticArt возвращает BMP; ArtPixelRGB — отдельная функция примера для этого формата. x=0,y=0 означает левый верхний пиксель изображения, а не координаты мира. Замена height-1-y обязательна из-за порядка строк снизу вверх.
- Функция возвращает RGB int 0..16777215, а -1 использует только как свой признак отсутствия пикселя. Чёрный 0 — действительный цвет, не false и не ошибка. Поэтому проверка if rgb < 0 отделена от if rgb = 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Сравнить исходную и окрашенную версию одного арта — класс сценария

**Параметры и ход выполнения:**

- 0x1F03 — Graphic робы; 0 и 0x0044 — исходный и выбранный hue. Одинаковый Graphic даёт одинаковые размеры. При пустом результате сравнение не начинается.
- changed считает различающиеся байты цветовых каналов, а не предметы и не число пикселей. Один пиксель может изменить до трёх байтов. PartialHue, таблица цветов и исходные цвета могут оставить часть или всё изображение прежним; это не доказательство ошибки команды.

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
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
