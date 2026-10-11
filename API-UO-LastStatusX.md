[Українська](API-UO-LastStatusX) · [Русский](RU-API-UO-LastStatusX) · [English](EN-API-UO-LastStatusX) · [Deutsch](DE-API-UO-LastStatusX) · [Français](FR-API-UO-LastStatusX) · [Italiano](IT-API-UO-LastStatusX) · [Español](ES-API-UO-LastStatusX) · [繁體中文](ZH-TW-API-UO-LastStatusX) · [日本語](JA-API-UO-LastStatusX) · [한국어](KO-API-UO-LastStatusX)

# UO.LastStatusX

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.LastStatusX();
```

Повертає збережену координату X об'єкта останнього прийнятого статусу.

## Параметри

Параметрів немає.

## Повернене значення

int - збережена координата X, не піксель вікна статусу і не bool. До першого статусу або після очищення світу – 0; сама координата 0 теж допустима. Перевірте UO.LastStatus() для відсутності запису.

## Поведінка

- Без параметрів. Читання не надсилає пакети, не відкриває вікно і не чекає відповіді. UO.GetStatus(id), RequestStats і UpdateObject лише запитують дані: відправка не змінює LastStatus.
- Прийнятий пакет 0x11 зберігає serial та відомі клієнту X/Y разом у World для всіх скриптів. Невідомий/знищений об'єкт та неповний базовий пакет не замінюють запис. Наступні пакети інших об'єктів можуть замінити.
- X/Y - знімок Entity на момент отримання, а не поточна позиція. Для mobile це світові клітини; для предмета всередині контейнера можуть бути координати вмісту. Пакет статусу сам не передає X/Y. Переміщення/видалення об'єкта після прийому не змінює знімок; World.Clear скидає його. Для поточних координат існуючого об'єкта використовуйте GetX/GetY.
- Окремі дзвінки не утворюють атомарний знімок; сервер може оновити запис між ними. Рівність serial не доводить нову відповідь саме на ваш запит. laststatus без дужок - живе вбудоване значення, якщо скрипт не перевизначив його змінною; UO.LastStatus() - зареєстрована функція.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати останнє значення — прямий скрипт

**Параметри та порядок виконання:**

- Значення читається один раз. Для serial HEX зберігає зручний шістнадцятковий запис; для координати Convert. ToString виводить число. Виклик не вибирає об'єкт.

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

### 2. Запросити статус та прочитати відомі дані – функція сценарію

**Параметри та порядок виконання:**

- subject - serial self. 500 — пауза в мілісекундах, вибрана лише для прикладу. Вона не гарантує відповіді: показано поточний запис, який міг залишитися старим або належати іншому об'єкту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повний помічник ReadSavedStatus - клас сценарію

**Параметри та порядок виконання:**

- expectedId — serial, збережений у Main. Помічник повністю визначений нижче; -1 означає, що вибраного запису вже немає, і не є результатом самої команди. Перевірка до/після знижує ризик змішування об'єктів, але не гарантує атомарність при оновленнях того ж serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
