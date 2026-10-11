[Українська](API-UO-UOSayColor) · [Русский](RU-API-UO-UOSayColor) · [English](EN-API-UO-UOSayColor) · [Deutsch](DE-API-UO-UOSayColor) · [Français](FR-API-UO-UOSayColor) · [Italiano](IT-API-UO-UOSayColor) · [Español](ES-API-UO-UOSayColor) · [繁體中文](ZH-TW-API-UO-UOSayColor) · [日本語](JA-API-UO-UOSayColor) · [한국어](KO-API-UO-UOSayColor)

# UO.UOSayColor

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.UOSayColor(object? arg0, object? arg1);
```

Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.

## Параметры

- `Color` — UO hue, не RGB. Число или hex-строка; мост использует младшие 16 бит. Не путайте с graphic/type. 0x0044 в примере — выбранный hue. Для версии протокола 2.0.0 и новее клиент отправляет Unicode speech; для более старой — ASCII speech. Имя SayU не принуждает старый протокол к Unicode. Без явного цвета берётся SpeechHue профиля; 0xFFFF в UO.UOSayColor также выбирает этот цвет. Текст на сервер отправляется, но скрипт не выполняет его как код.

## Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

## Поведение

- Для версии протокола 2.0.0 и новее клиент отправляет Unicode speech; для более старой — ASCII speech. Имя SayU не принуждает старый протокол к Unicode. Без явного цвета берётся SpeechHue профиля; 0xFFFF в UO.UOSayColor также выбирает этот цвет. Текст на сервер отправляется, но скрипт не выполняет его как код.
- [UO.Print](RU-API-UO-Print) · [UO.CharPrint](RU-API-UO-CharPrint) · [UO.Say](RU-API-UO-Say) · [UO.ConColor](RU-API-UO-ConColor)

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Обратиться к банкиру — прямой скрипт

**Параметры и ход выполнения:**

- Connected проверяется до отправки. bank — одна строка речи, а не имя API. Для открытия банка обычно нужен подходящий NPC поблизости; если сервер использует другую фразу, замените её.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Команда выбранному по имени питомцу — функция сценария

**Параметры и ход выполнения:**

- petName — имя вашего питомца, здесь Shadow. Из него составляется одна строка Shadow follow me. Это приказ питомцу следовать за вами, а не UO.Follow, которая двигает вашего персонажа.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Попросить банк только при перегрузе — класс сценария

**Параметры и ход выполнения:**

- RequestBankIfHeavy проверяет подключение и достоверный положительный максимум веса. Только при перегрузе отправляет bank и возвращает 1 как признак отправленного запроса. 0 — запрос не отправлен. Этот результат принадлежит помощнику, а не команде речи.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
