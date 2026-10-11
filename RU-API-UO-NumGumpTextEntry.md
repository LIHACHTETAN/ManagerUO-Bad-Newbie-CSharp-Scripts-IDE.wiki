[Українська](API-UO-NumGumpTextEntry) · [Русский](RU-API-UO-NumGumpTextEntry) · [English](EN-API-UO-NumGumpTextEntry) · [Deutsch](DE-API-UO-NumGumpTextEntry) · [Français](FR-API-UO-NumGumpTextEntry) · [Italiano](IT-API-UO-NumGumpTextEntry) · [Español](ES-API-UO-NumGumpTextEntry) · [繁體中文](ZH-TW-API-UO-NumGumpTextEntry) · [日本語](JA-API-UO-NumGumpTextEntry) · [한국어](KO-API-UO-NumGumpTextEntry)

# UO.NumGumpTextEntry

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.NumGumpTextEntry(object? arg0, object? arg1, object? arg2);
```

Устанавливает текст поля ввода в серверном гампе по индексу.

## Параметры

- `GumpIndex` — Обязательный int — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.
- `TextEntryID` — int — точный ID элемента из описания гампа. Это не порядковый номер элемента; отсутствующий ID не заменяется индексом.
- `Value` — string — новый текст. Пустая строка очищает поле; ограничения длины/символов самого поля сохраняются.

## Возвращает

int (bool) — 1, если нужный элемент найден и его итоговое значение соответствует заданному; 0 при недействительном индексе, отсутствии ID/типа элемента или если поле не приняло точное значение. Повторная установка уже заданного значения также успешна.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

## Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Меняет локальное состояние. Поля и отмеченные переключатели отправляются с последующим ответом кнопки.
- Выбор радиокнопки снимает выбор соседней радиокнопки той же группы; обычные флажки независимы.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Установить значение и проверить результат — прямой скрипт

**Параметры и ход выполнения:**

- 0 — индекс окна; 33 — точный TextEntryID; '500' — новое значение. Замените 33 ID из своего гампа.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Очистить значение — функция сценария

**Параметры и ход выполнения:**

- '' очищает поле или снимает отметку. Возвращается успех изменения, а не новое значение поля.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

### 3. Заполнить перед ответом — класс сценария

**Параметры и ход выполнения:**

- 100 — пример серверного ButtonID подтверждения; его нужно заменить ID вашего окна. 0 в SendGumpSelect(0,100) — индекс окна.
- Ответ может закрыть гамп и изменить индексы. sent означает локальную отправку, не подтверждённый сервером результат операции.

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
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
