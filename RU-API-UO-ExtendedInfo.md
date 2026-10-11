[Українська](API-UO-ExtendedInfo) · [Русский](RU-API-UO-ExtendedInfo) · [English](EN-API-UO-ExtendedInfo) · [Deutsch](DE-API-UO-ExtendedInfo) · [Français](FR-API-UO-ExtendedInfo) · [Italiano](IT-API-UO-ExtendedInfo) · [Español](ES-API-UO-ExtendedInfo) · [繁體中文](ZH-TW-API-UO-ExtendedInfo) · [日本語](JA-API-UO-ExtendedInfo) · [한국어](KO-API-UO-ExtendedInfo)

# UO.ExtendedInfo

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.ExtendedInfo();
```

Возвращает четыре поля текущей клиентской конфигурации соединения.

## Параметры

Параметров нет.

## Возвращает

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

## Поведение

- Порядок полей фиксирован. ClientPath и CurrentProfilePath — клиентские пути. GameServerAddress и GameServerPort читают глобальные Settings.GlobalSettings.IP/Port: это настроенный адрес, не проверка фактического peer менеджерской сессии. Список не содержит пароля и не запрашивает сведения у сервера. Пустые значения возможны до выбора профиля/соединения.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Вывести поля — прямой скрипт

**Параметры и ход выполнения:**

- Массив содержит смешанные типы, поэтому используется Convert.ToString.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Вывести адрес и порт — функция сценария

**Параметры и ход выполнения:**

- Индексы 2 и 3 — адрес и порт.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

### 3. Прочитать путь профиля — класс сценария

**Параметры и ход выполнения:**

- Индекс 1 — CurrentProfilePath, а не ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```
