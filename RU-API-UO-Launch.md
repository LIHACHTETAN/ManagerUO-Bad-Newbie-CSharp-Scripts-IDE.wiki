[Українська](API-UO-Launch) · [Русский](RU-API-UO-Launch) · [English](EN-API-UO-Launch) · [Deutsch](DE-API-UO-Launch) · [Français](FR-API-UO-Launch) · [Italiano](IT-API-UO-Launch) · [Español](ES-API-UO-Launch) · [繁體中文](ZH-TW-API-UO-Launch) · [日本語](JA-API-UO-Launch) · [한국어](KO-API-UO-Launch)

# UO.Launch

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.Launch(object? arg0);
int UO.Launch(object? arg0, object? arg1);
int UO.Launch(object? arg0, object? arg1, object? arg2);
int UO.Launch(object? arg0, object? arg1, object? arg2, object? arg3);
```

## Параметры

- `file` — Обязательный путь/имя программы или документа; преобразуется в текст, крайние пробелы удаляются. Пустое значение даёт 0 и сообщение об ошибке. Для точного выбора программы используйте полный путь; внешние кавычки к самому file добавлять не нужно.
- `workingDirectory` — Необязательная рабочая папка процесса. При пропуске или пустой строке берётся папка текущего скрипта. Если у runtime нет такой папки, bridge использует текущую рабочую папку клиента. Это не всегда папка игры или EXE клиента.
- `hidden` — Необязательное логическое значение, по умолчанию false. true отключает открытие через оболочку ОС и запрашивает запуск без окна консоли; нужен исполняемый файл. false разрешает ассоциации документов. Сама GUI-программа всё равно может показать своё окно.

## Возвращает

int: 1 (true), если Process.Start вернул объект процесса; иначе 0 (false). В C# проверяйте result == 1 либо result != 0; int нельзя напрямую сравнивать с true. Это не PID, не код завершения и не подтверждение выполнения работы. При исключении выводится ошибка и возвращается 0. При открытии документа через уже работающую программу ОС иногда не возвращает новый процесс: 0 в таком случае не доказывает, что документ не открылся.

## Поведение

- Допустимы только перегрузки от одного до четырёх аргументов в указанном порядке. Чтобы задать hidden и оставить рабочую папку по умолчанию, передайте пустую строку третьим аргументом. Преобразования file/parameters/workingDirectory в текст не проверяют существование файла заранее.
- Папка по умолчанию определяется текущим исполняемым скриптом. При hidden=true относительный путь программы сначала проверяется относительно workingDirectory. Поиск неполного имени ОС и ассоциации зависят от системы; полный путь устраняет неоднозначность. Если рабочая папка или программа недоступны, запуск может завершиться ошибкой.
- Внешний процесс работает независимо. Launch не ждёт его завершения, не читает stdout/stderr и не завершает его при остановке скрипта. true для hidden — запрос способа запуска, а не гарантия невидимости любых окон. Объект Process после запроса освобождается; сама запущенная программа продолжает работать.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Открыть готовый отчёт о добыче — прямой скрипт

**Параметры и ход выполнения:**

- Положите существующий loot-report.txt рядом со скриптом. ОС открывает его приложением, назначенным для .txt. Main возвращает результат запроса Launch, а не содержимое отчёта и не подтверждение его прочтения.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

### 2. Передать редактору путь с пробелами — функция сценария

**Параметры и ход выполнения:**

- Папка и отчёт должны существовать; замените их своими. Chr(34) заключает полный путь отчёта в двойные кавычки внутри arguments. notepad.exe должен быть доступен системе. false разрешает обычное окно редактора.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3. Подготовить список локальных журналов без окна консоли — класс сценария

**Параметры и ход выполнения:**

- Пример для Windows запускает встроенную cmd.exe. В папке скрипта создаётся или перезаписывается log-files.txt со списком *.log. Пустой третий аргумент сохраняет папку скрипта, true скрывает консоль. true из Main означает только запуск: файл может быть ещё не готов, а отсутствие *.log или ошибка утилиты не меняют уже полученный результат Launch.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
