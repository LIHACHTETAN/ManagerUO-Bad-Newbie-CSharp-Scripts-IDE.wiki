[Українська](API-UO-GumpAutoTextEntry) · [Русский](RU-API-UO-GumpAutoTextEntry) · [English](EN-API-UO-GumpAutoTextEntry) · [Deutsch](DE-API-UO-GumpAutoTextEntry) · [Français](FR-API-UO-GumpAutoTextEntry) · [Italiano](IT-API-UO-GumpAutoTextEntry) · [Español](ES-API-UO-GumpAutoTextEntry) · [繁體中文](ZH-TW-API-UO-GumpAutoTextEntry) · [日本語](JA-API-UO-GumpAutoTextEntry) · [한국어](KO-API-UO-GumpAutoTextEntry)

# UO.GumpAutoTextEntry

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.GumpAutoTextEntry(object? arg0, object? arg1);
```

Однократно задаёт значение элемента в первом подходящем серверном гампе; если элемента ещё нет, сохраняет ожидание.

## Параметры

- `TextEntryID` — int — точный ID элемента соответствующего типа. Это не индекс, не GumpID и не serial окна; 0 является обычным ID, без подстановки первого элемента.
- `Value` — string — текст поля, включая пустую строку для очистки. Ограничения длины и допустимых символов самого поля сохраняются.

## Возвращает

void — ничего не возвращает: ни успех, ни новое значение, ни подтверждение сервера.

## Поведение

- Сначала проверяет существующие окна в текущем порядке интерфейса, затем новые или обновлённые серверные разметки. Срабатывает один раз на первом совпадении типа и ID. Для конкретного окна используйте NumGump* с индексом.
- Все ожидающие поля применяются до автоматических ответов кнопками. Повтор того же типа и ID в одном скрипте заменяет ещё не выполненное значение. Лимит — 1024 ожидающих поля клиента; превышение вызывает ошибку скрипта.
- Обычное завершение процедуры сохраняет ожидание. Отмена владельца или Terminate с его именем удаляет его ожидания; TerminateAll удаляет все, включая оставшиеся после завершения процедур. Смена мира очищает очередь. Ожидания не сохраняются в профиль.
- Ограниченный полем текст может быть сокращён или отклонён; найденный элемент всё равно расходует одноразовое действие. Команда не отправляет ответ кнопки и не ждёт сервер. Для проверки используйте GetGumpInfo/NumGumpTextEntry.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Немедленное заполнение — прямой скрипт

**Параметры и ход выполнения:**

- Первый параметр 33 — пример ID нужного элемента; замените его реальным ID из InfoGump. Второй — устанавливаемое значение. Если элемента нет, действие остаётся ожидающим.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

### 2. Заполнение до открытия — функция сценария

**Параметры и ход выполнения:**

- 33 — ID элемента, 100 — пример ButtonID подтверждения, 0x40001234 — serial объекта, открывающего форму. Замените все три значения своими. Поле заполнится до ответа, даже если окно пришло позже.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Замена ожидающего значения — класс сценария

**Параметры и ход выполнения:**

- Оба вызова используют ID 33. Если элемент ещё не появился, действует последнее значение. Если окно уже открыто, оба изменения выполняются сразу по порядку.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```
