[Українська](API-UO-SetScriptName) · [Русский](RU-API-UO-SetScriptName) · [English](EN-API-UO-SetScriptName) · [Deutsch](DE-API-UO-SetScriptName) · [Français](FR-API-UO-SetScriptName) · [Italiano](IT-API-UO-SetScriptName) · [Español](ES-API-UO-SetScriptName) · [繁體中文](ZH-TW-API-UO-SetScriptName) · [日本語](JA-API-UO-SetScriptName) · [한국어](KO-API-UO-SetScriptName)

# UO.SetScriptName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetScriptName(object? arg0, object? arg1);
```

Змінює ім'я одного активного запуску. Допомагає розрізняти завдання в списку і через GetScriptName.

## Параметри

- `ScriptIndex` — Обов'язковий ScriptIndex — поточний індекс запуску: 0 позначає перший, далі 1, 2… Отримуйте його через GetScriptsList; це не serial, ім'я файлу і не результат StartScript. Негативний/відсутній індекс нічого не змінює.
- `Value` — Обов'язковий Value — нове ім'я, яке перетворюється на рядок. Прогалини допустимі; порожній рядок також допустимий. Це підпис поточного запуску, а не нове ім'я файлу чи процедури у вихідному коді.

## Повернене значення

void — значення, що повертається, немає. Не порівнюйте дзвінок з true/1. Стан перевіряйте окремим читанням GetScriptState; результат такого читання - "0" (немає запуску), "1" (працює), "2" (пауза).

## Поведінка

- Працює лише із запусками поточного сеансу. Відкрита вкладка без виконання не є активним запуском. Зупинка не видаляє вихідний файл і не вимикає з'єднання з сервером.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Дати задачі зрозуміле ім'я - прямий скрипт

**Параметри та порядок виконання:**

- MineOre шукається в активних запусках, Mining - новий підпис. Імена всередині лапок придумані користувачем і можуть бути замінені.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.SetScriptName(index, "Mining");
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Розрізнити завдання з різних файлів – функція сценарію

**Параметри та порядок виконання:**

- Замініть wantedPath своїм абсолютним шляхом. Змінюється підпис першого активного запуску файлу, а файл на диску залишається на попередньому місці.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
    var index = FindFileRun(wantedPath);
    if (Truth(index >= 0))
    {
        UO.SetScriptName(index, "Worker A");
    }

    return null;
}

dynamic FindFileRun(dynamic wantedPath)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
        {
            return index;
        }
    }

    return -1;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
```

### 3. Додати стан у підпис - клас сценарію

**Параметри та порядок виконання:**

- GetScriptState = 2 додає текст paused до імені. Це одноразовий підпис: він не оновлюється автоматично після продовження і не керує паузою.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.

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
        var index = FindNamedRun("Mining");
        if (Truth(index >= 0))
        {
            var newName = "Mining";
            if (Truth(UO.GetScriptState(index) == 2))
            {
                newName = "Mining (paused)";
            }

            UO.SetScriptName(index, newName);
        }

        return null;
    }

    dynamic FindNamedRun(dynamic wanted)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(UO.GetScriptName(index) == wanted))
            {
                return index;
            }
        }

        return -1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
