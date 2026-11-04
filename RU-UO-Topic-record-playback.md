[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# Запись/воспроизведение

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Запись и повтор поддерживаемых действий. Состав записи и ограничения воспроизведения определяются реализацией команд.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| SetRec | [UO.SetRec](RU-UO-Topic-record-playback#uosetrec-1) |
| UseRec | [UO.UseRec](RU-UO-Topic-record-playback#uouserec-1) |

<a id="все-команды-темы"></a>
## Все команды темы

### Запись

[UO.SetRec](RU-UO-Topic-record-playback#uosetrec-1) · [UO.UseRec](RU-UO-Topic-record-playback#uouserec-1)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.SetRec

[Параметры, результат и все сценарии](RU-UO-Topic-record-playback#uosetrec-1)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[Параметры, результат и все сценарии](RU-UO-Topic-record-playback#uouserec-1)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

## Полное описание команд

---

<a name="uo-setrec"></a>
## UO.SetRec

[Українська](UO-Topic-record-playback#uosetrec-1) · [Русский](RU-UO-Topic-record-playback#uosetrec-1) · [English](EN-UO-Topic-record-playback#uosetrec-1) · [Deutsch](DE-UO-Topic-record-playback#uosetrec-1) · [Français](FR-UO-Topic-record-playback#uosetrec-1) · [Italiano](IT-UO-Topic-record-playback#uosetrec-1) · [Español](ES-UO-Topic-record-playback#uosetrec-1) · [繁體中文](ZH-TW-UO-Topic-record-playback#uosetrec-1) · [日本語](JA-UO-Topic-record-playback#uosetrec-1) · [한국어](KO-UO-Topic-record-playback#uosetrec-1)

<a name="uo-setrec-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetRec();
```

Готовит запись следующей legacy-команды UO.

<a name="uo-setrec-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-setrec-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-setrec-поведение"></a>
### Поведение

- ExecuteLegacyManualAlias очищает state.RecordedAction и задаёт recordNextLegacyAction=true. Следующий вызов того же legacy-dispatcher, кроме SetRec/UseRec, сериализует имя и аргументы до выполнения команды, затем снимает флаг.
- Это не запись всех действий мышью, любых UO getters или серверных событий. Повторяет только одну команду поддерживаемого legacy-dispatcher. Старое сохранение стирается сразу.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.
- Запись сохраняет виды аргументов int, double, string, рекурсивный Array и void. Другие Object записываются как текст ToString; живой объект/handle при повторе не восстанавливается.
- RecordedAction — общее состояние профиля, а recordNextLegacyAction/replayingLegacyAction — private-поля этого InjectionApiUO. Только этот экземпляр записывает свой следующий legacy-вызов. Другой скрипт может очистить или повторить общую запись, но не расходует флаг ожидания записи этого экземпляра.
- Зарегистрирована только SetRec() строго без аргументов. Она сразу очищает RecordedAction, поэтому remain() возвращает 0 до записи последующего legacy-действия этим экземпляром; включение ожидания записи само не создаёт сохранённое действие. remain() только читает и не расходует флаг ожидания.

<a name="uo-setrec-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-setrec-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SetRec");
UO.SetRec();
```

<a name="uo-setrec-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Готовит запись следующей legacy-команды UO.

```csharp
UO.SetRec();
UO.Light(15);
```

<a name="uo-setrec-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias очищает state.RecordedAction и задаёт recordNextLegacyAction=true. Следующий вызов того же legacy-dispatcher, кроме SetRec/UseRec, сериализует имя и аргументы до выполнения команды, затем снимает флаг.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

<a name="uo-setrec-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это не запись всех действий мышью, любых UO getters или серверных событий. Повторяет только одну команду поддерживаемого legacy-dispatcher. Старое сохранение стирается сразу.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrec-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-setrec-uosetrec--uosetrec"></a>
#### `UO.SetRec()` — `UO.SetRec()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-userec"></a>
## UO.UseRec

[Українська](UO-Topic-record-playback#uouserec-1) · [Русский](RU-UO-Topic-record-playback#uouserec-1) · [English](EN-UO-Topic-record-playback#uouserec-1) · [Deutsch](DE-UO-Topic-record-playback#uouserec-1) · [Français](FR-UO-Topic-record-playback#uouserec-1) · [Italiano](IT-UO-Topic-record-playback#uouserec-1) · [Español](ES-UO-Topic-record-playback#uouserec-1) · [繁體中文](ZH-TW-UO-Topic-record-playback#uouserec-1) · [日本語](JA-UO-Topic-record-playback#uouserec-1) · [한국어](KO-UO-Topic-record-playback#uouserec-1)

<a name="uo-userec-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.UseRec();
```

Повторяет сохранённую legacy-команду UO.

<a name="uo-userec-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-userec-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-userec-поведение"></a>
### Поведение

- TryDeserializeRecordedLegacyAction проверяет префикс YOKOREC1 и typed-аргументы. Нет/неверная запись — локальное сообщение, действия нет. Допустимая запись вызывает ExecuteLegacyManualAlias с сохранённым именем и аргументами.
- Флаг replayingLegacyAction защищает повтор от записи самого себя и сбрасывается `finally`, даже при ошибке. Запись не удаляется после повтора: UseRec можно вызывать снова. Имена/serial разрешаются согласно сохранённым типам и текущему миру.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.
- Запись сохраняет виды аргументов int, double, string, рекурсивный Array и void. Другие Object записываются как текст ToString; живой объект/handle при повторе не восстанавливается.
- RecordedAction — общее состояние профиля, а recordNextLegacyAction/replayingLegacyAction — private-поля этого InjectionApiUO. Только этот экземпляр записывает свой следующий legacy-вызов. Другой скрипт может очистить или повторить общую запись, но не расходует флаг ожидания записи этого экземпляра.

<a name="uo-userec-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-userec-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="uo-userec-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Повторяет сохранённую legacy-команду UO.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="uo-userec-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- TryDeserializeRecordedLegacyAction проверяет префикс YOKOREC1 и typed-аргументы. Нет/неверная запись — локальное сообщение, действия нет. Допустимая запись вызывает ExecuteLegacyManualAlias с сохранённым именем и аргументами.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

<a name="uo-userec-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Флаг replayingLegacyAction защищает повтор от записи самого себя и сбрасывается `finally`, даже при ошибке. Запись не удаляется после повтора: UseRec можно вызывать снова. Имена/serial разрешаются согласно сохранённым типам и текущему миру.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-userec-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-userec-uouserec--uouserec"></a>
#### `UO.UseRec()` — `UO.UseRec()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuotrydeserializerecordedlegacyaction): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "userec":

                    if (!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments))

                    {

                        if (bridge != null) SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.");

                        break;

                    }

                    replayingLegacyAction = true;

                    try

                    {

                        ExecuteLegacyManualAlias(recordedName, recordedArguments);

                    }

                    finally

                    {

                        replayingLegacyAction = false;

                    }

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
