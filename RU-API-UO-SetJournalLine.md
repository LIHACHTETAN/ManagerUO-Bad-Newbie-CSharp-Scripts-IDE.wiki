[Українська](API-UO-SetJournalLine) · [Русский](RU-API-UO-SetJournalLine) · [English](EN-API-UO-SetJournalLine) · [Deutsch](DE-API-UO-SetJournalLine) · [Français](FR-API-UO-SetJournalLine) · [Italiano](IT-API-UO-SetJournalLine) · [Español](ES-API-UO-SetJournalLine) · [繁體中文](ZH-TW-API-UO-SetJournalLine) · [日本語](JA-API-UO-SetJournalLine) · [한국어](KO-API-UO-SetJournalLine)

# UO.SetJournalLine

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetJournalLine(object? arg0);
void UO.SetJournalLine(object? arg0, object? arg1);
```

Изменяет текст строки; отдельная одноаргументная форма задаёт нижнюю границу поиска.

## Параметры

- `index` — Для формы (index,text): текущий индекс от 0, где 0 — новая строка. Для формы (index): количество пропускаемых старых строк от начала внутреннего буфера, не индекс Journal; 0 снимает ограничение. Отрицательная одноаргументная граница ограничивается 0.
- `StringIndex` — Имя index в совместимой двухаргументной регистрации: текущий индекс Journal от 0.
- `text` — Новый текст существующей строки, включая пустую строку. Обязателен в форме замены текста.
- `Text` — То же значение text в совместимой регистрации.

## Возвращает

void — нет возвращаемого значения. При неверном индексе двухаргументная форма ничего не меняет. Одноаргументная форма не изменяет текст.

## Поведение

- Замена локальная, серверу ничего не отправляется. Поля автора/времени сохраняются. Уже выбранный снимок текста остаётся прежним до повторного Journal или поиска.
- Одноаргументная граница — устаревшее расширение: число старых строк в текущем буфере; при вытеснении/удалении записей его смысл сдвигается. Для надёжной границы между действиями используйте InJournalBetweenTimes с Now().

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Пометить последнюю строку — прямой скрипт

**Параметры и ход выполнения:**

- 0 — новая строка; второй аргумент — её новый полный текст.
- Это меняет локальный буфер. Между чтением и записью могут приходить новые сообщения; индекс не является постоянным ID.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Заменить текст пустой строкой — функция сценария

**Параметры и ход выполнения:**

- Пустая строка заменяет текст, но не удаляет запись и её автора.
- Неверный индекс пропускается. exists может быть true даже при text="".

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

### 3. Снять ограничение поиска — класс сценария

**Параметры и ход выполнения:**

- Один аргумент 0 означает не пропускать старые строки; это другая форма команды.
- Поиск без ограничения и без учёта регистра. Никакой текст этой формой не заменяется.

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```
