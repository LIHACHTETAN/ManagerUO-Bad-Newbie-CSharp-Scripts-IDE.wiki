[Українська](API-UO-Dress) · [Русский](RU-API-UO-Dress) · [English](EN-API-UO-Dress) · [Deutsch](DE-API-UO-Dress) · [Français](FR-API-UO-Dress) · [Italiano](IT-API-UO-Dress) · [Español](ES-API-UO-Dress) · [繁體中文](ZH-TW-API-UO-Dress) · [日本語](JA-API-UO-Dress) · [한국어](KO-API-UO-Dress)

# UO.Dress

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Dress(object? arg0);
```

Восстанавливает ранее сохранённый именованный набор одежды.

## Параметры

- `name` — Строковое имя набора, например "travel" или "battle". Имена нечувствительны к регистру. Наборы одежды и оружия хранятся отдельно: одинаковое имя допустимо в обоих. Это не ID вещи и не имя файла. Только SetDress допускает отсутствие имени: тогда записывается отдельный набор для DressSavedSet/EquipDressSet.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; не присваивайте результат и не сравнивайте его с true. Сохранение и удаление меняют запись, а не экипировку.

## Поведение

- Одежда: слои 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Оружие: только 1 и 2. Волосы, борода, рюкзак, животное и банк в эти наборы не входят.
- Записываются конкретные serial уже загруженных вещей в своих слоях. Повторное сохранение того же имени заменяет запись. Пустые слои тоже имеют смысл: при восстановлении соответствующий занятый слой будет освобождён в собственный рюкзак. Поэтому сохранённый полностью пустой набор снимает вещи своих слоёв.
- Набор хранится в состоянии runtime. Сам вызов не создаёт файл и не гарантирует перенос набора в другой профиль или новый runtime. Сначала сохраните нужный набор в используемом состоянии. Загрузка/сохранение общего состояния клиента — отдельный механизм.
- Точное совпадение текущего и сохранённого ID пропускается, без повторного use/поднятия. Исчезнувшая вещь не заменяется похожим type. Ошибка одной операции не отменяет успешные и не мешает попыткам остальных; автоматического отката нет. Нужны соединение и загруженные вещи. При снятии используется настоящий рюкзак.
- UO.Set("equipfordress", 0) выбирает запрос использования предмета (исходный режим); ненулевое значение — pickup/equip. Нужный wearable-слой проверяется в обоих режимах. Уже надетая вещь не переключается повторным использованием. DressSpeed действует после принятого запроса, снятие дополнительно соблюдает DropDelay.
- Dress и Arm возвращают void даже при отказе. Сообщение о принятии запросов не означает подтверждения сервером. Для продолжения, зависящего от надевания, проверяйте фактические слои с ограниченным ожиданием.
- [UO.SetDress](RU-API-UO-SetDress) · [UO.Dress](RU-API-UO-Dress) · [UO.DressSavedSet](RU-API-UO-DressSavedSet) · [UO.SetArm](RU-API-UO-SetArm) · [UO.Arm](RU-API-UO-Arm) · [UO.DressSpeed](RU-API-UO-DressSpeed)

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямое использование — прямой скрипт

**Параметры и ход выполнения:**

- Нужный набор должен быть сохранён ранее в том же состоянии runtime. Не вызывайте SetDress/SetArm непосредственно перед каждым восстановлением: это перепишет цель текущими вещами.

```csharp
UO.Dress("travel");
```

### 2. Имена и режим запроса — функция сценария

**Параметры и ход выполнения:**

- Ненулевой equipfordress выбирает pickup/equip; 350 — миллисекунды DressSpeed. Эти настройки остаются в runtime после примера. Снятие и надевание решает сервер.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

### 3. Полный вспомогательный сценарий — класс сценария

**Параметры и ход выполнения:**

- lasttarget — ID вещи, которая должна входить в заранее сохранённый набор. Контрольный слой 3 означает обувь, 1 — правую руку. AwaitSlot делает до 20 проверок с паузой 100 мс и не повторяет команду. Это подтверждает только выбранную вещь, не весь набор.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Dress("travel");
        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
