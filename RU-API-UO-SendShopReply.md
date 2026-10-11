[Українська](API-UO-SendShopReply) · [Русский](RU-API-UO-SendShopReply) · [English](EN-API-UO-SendShopReply) · [Deutsch](DE-API-UO-SendShopReply) · [Français](FR-API-UO-SendShopReply) · [Italiano](IT-API-UO-SendShopReply) · [Español](ES-API-UO-SendShopReply) · [繁體中文](ZH-TW-API-UO-SendShopReply) · [日本語](JA-API-UO-SendShopReply) · [한국어](KO-API-UO-SendShopReply)

# UO.SendShopReply

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SendShopReply(object? arg0);
```

Отправляет выбор товаров последнему активному предложению NPC-продавца. Направление сделки определяется предложением: покупка у NPC или продажа ему.

## Параметры

- `reply` — Строка: "serial:quantity"; несколько позиций разделяются |, ; или запятой. Вместо : допустим =. Serial — ID позиции из GetShopList, десятичный или 0x, не graphic и не ID продавца. Quantity — положительное целое число единиц, не число стопок; без него берётся 1. "accept" без учёта регистра или "1" подтверждает черновик окна; пустая строка отменяет сделку пустым ответом.

## Возвращает

void — возвращаемого значения нет: ни true/false, ни сумма, ни подтверждение покупки. Сервер решает, допустима ли сделка. После отправки проверьте обновлённые предметы, золото или сообщение сервера.

## Поведение

- Сначала обычным игровым действием откройте покупку или продажу у нужного NPC и дождитесь предложения сервера. Эти команды сами не ищут продавца, не открывают торговлю, не задают цену личному vendor и не переносят вещи между сундуками. ID продавца параметром не передаётся: при нескольких предложениях используется последнее.
- В менеджере предложение хранится в игровом сеансе. Закрытие графического клиента сохраняет предложение и черновик, открытие восстанавливает окно. Закрытие самого магазина, ответ, закрытие сервером или разрыв соединения убирают предложение. Автопокупка/автопродажа Bad Newbie может обработать его раньше скрипта.
- Чтение не отправляет запросов серверу. Это снимок уже полученного предложения, не гарантия текущего запаса NPC. Поле количества отражает единицы, а не число строк/стопок. ArrayLength(rows) считает позиции. Цены здесь читает GetShopList; SendShopReply не принимает цену.
- Явный список заменяет черновик, не прибавляется к нему. Повтор одного serial суммирует количество; итог ограничен полным количеством позиции в предложении. Неизвестный serial, неверное или неположительное количество отклоняют весь ответ до отправки, сохраняя предложение. При отсутствии предложения SendShopReply сообщает об ошибке. Строка "0" не является командой отмены; используйте "".

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Выбрать до трёх единиц первой позиции — прямой скрипт

**Параметры и ход выполнения:**

- Выбираются до 3 единиц первой позиции; serial не захардкожен. Для предложения покупки это покупка, для предложения продажи — продажа. Проверьте, какое предложение вы открыли.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2. Выбрать по одной позиции в пределах бюджета — функция сценария

**Параметры и ход выполнения:**

- Только для предложения ПОКУПКИ: бюджет 30, тип 0x0E21. Из каждой подходящей позиции выбирается одна единица, если цена положительная и укладывается в оставшийся бюджет. Строка объединяется через |; один SendShopReply отправляет весь выбор.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

### 3. Подтвердить черновик окна — класс сценария

**Параметры и ход выполнения:**

- Предварительно выберите количества в окне магазина. "accept" отправляет именно этот черновик; после закрытия игрового окна он сохраняется. Если ничего не выбрано, отправится пустой ответ. "1" — синоним подтверждения, не serial предмета.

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
        UO.SendShopReply("accept");
        return null;
    }
}
```

### 4. Отменить предложение — прямой скрипт

**Параметры и ход выполнения:**

- Пустая строка отправляет пустой ответ и закрывает активное предложение. Проверка GetShopList избегает вызова при отсутствии товаров, но пустое предложение отдельно от отсутствующего она не различает.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](RU-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
