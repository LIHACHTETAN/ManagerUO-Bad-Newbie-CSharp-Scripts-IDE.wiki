[Українська](API-UO-ConsoleEntryReply) · [Русский](RU-API-UO-ConsoleEntryReply) · [English](EN-API-UO-ConsoleEntryReply) · [Deutsch](DE-API-UO-ConsoleEntryReply) · [Français](FR-API-UO-ConsoleEntryReply) · [Italiano](IT-API-UO-ConsoleEntryReply) · [Español](ES-API-UO-ConsoleEntryReply) · [繁體中文](ZH-TW-API-UO-ConsoleEntryReply) · [日本語](JA-API-UO-ConsoleEntryReply) · [한국어](KO-API-UO-ConsoleEntryReply)

# UO.ConsoleEntryReply

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ConsoleEntryReply(object? arg0);
```

Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.

## Параметры

- `Text` — Значение, преобразуемое в строку. Пустая строка отправляется как пустой ответ.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Обе команды направляются в ReplyServerPrompt. Тип пакета ASCII/Unicode выбирается по сохранённому состоянию server prompt; имя команды не принуждает отдельную кодировку. При отсутствии активного prompt менеджер не отправляет ответ.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Ответ на prompt — прямой скрипт

**Параметры и ход выполнения:**

- Отправка относится к текущему серверному запросу ввода.

```csharp
UO.ConsoleEntryReply("reply");
```

### 2. Пустой ответ — функция сценария

**Параметры и ход выполнения:**

- Пустой текст передаётся менеджеру как пустой ответ.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

### 3. Ответ из переменной — класс сценария

**Параметры и ход выполнения:**

- Имя переменной не влияет на выбранный формат server prompt.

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```
