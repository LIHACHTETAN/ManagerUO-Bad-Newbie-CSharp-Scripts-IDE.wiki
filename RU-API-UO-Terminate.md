[Українська](API-UO-Terminate) · [Русский](RU-API-UO-Terminate) · [English](EN-API-UO-Terminate) · [Deutsch](DE-API-UO-Terminate) · [Français](FR-API-UO-Terminate) · [Italiano](IT-API-UO-Terminate) · [Español](ES-API-UO-Terminate) · [繁體中文](ZH-TW-API-UO-Terminate) · [日本語](JA-API-UO-Terminate) · [한국어](KO-API-UO-Terminate)

# UO.Terminate

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Terminate();
void UO.Terminate(object? arg0);
```

## Параметры

- `subrutineName` — Необязательная строка: имя запущенной процедуры, например Harvest; либо точный ключ из каталога, например harvest.csx::Main. Регистр не важен. "all" означает остановку всех и равнозначен UO.TerminateAll(). Пустая строка, как и отсутствие аргумента, выбирает последнюю запущенную процедуру. Неизвестное непустое имя ничего не останавливает.

## Возвращает

void: команда не возвращает число и не ожидает завершения рабочего потока. Она немедленно запрашивает отмену. Исполнение прекращается на ближайшей проверке отмены; паузы, точки останова и встроенные ожидания прерываются. Серверные действия, уже отправленные до отмены, не откатываются.

## Поведение

- UO.Terminate() выбирает процедуру по порядку запуска, а не по имени, строке редактора, времени последнего действия или порядку отображения. Поставленная на паузу процедура также считается запущенной.
- Очищается принадлежащий этому запуску локальный прицел и отменяется оставшийся автоматический маршрут. Отмена движения выполняется на игровом потоке; если маршрут уже заменён другим запуском или пользователем, прежний владелец его не останавливает. Отправленные серверу шаги не отзываются.
- Команда остаётся доступной при включённой настройке одного одновременного запуска. Отменённая процедура освобождает место только после очистки своего рабочего потока; до этого новый запуск пропускается.
- При остановке по имени также отменяются соответствующие отложенные запуски. Завершённые процедуры не изменяются. Об отсутствии подходящего запуска клиент сообщает в статусе. Зависший вызов стороннего нативного плагина, который не поддерживает отмену, нельзя безопасно прервать принудительным уничтожением потока.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Остановить харвест по имени, оставив остальные процедуры — прямой скрипт

**Параметры и ход выполнения:**

- Единственный параметр subrutineName получает значение procedureName, то есть строку Harvest.
- Все одновременно запущенные процедуры с именем Harvest получают отмену, в том числе из разных файлов. Процедура с другим именем, например Heal, продолжает работу.
- Print сообщает об отправке запроса отмены, а не подтверждает завершение всех потоков. Этот служебный метод должен иметь возможность запуститься; при включённом запрете параллельных процедур используйте ту же UO.Terminate("Harvest") напрямую в командном макросе.

```csharp
var procedureName = "Harvest";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for Harvest");
```

### 2. Выбрать Main только из определённого файла — функция сценария

**Параметры и ход выполнения:**

- Параметр subrutineName получает полный ключ harvest.csx::Main: имя файла относительно Autoload, две двоеточия и имя процедуры.
- Замените примерный ключ точным ключом вашей процедуры. Для второго одноимённого объявления каталог может содержать суффикс #2.
- Такой ключ не совпадает с heal.csx::Main: другой файл остаётся запущенным. Если ключ не найден, случайная процедура не выбирается.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

### 3. Совместимая консольная форма через Exec — класс сценария

**Параметры и ход выполнения:**

- UO.Exec получает один строковый параметр command. Внутри строки terminate — команда, а Harvest — её единственный аргумент с именем процедуры.
- Это тот же запрос остановки, что UO.Terminate("Harvest"). В игровом чате со стандартным префиксом используется ,terminate Harvest.
- Не добавляйте имя файла вместо имени процедуры без разделителя ::; для точного выбора используйте форму предыдущего примера.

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
        var command = "terminate Harvest";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

### 4. Остановить последний запуск при низком здоровье — прямой скрипт

**Параметры и ход выполнения:**

- Форма без аргументов выбирает последний запущенный скрипт, включая поставленный на паузу. Это политика примера, а не обязательная реакция на низкое здоровье; сообщение выводится до запроса отмены.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```
