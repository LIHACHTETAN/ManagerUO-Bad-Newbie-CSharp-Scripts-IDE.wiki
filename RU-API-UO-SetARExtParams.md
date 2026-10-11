[Українська](API-UO-SetARExtParams) · [Русский](RU-API-UO-SetARExtParams) · [English](EN-API-UO-SetARExtParams) · [Deutsch](DE-API-UO-SetARExtParams) · [Français](FR-API-UO-SetARExtParams) · [Italiano](IT-API-UO-SetARExtParams) · [Español](ES-API-UO-SetARExtParams) · [繁體中文](ZH-TW-API-UO-SetARExtParams) · [日本語](JA-API-UO-SetARExtParams) · [한국어](KO-API-UO-SetARExtParams)

# UO.SetARExtParams

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

Задаёт сервер из списка шардов и персонажа для последующего входа. Полезно, когда скрипт должен переподключиться определённым персонажем того же аккаунта.

## Параметры

- `ShardName` — Необязательное отображаемое имя сервера из списка входа, не IP и не порт. Пустое или пропущенное значение берёт текущий ShardName. Пробелы по краям удаляются.
- `CharName` — Необязательное имя существующего персонажа аккаунта. Пустое или пропущенное значение берёт имя self, если оно известно. Это имя, не номер слота и не serial; непустое имя имеет приоритет над слотом профиля.
- `UseAtEveryConnect` — Необязательный флаг: false/0 по умолчанию — одноразовый выбор; true/1 или другое ненулевое целое — сохранять выбор для дальнейших входов в этом сеансе.

## Возвращает

void — значения нет. Это настройка следующего входа, а не подтверждение подключения или существования персонажа.

## Поведение

- В менеджере одноразовые имена сохраняются через неудачные сетевые попытки и расходуются только после входа в мир. Следующее подключение возвращается к настройкам профиля. Постоянный выбор действует до новой настройки или завершения владельца сеанса; файл профиля менеджера не переписывается. Новая настройка во время входа относится к следующему входу и не теряется при завершении текущего.
- В отдельном графическом клиенте сервер сохраняется как LastServerName, персонаж — через LastCharacterManager. После успешного входа персонаж также становится последним использованным: одноразовость не означает автоматического возврата к прежнему персонажу. Постоянный override живёт в текущем процессе.
- Сама команда не включает автореконнект и не разрывает связь. Для этого отдельно используют SetARStatus, Connect и Disconnect. Имена должны присутствовать в списках сервера, сравнение не учитывает регистр. Если в менеджере отключён автоматический вход персонажем, остаётся ручной выбор. Офлайн имя self может быть неизвестно: указывайте имена явно. Команда не меняет аккаунт, пароль, IP, порт и Encryption; пустые значения без доступного текущего имени не очищают ранее заданный выбор.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. SetARExtParams — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Первый пример работает только онлайн. Две пустые строки берут текущие имена; true сохраняет их для повторных входов, SetARStatus(true) включает политику автореконнекта. Немедленного переподключения нет.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. SetARExtParams — 2 — функция сценария

**Параметры и ход выполнения:**

- Второй пример выбирает Example Character только если это имя есть в реальном GetCharsListForShard. Массив индексируется с 0; ToLowerInvariant сравнивает имена без учёта регистра. false означает один успешный вход, после настройки включается автореконнект и вызывается Disconnect. Замените имя на своё. При отсутствии имени связь сохраняется. Автопауза может задержать return до восстановления связи.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetARExtParams — 3 — класс сценария

**Параметры и ход выполнения:**

- Третий пример запускают из работающего офлайн-скрипта. Явно заданы Example Shard и Example Character; замените их реальными именами. true сохраняет выбор, false в SetARStatus отключает автоматические повторы, Connect запрашивает один вход. Нужны сохранённые реквизиты аккаунта. Connect не ждёт готовности мира; автоматически приостановленный скрипт не дойдёт до этих строк без возобновления.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
