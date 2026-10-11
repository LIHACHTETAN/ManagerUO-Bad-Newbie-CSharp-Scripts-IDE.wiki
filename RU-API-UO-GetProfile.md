[Українська](API-UO-GetProfile) · [Русский](RU-API-UO-GetProfile) · [English](EN-API-UO-GetProfile) · [Deutsch](DE-API-UO-GetProfile) · [Français](FR-API-UO-GetProfile) · [Italiano](IT-API-UO-GetProfile) · [Español](ES-API-UO-GetProfile) · [繁體中文](ZH-TW-API-UO-GetProfile) · [日本語](JA-API-UO-GetProfile) · [한국어](KO-API-UO-GetProfile)

# UO.GetProfile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
string UO.GetProfile(object? arg0);
```

Читает публичное описание персонажа, которое сервер присылает для окна Profile. Полезно для чтения заметок или поиска текста в описании выбранного персонажа. Это не настройки профиля менеджера.

## Параметры

- `serial` — Serial персонажа: число, строка с ID 0x… либо объектный селектор, например "self" или "lasttarget". Это не тип тела, не имя файла и не профиль менеджера.

## Возвращает

string — текст основного описания, без заголовка и подписи. Пустое описание законно; пустой результат также возможен при отсутствии ответа за 3 секунды. Это не true/false. Запрос посылается при каждом вызове; если описание уже сохранено в сеансе, оно возвращается сразу, включая черновик открытого окна. Это не гарантия свежего ответа сервера.

## Поведение

- Описание и его черновик принадлежат сеансу. Закрытие игрового окна сохраняет их без публикации, открытие восстанавливает окно Profile. Явное закрытие собственного Profile отправляет изменённый текст один раз; чужой текст не отправляется. Новый ответ сервера заменяет старые данные, разрыв соединения их очищает. GetProfile сам ничего не редактирует.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямое применение — прямой скрипт

**Параметры и ход выполнения:**

- "self" — описание своего персонажа; не конфигурация аккаунта. Выводится текст, полученный от сервера или уже сохранённый в сеансе.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Игровое условие — функция сценария

**Параметры и ход выполнения:**

- Нужен существующий lasttarget. FindText ищет регистрозависимое слово "Healer" в произвольном тексте. При совпадении AddObject сохраняет выбранный serial под именем healerNote. Это заметка пользователя, не доказательство профессии NPC.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Вся функция HasPublicNote приведена ниже. Проверяет существование объекта и подстроку, возвращает true/false. "Guild" — демонстрационный текст; пустой ответ не подтверждает отсутствие такой записи на сервере.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```
