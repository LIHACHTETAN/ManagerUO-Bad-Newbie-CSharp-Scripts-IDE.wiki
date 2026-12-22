# Команды UO 7

<a name="entry-api-uo-euo2type"></a>

[Українська](UO-Commands-07#entry-api-uo-euo2type) · [Русский](RU-UO-Commands-07#entry-api-uo-euo2type) · [English](EN-UO-Commands-05#entry-api-uo-euo2type) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2type) · [Français](FR-UO-Commands-06#entry-api-uo-euo2type) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2type) · [Español](ES-UO-Commands-05#entry-api-uo-euo2type) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2type) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2type) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2type)

<a name="entry-api-uo-euo2type-uoeuo2type"></a>
## UO.EUO2Type

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-euo2type-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.EUO2Type(object? euo);
```

Декодирует буквенную запись EasyUO по основанию 26 с A=0.

<a name="entry-api-uo-euo2type-параметры"></a>
### Параметры

- `euo` — Строка/значение EasyUO. Буквы приводятся к верхнему регистру; небуквенные символы пропускаются.

<a name="entry-api-uo-euo2type-возвращает"></a>
### Возвращает

int — полученное 32-битное числовое значение; это не hex-строка.

<a name="entry-api-uo-euo2type-поведение"></a>
### Поведение

- Последовательно вычисляет value=value*26+(letter-A). Аккумулятор uint работает unchecked, поэтому переполнение оборачивается по 32 битам. Пустая строка и строка без букв дают 0. Никаких объектов мира не ищет.

<a name="entry-api-uo-euo2type-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-euo2type-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-euo2type-1-однобуквенное-значение--прямой-скрипт"></a>
#### 1. Однобуквенное значение — прямой скрипт

**Параметры и ход выполнения:**

- B кодирует число 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2type-2-небуквенные-символы--функция-сценария"></a>
#### 2. Небуквенные символы — функция сценария

**Параметры и ход выполнения:**

- Регистр не важен; дефис и восклицательный знак пропускаются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2type-3-нулевая-запись--класс-сценария"></a>
#### 3. Нулевая запись — класс сценария

**Параметры и ход выполнения:**

- A кодирует ноль; результат не обозначает найденный объект.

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2type-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-euo2type-uoeuo2typeeuo--uoeuo2typeany"></a>
#### `UO.EUO2Type(euo)` — `UO.EUO2Type(Any)`

**Параметры:** `euo` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#helper-ce33b78a55472106).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](RU-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-easyobject"></a>

[Українська](UO-Commands-07#entry-api-uo-easyobject) · [Русский](RU-UO-Commands-07#entry-api-uo-easyobject) · [English](EN-UO-Commands-05#entry-api-uo-easyobject) · [Deutsch](DE-UO-Commands-05#entry-api-uo-easyobject) · [Français](FR-UO-Commands-06#entry-api-uo-easyobject) · [Italiano](IT-UO-Commands-05#entry-api-uo-easyobject) · [Español](ES-UO-Commands-05#entry-api-uo-easyobject) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-easyobject) · [日本語](JA-UO-Commands-06#entry-api-uo-easyobject) · [한국어](KO-UO-Commands-06#entry-api-uo-easyobject)

<a name="entry-api-uo-easyobject-uoeasyobject"></a>
## UO.EasyObject

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-easyobject-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.EasyObject(object? name);
void UO.EasyObject(object? name, object? @object);
```

Сохраняет имя объекта без интерактивного запроса target.

<a name="entry-api-uo-easyobject-параметры"></a>
### Параметры

- `name` — Имя записи runtime Objects, преобразуемое в string.
- `object` — Необязательный serial/ссылка. Без него сохраняется GetLastObject.

<a name="entry-api-uo-easyobject-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-easyobject-поведение"></a>
### Поведение

- State.Objects.Set заменяет запись имени. Одноаргументная форма использует последний использованный объект, а не LastTarget. Наличие объекта в мире отдельно не проверяется этой веткой.

<a name="entry-api-uo-easyobject-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-easyobject-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-1-сохранить-последний-объект--прямой-скрипт"></a>
#### 1. Сохранить последний объект — прямой скрипт

**Параметры и ход выполнения:**

- Имя получает текущий LastObject.

```csharp
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-2-сохранить-себя--функция-сценария"></a>
#### 2. Сохранить себя — функция сценария

**Параметры и ход выполнения:**

- Двухаргументная форма сохраняет переданный serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="entry-api-uo-easyobject-3-удалить-временную-запись--класс-сценария"></a>
#### 3. Удалить временную запись — класс сценария

**Параметры и ход выполнения:**

- Forget удаляет только сохранённую связь имени.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-easyobject-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-easyobject-uoeasyobjectname--uoeasyobjectany"></a>
#### `UO.EasyObject(name)` — `UO.EasyObject(Any)`

**Параметры:** `name` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a name="entry-api-uo-easyobject-uoeasyobjectname-object--uoeasyobjectanyany"></a>
#### `UO.EasyObject(name, object)` — `UO.EasyObject(Any,Any)`

**Параметры:** `name` (Any), `object` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emoteaction"></a>

[Українська](UO-Commands-07#entry-api-uo-emoteaction) · [Русский](RU-UO-Commands-07#entry-api-uo-emoteaction) · [English](EN-UO-Commands-05#entry-api-uo-emoteaction) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emoteaction) · [Français](FR-UO-Commands-06#entry-api-uo-emoteaction) · [Italiano](IT-UO-Commands-05#entry-api-uo-emoteaction) · [Español](ES-UO-Commands-06#entry-api-uo-emoteaction) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emoteaction) · [日本語](JA-UO-Commands-06#entry-api-uo-emoteaction) · [한국어](KO-UO-Commands-06#entry-api-uo-emoteaction)

<a name="entry-api-uo-emoteaction-uoemoteaction"></a>
## UO.EmoteAction

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-emoteaction-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.EmoteAction(object? action);
```

Отправляет строковое имя действия/анимации персонажа в GameActions.EmoteAction.

<a name="entry-api-uo-emoteaction-параметры"></a>
### Параметры

- `action` — Имя действия, например bow или salute; преобразуется в string. Распознавание действия выполняет GameActions.

<a name="entry-api-uo-emoteaction-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-emoteaction-поведение"></a>
### Поведение

- Это действие персонажа, не печать фразы в журнал. Команда не возвращает подтверждение сервера и не ждёт анимации.

<a name="entry-api-uo-emoteaction-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-emoteaction-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-1-поклон--прямой-скрипт"></a>
#### 1. Поклон — прямой скрипт

**Параметры и ход выполнения:**

- Передаётся имя действия bow.

```csharp
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-2-приветствие--функция-сценария"></a>
#### 2. Приветствие — функция сценария

**Параметры и ход выполнения:**

- Передаётся имя действия salute.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="entry-api-uo-emoteaction-3-имя-из-переменной--класс-сценария"></a>
#### 3. Имя из переменной — класс сценария

**Параметры и ход выполнения:**

- Строка action передаётся без назначения объектной цели.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emoteaction-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-emoteaction-uoemoteactionaction--uoemoteactionany"></a>
#### `UO.EmoteAction(action)` — `UO.EmoteAction(Any)`

**Параметры:** `action` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-B#helper-b444e90bbe174b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](RU-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emptycontainer"></a>

[Українська](UO-Commands-07#entry-api-uo-emptycontainer) · [Русский](RU-UO-Commands-07#entry-api-uo-emptycontainer) · [English](EN-UO-Commands-05#entry-api-uo-emptycontainer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emptycontainer) · [Français](FR-UO-Commands-06#entry-api-uo-emptycontainer) · [Italiano](IT-UO-Commands-06#entry-api-uo-emptycontainer) · [Español](ES-UO-Commands-06#entry-api-uo-emptycontainer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emptycontainer) · [日本語](JA-UO-Commands-06#entry-api-uo-emptycontainer) · [한국어](KO-UO-Commands-06#entry-api-uo-emptycontainer)

<a name="entry-api-uo-emptycontainer-uoemptycontainer"></a>
## UO.EmptyContainer

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-emptycontainer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.EmptyContainer(object? delay);
int UO.EmptyContainer(object? delay, object? source);
int UO.EmptyContainer(object? delay, object? source, object? destination);
```

Переносит всё прямое содержимое сундука, сумки или трупа в заданный контейнер. Первый параметр всегда задержка в миллисекундах. Если источник не указан, появляется локальный прицел: выберите исходный контейнер. Назначение по умолчанию — рюкзак текущего персонажа.

<a name="entry-api-uo-emptycontainer-параметры"></a>
### Параметры

- `delay` — Первый обязательный параметр: задержка между переносами, в миллисекундах. Например 350 — 0,35 секунды. Используются целые значения; отрицательные приводятся к 0. GrabDelay отдельно к этой задержке не добавляется. Последняя пауза сохраняется, чтобы следующая строка не обгоняла последний запрос.
- `source` — Второй необязательный параметр: serial исходного контейнера, числовая/hex-строка либо сохранённое имя объекта. Поддерживаются lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my. Если параметр отсутствует или равен 0, появляется прицел. Выберите предмет-контейнер или труп; Esc отменяет действие.
- `destination` — Третий необязательный параметр — serial или сохранённое имя контейнера назначения. backpack/self/my выбирают рюкзак персонажа. receiving/catchbag выбирают установленный SetCatchBag контейнер (или рюкзак, если не установлен). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимы, если разрешаются в доступный контейнер. Неизвестный или не установленный псевдоним даёт ошибку. Если параметр не указан, используется рюкзак; настройка receiving container этот выбор не подменяет. Назначение должно существовать и отличаться от source. Земля/0 здесь не являются допустимым контейнером назначения.

<a name="entry-api-uo-emptycontainer-возвращает"></a>
### Возвращает

int: 1, если источник был непустым и для каждого выбранного прямого предмета удалось отправить запрос переноса; 0 при пустом источнике, отмене прицела, неверном назначении, тайм-ауте загрузки или частичной/полной неудаче отправки. Это результат запросов клиента, не гарантия подтверждённого сервером опустошения.

<a name="entry-api-uo-emptycontainer-поведение"></a>
### Поведение

- Точные формы: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). В игровом чате со стандартным префиксом: ,emptycontainer 350; из скрипта: UO.EmptyContainer(350).
- При выборе прицелом команда ждёт выбора, отмены или аварийной остановки. Клиент продолжает обновлять изображение и сеть. Esc не отправляет переносов, не использует старый объект и возвращает 0. Если другой прицел заменил этот выбор, действие также отменяется.
- Если содержимое ещё не загружено, клиент открывает источник и ждёт ответ сервера до 3000 мс. Скрытое от клиента содержимое невозможно перенести без получения данных сервера. Недоступный/слишком далёкий сундук или запрет сервера приводят к неудаче, а не к выбору другого контейнера.
- После получения данных создаётся список прямых предметов. Каждый стек переносится полностью, по одному запросу захвата и сброса. Вложенная сумка переносится целиком; её содержимое отдельно не перебирается. Новые предметы, добавленные позже, не входят в текущий список.
- Перед каждым запросом повторно проверяется, что предмет ещё в исходном контейнере. Нельзя вложить контейнер в самого себя или собственного потомка. Если курсор занят другим предметом, команда не сбрасывает его от вашего имени.
- Отсутствующий контейнер назначения не подменяется рюкзаком. Результат 1 не означает, что сервер принял все действия: при необходимости проверьте содержимое после обновления сервера. Аварийная остановка прерывает ожидание; уже отправленные действия не откатываются.
- Неизвестное сохранённое имя или недопустимый формат аргумента вызывает ошибку API, а не возврат 0. Отличайте это от корректного serial отсутствующего объекта: для него операция возвращает 0.

<a name="entry-api-uo-emptycontainer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-emptycontainer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-emptycontainer-1-выбрать-сундук-или-труп-прицелом-и-перенести-в-рюкзак--прямой-скрипт"></a>
#### 1. Выбрать сундук или труп прицелом и перенести в рюкзак — прямой скрипт

**Параметры и ход выполнения:**

- Единственный параметр delay=350 задаёт интервал 350 мс. source отсутствует, поэтому появляется прицел.
- destination также отсутствует: содержимое идёт в рюкзак персонажа. Выбирайте сам контейнер/труп, а не один предмет внутри него.
- sent получает 1 или 0. Значение 0 объединяет отмену, пустоту и неудачу; подробности также смотрите в журнале.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-emptycontainer-2-из-известного-сундука-в-рюкзак-без-прицела--функция-сценария"></a>
#### 2. Из известного сундука в рюкзак без прицела — функция сценария

**Параметры и ход выполнения:**

- delay=350; source — реальный serial сундука, замените примерный ID своим. Прицел не появляется.
- Третий параметр не указан, поэтому destination=backpack. Все типы прямых предметов и полные стеки включаются в перенос.
- Print выводит клиентский результат отправки, не число предметов и не подтверждение сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="entry-api-uo-emptycontainer-3-между-двумя-выбранными-контейнерами--класс-сценария"></a>
#### 3. Между двумя выбранными контейнерами — класс сценария

**Параметры и ход выполнения:**

- AddObject с одним параметром предлагает выбрать объект и сохраняет его имя. Два выбора выполняются последовательно.
- У EmptyContainer delay=350; source=source_bag; destination=destination_bag. Третий параметр задаёт конкретную сумку вместо рюкзака.
- Имена должны указывать на разные контейнеры. Отменённый AddObject удаляет прежнее значение своего имени, поэтому старая сумка не используется случайно.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="entry-api-uo-emptycontainer-4-из-последнего-открытого-контейнера-в-заданный-сундук--прямой-скрипт"></a>
#### 4. Из последнего открытого контейнера в заданный сундук — прямой скрипт

**Параметры и ход выполнения:**

- delay=500 — интервал полсекунды. source=lastcontainer — последний контейнер, открытый сервером в этом клиенте.
- destination — явный ID вашего сундука; замените пример. lastcontainer и lastobject имеют разный смысл: последний открытый контейнер и последний использованный объект.
- Перед запуском убедитесь, что последним открыли именно нужный источник. Перенос не открывает его вложенные сумки рекурсивно.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="entry-api-uo-emptycontainer-5-выбрать-источник-прицелом-назначение-указать-заранее--функция-сценария"></a>
#### 5. Выбрать источник прицелом, назначение указать заранее — функция сценария

**Параметры и ход выполнения:**

- delay=350; source=0 специально вызывает прицел, сохраняя возможность передать третий параметр.
- destination=storage указывает на заранее сохранённый сундук. После выбора источника содержимое переносится туда.
- Esc возвращает sent=0 без переноса. Если storage неизвестен или не существует, другой контейнер автоматически не выбирается.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emptycontainer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay--uoemptycontainerany"></a>
#### `UO.EmptyContainer(delay)` — `UO.EmptyContainer(Any)`

**Параметры:** `delay` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](RU-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source--uoemptycontaineranyany"></a>
#### `UO.EmptyContainer(delay, source)` — `UO.EmptyContainer(Any,Any)`

**Параметры:** `delay` (Any), `source` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](RU-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source-destination--uoemptycontaineranyanyany"></a>
#### `UO.EmptyContainer(delay, source, destination)` — `UO.EmptyContainer(Any,Any,Any)`

**Параметры:** `delay` (Any), `source` (Any), `destination` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](RU-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-energyresist"></a>

[Українська](UO-Commands-07#entry-api-uo-energyresist) · [Русский](RU-UO-Commands-07#entry-api-uo-energyresist) · [English](EN-UO-Commands-05#entry-api-uo-energyresist) · [Deutsch](DE-UO-Commands-06#entry-api-uo-energyresist) · [Français](FR-UO-Commands-06#entry-api-uo-energyresist) · [Italiano](IT-UO-Commands-06#entry-api-uo-energyresist) · [Español](ES-UO-Commands-06#entry-api-uo-energyresist) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-energyresist) · [日本語](JA-UO-Commands-06#entry-api-uo-energyresist) · [한국어](KO-UO-Commands-06#entry-api-uo-energyresist)

<a name="entry-api-uo-energyresist-uoenergyresist"></a>
## UO.EnergyResist

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-energyresist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.EnergyResist();
```

Читает поле сопротивления текущего персонажа: энергия.

<a name="entry-api-uo-energyresist-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-energyresist-возвращает"></a>
### Возвращает

int — знаковое значение статуса, -32768..32767 в модели клиента. Отрицательное значение сохраняется. 0 бывает реальным сопротивлением, отсутствием данных либо отсутствующим/уничтоженным Player; GetResist также даёт 0 для неизвестного селектора. Это не bool, ID, навык или предел сопротивления. 1 означает один пункт, а не успешное выполнение.

<a name="entry-api-uo-energyresist-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.EnergyResistance, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Стихийные поля приходят в расширенном CharacterStatus (0x11), type >= 4. Сама команда не проверяет эпоху сервера. Компактный/старый статус без этих полей оставляет предыдущий кэш; у нового Player исходно 0. Сопротивление яду не является флагом Poisoned; это также не навык Resisting Spells.
- CharacterStatus проверяет обязательное тело до изменения имени, здоровья и собственных характеристик, затем переводит каждое слово сопротивления в знаковый Int16. Обрезанное обязательное тело не меняет прежние данные. Необязательный хвост type 6 сохраняет прежние правила; команды сопротивлений не читают из него максимальные пределы.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-energyresist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-energyresist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.EnergyResist();
UO.Print("EnergyResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-energyresist-1-вывести-сохранённое-значение--прямой-скрипт"></a>
#### 1. Вывести сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value хранит результат одного вызова. Convert.ToString форматирует число для журнала. Аргументов нет: читается свой персонаж.

```csharp
var value = UO.EnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-energyresist-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- Между before и after стоит UO.Wait(500) миллисекунд; difference может быть отрицательной. Промежуточные обновления могут быть пропущены. Пауза относится к примеру, не к задержке API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.EnergyResist();
    await Delay(500);
    var after = UO.EnergyResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-energyresist-3-полная-функция-проверки-минимального-сопротивления--класс-сценария"></a>
#### 3. Полная функция проверки минимального сопротивления — класс сценария

**Параметры и ход выполнения:**

- minimum=50 — пример требования, не предел клиента. ResistanceAtLeast отвергает отсутствующий Player, читает одно значение и возвращает bool: true либо false по условию value >= minimum. Само сопротивление не bool. Функция полностью объявлена ниже.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.EnergyResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-energyresist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-energyresist-uoenergyresist--uoenergyresist"></a>
#### `UO.EnergyResist()` — `UO.EnergyResist()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-eb80d9c1ba6cced9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](RU-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equip"></a>

[Українська](UO-Commands-07#entry-api-uo-equip) · [Русский](RU-UO-Commands-07#entry-api-uo-equip) · [English](EN-UO-Commands-05#entry-api-uo-equip) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equip) · [Français](FR-UO-Commands-06#entry-api-uo-equip) · [Italiano](IT-UO-Commands-06#entry-api-uo-equip) · [Español](ES-UO-Commands-06#entry-api-uo-equip) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equip) · [日本語](JA-UO-Commands-06#entry-api-uo-equip) · [한국어](KO-UO-Commands-06#entry-api-uo-equip)

<a name="entry-api-uo-equip-uoequip"></a>
## UO.Equip

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-equip-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Equip(object? layer, object? id);
```

Надевает выбранный предмет на указанный слой своего персонажа.

<a name="entry-api-uo-equip-параметры"></a>
### Параметры

- `layer` — Номер слоя, например 1 — правая рука, 2 — левая. Equip и Unequip также принимают имя слоя, например "Rhand". WearItem использует числовой слой. Слой должен совпадать с wearable-слоем предмета; это не graphic и не ID.
- `id` — ID конкретной загруженной вещи: целое число, hex-строка, "lasttarget" или имя AddObject. Это не type. Пример с 0x0F5E сначала ищет меч этого graphic и получает его ID.

<a name="entry-api-uo-equip-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — локальная операция принята, 0 (условие не выполнено) — отказ. Это не подтверждение сервера, не ID и не количество. Сервер может отказать позже; проверяйте фактическую экипировку после ответа.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-equip-поведение"></a>
### Поведение

- Нужны загруженные предметы и свободная рука перетаскивания. При снятии требуется настоящий рюкзак self: запасной GrabBag не используется. Неизвестные, уничтоженные и неподходящие вещи дают отказ. Чужие предметы нельзя снять через UnequipItems. Набор не является атомарной транзакцией.
- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- Неверная форма вызова, неизвестное имя слоя или непереводимое в число значение могут вызвать ошибку скрипта вместо 0. Снимок экипировки содержит только уже загруженные данные. В помощнике ChangeAndConfirm layer=1 — правая рука: для другой вещи передайте её реальный слой.
- [UO.EquipItems](RU-UO-Commands-07#entry-api-uo-equipitems) · [UO.UnequipItems](RU-UO-Commands-30#entry-api-uo-unequipitems) · [UO.DressSpeed](RU-UO-Commands-06#entry-api-uo-dressspeed) · [UO.DropDelay](RU-UO-Commands-06#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Commands-24#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equip-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-equip-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + UO.Equip(1, item));
```

<a name="entry-api-uo-equip-1-equip--один-выбранный-предмет-или-слой--прямой-скрипт"></a>
#### 1. Equip — Один выбранный предмет или слой — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выберите подходящую вещь в игре: lasttarget — её ID. В примере Equip/WearItem слой 1 требует оружие правой руки. Unequip(1) снимает правую руку; Disarm/Undress работают со своими фиксированными слоями. После отказа нет автоматических повторов.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.Equip(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equip-2-equip--два-предмета-и-сохранённые-id--функция-сценария"></a>
#### 2. Equip — Два предмета и сохранённые ID — функция сценария

**Параметры и ход выполнения:**

- Для надевания 0x0F5E — пример меча, 0x1B76 — пример щита. FindType ищет их среди загруженных вещей рюкзака, ASC преобразует возвращённый hex-ID. Для снятия читаются собственные текущие слои. Если нужной вещи нет, сценарий завершается. Массив хранит два ID; каждый предмет переносится целиком.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Equip(1, first);
    var secondOk = UO.Equip(2, second);
    return firstOk != 0 && secondOk != 0;
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equip-3-equip--полная-функция-с-ограниченным-ожиданием--класс-сценария"></a>
#### 3. Equip — Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- ChangeAndConfirm выполняет команду один раз. Затем до 20 раз проверяет фактическое состояние с паузой 100 мс. 1 — проверка увидела ожидаемое состояние, 0 — отказ или истёкшее ожидание. Это результат нашего помощника, не новая встроенная команда. Сам вызов операции тоже может занять время.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.Equip(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equip-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipanyany"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(Any,Any)`

**Параметры:** `layer` (Any/String), `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-D#helper-de65dd14de7e6575).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](RU-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringinteger"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,Integer)`

**Параметры:** `layer` (Any/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](RU-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(ConvertLayer(layer), id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](RU-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringstring"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,String)`

**Параметры:** `layer` (Any/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-F#helper-fc00d50d9cab870e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer, GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipdressset"></a>

[Українська](UO-Commands-07#entry-api-uo-equipdressset) · [Русский](RU-UO-Commands-07#entry-api-uo-equipdressset) · [English](EN-UO-Commands-05#entry-api-uo-equipdressset) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipdressset) · [Français](FR-UO-Commands-06#entry-api-uo-equipdressset) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipdressset) · [Español](ES-UO-Commands-06#entry-api-uo-equipdressset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipdressset) · [日本語](JA-UO-Commands-06#entry-api-uo-equipdressset) · [한국어](KO-UO-Commands-06#entry-api-uo-equipdressset)

<a name="entry-api-uo-equipdressset-uoequipdressset"></a>
## UO.EquipDressSet

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-equipdressset-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.EquipDressSet();
```

Альтернативное имя DressSavedSet: восстанавливает тот же безымянный набор одежды.

<a name="entry-api-uo-equipdressset-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-equipdressset-возвращает"></a>
### Возвращает

Фактически Числовой флаг int: 1 (условие выполнено) — все необходимые запросы локально приняты либо нужные слои уже совпали; 0 (условие не выполнено) — набора нет, соединения нет или хотя бы один запрос отклонён. Регистрация object? допускает этот int. Это не ID, не число надетых вещей и не подтверждение сервера.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-equipdressset-поведение"></a>
### Поведение

- Одежда: слои 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Оружие: только 1 и 2. Волосы, борода, рюкзак, животное и банк в эти наборы не входят.
- Записываются конкретные serial уже загруженных вещей в своих слоях. Повторное сохранение того же имени заменяет запись. Пустые слои тоже имеют смысл: при восстановлении соответствующий занятый слой будет освобождён в собственный рюкзак. Поэтому сохранённый полностью пустой набор снимает вещи своих слоёв.
- Набор хранится в состоянии runtime. Сам вызов не создаёт файл и не гарантирует перенос набора в другой профиль или новый runtime. Сначала сохраните нужный набор в используемом состоянии. Загрузка/сохранение общего состояния клиента — отдельный механизм.
- Точное совпадение текущего и сохранённого ID пропускается, без повторного use/поднятия. Исчезнувшая вещь не заменяется похожим type. Ошибка одной операции не отменяет успешные и не мешает попыткам остальных; автоматического отката нет. Нужны соединение и загруженные вещи. При снятии используется настоящий рюкзак.
- UO.Set("equipfordress", 0) выбирает запрос использования предмета (исходный режим); ненулевое значение — pickup/equip. Нужный wearable-слой проверяется в обоих режимах. Уже надетая вещь не переключается повторным использованием. DressSpeed действует после принятого запроса, снятие дополнительно соблюдает DropDelay.
- Dress и Arm возвращают null даже при отказе. Сообщение о принятии запросов не означает подтверждения сервером. Для продолжения, зависящего от надевания, проверяйте фактические слои с ограниченным ожиданием.
- [UO.SetDress](RU-UO-Commands-27#entry-api-uo-setdress) · [UO.Dress](RU-UO-Commands-06#entry-api-uo-dress) · [UO.DressSavedSet](RU-UO-Commands-06#entry-api-uo-dresssavedset) · [UO.SetArm](RU-UO-Commands-27#entry-api-uo-setarm) · [UO.Arm](RU-UO-Commands-02#entry-api-uo-arm) · [UO.DressSpeed](RU-UO-Commands-06#entry-api-uo-dressspeed)

<a name="entry-api-uo-equipdressset-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-equipdressset-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.EquipDressSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipdressset-1-прямое-использование--прямой-скрипт"></a>
#### 1. Прямое использование — прямой скрипт

**Параметры и ход выполнения:**

- Нужный набор должен быть сохранён ранее в том же состоянии runtime. Не вызывайте SetDress/SetArm непосредственно перед каждым восстановлением: это перепишет цель текущими вещами.

```csharp
return UO.EquipDressSet();
```

<a name="entry-api-uo-equipdressset-2-имена-и-режим-запроса--функция-сценария"></a>
#### 2. Имена и режим запроса — функция сценария

**Параметры и ход выполнения:**

- Ненулевой equipfordress выбирает pickup/equip; 350 — миллисекунды DressSpeed. Эти настройки остаются в runtime после примера. Снятие и надевание решает сервер.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

<a name="entry-api-uo-equipdressset-3-полный-вспомогательный-сценарий--класс-сценария"></a>
#### 3. Полный вспомогательный сценарий — класс сценария

**Параметры и ход выполнения:**

- lasttarget — ID вещи, которая должна входить в заранее сохранённый набор. Контрольный слой 3 означает обувь, 1 — правую руку. AwaitSlot делает до 20 проверок с паузой 100 мс и не повторяет команду. Это подтверждает только выбранную вещь, не весь набор.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipDressSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipdressset-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-equipdressset-uoequipdressset--uoequipdressset"></a>
#### `UO.EquipDressSet()` — `UO.EquipDressSet()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-2#helper-2cda8d429a6a3bed).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipitems"></a>

[Українська](UO-Commands-07#entry-api-uo-equipitems) · [Русский](RU-UO-Commands-07#entry-api-uo-equipitems) · [English](EN-UO-Commands-05#entry-api-uo-equipitems) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipitems) · [Français](FR-UO-Commands-06#entry-api-uo-equipitems) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipitems) · [Español](ES-UO-Commands-06#entry-api-uo-equipitems) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [日本語](JA-UO-Commands-06#entry-api-uo-equipitems) · [한국어](KO-UO-Commands-06#entry-api-uo-equipitems)

<a name="entry-api-uo-equipitems-uoequipitems"></a>
## UO.EquipItems

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-equipitems-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.EquipItems(object? items);
```

Надевает один предмет или массив предметов. Слой каждой вещи определяется по её wearable-данным, поэтому вещь можно надеть из рюкзака.

<a name="entry-api-uo-equipitems-параметры"></a>
### Параметры

- `items` — Обязательный ID или массив ID предметов. Элементы массива — числа или числовые hex-строки. Одиночный аргумент также принимает "lasttarget"/имя AddObject. Для массива используйте объявление переменной items[1] для двух элементов с индексами 0 и 1. Передаются вещи, а не номера слоёв и не type.

<a name="entry-api-uo-equipitems-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — локальная операция принята, 0 (условие не выполнено) — отказ. Это не подтверждение сервера, не ID и не количество. Сервер может отказать позже; проверяйте фактическую экипировку после ответа.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-equipitems-поведение"></a>
### Поведение

- Нужны загруженные предметы и свободная рука перетаскивания. При снятии требуется настоящий рюкзак self: запасной GrabBag не используется. Неизвестные, уничтоженные и неподходящие вещи дают отказ. Чужие предметы нельзя снять через UnequipItems. Набор не является атомарной транзакцией.
- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- Неверная форма вызова, неизвестное имя слоя или непереводимое в число значение могут вызвать ошибку скрипта вместо 0. Снимок экипировки содержит только уже загруженные данные. В помощнике ChangeAndConfirm layer=1 — правая рука: для другой вещи передайте её реальный слой.
- Для массива 1 означает, что приняты все перечисленные операции; при любом отказе возвращается 0. Остальные элементы всё равно обрабатываются, отката нет. Пустой массив даёт 1 без действий. Disarm/Undress дают 1 также при уже пустых нужных слоях; частичный отказ даёт 0.
- [UO.EquipItems](RU-UO-Commands-07#entry-api-uo-equipitems) · [UO.UnequipItems](RU-UO-Commands-30#entry-api-uo-unequipitems) · [UO.DressSpeed](RU-UO-Commands-06#entry-api-uo-dressspeed) · [UO.DropDelay](RU-UO-Commands-06#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Commands-24#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equipitems-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-equipitems-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.EquipItems(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipitems-1-equipitems--один-выбранный-предмет-или-слой--прямой-скрипт"></a>
#### 1. EquipItems — Один выбранный предмет или слой — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выберите подходящую вещь в игре: lasttarget — её ID. В примере Equip/WearItem слой 1 требует оружие правой руки. Unequip(1) снимает правую руку; Disarm/Undress работают со своими фиксированными слоями. После отказа нет автоматических повторов.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.EquipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipitems-2-equipitems--два-предмета-и-сохранённые-id--функция-сценария"></a>
#### 2. EquipItems — Два предмета и сохранённые ID — функция сценария

**Параметры и ход выполнения:**

- Для надевания 0x0F5E — пример меча, 0x1B76 — пример щита. FindType ищет их среди загруженных вещей рюкзака, ASC преобразует возвращённый hex-ID. Для снятия читаются собственные текущие слои. Если нужной вещи нет, сценарий завершается. Массив хранит два ID; каждый предмет переносится целиком.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.EquipItems(items);
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipitems-3-equipitems--полная-функция-с-ограниченным-ожиданием--класс-сценария"></a>
#### 3. EquipItems — Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- ChangeAndConfirm выполняет команду один раз. Затем до 20 раз проверяет фактическое состояние с паузой 100 мс. 1 — проверка увидела ожидаемое состояние, 0 — отказ или истёкшее ожидание. Это результат нашего помощника, не новая встроенная команда. Сам вызов операции тоже может занять время.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipitems-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-equipitems-uoequipitemsitems--uoequipitemsany"></a>
#### `UO.EquipItems(items)` — `UO.EquipItems(Any)`

**Параметры:** `items` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-6#helper-6abed0424b1dcdf9).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](RU-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](RU-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equiplastweapon"></a>

[Українська](UO-Commands-07#entry-api-uo-equiplastweapon) · [Русский](RU-UO-Commands-07#entry-api-uo-equiplastweapon) · [English](EN-UO-Commands-05#entry-api-uo-equiplastweapon) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equiplastweapon) · [Français](FR-UO-Commands-06#entry-api-uo-equiplastweapon) · [Italiano](IT-UO-Commands-06#entry-api-uo-equiplastweapon) · [Español](ES-UO-Commands-06#entry-api-uo-equiplastweapon) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equiplastweapon) · [日本語](JA-UO-Commands-06#entry-api-uo-equiplastweapon) · [한국어](KO-UO-Commands-06#entry-api-uo-equiplastweapon)

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon"></a>
## UO.EquipLastWeapon

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-equiplastweapon-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.EquipLastWeapon();
```

Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки.

<a name="entry-api-uo-equiplastweapon-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-equiplastweapon-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-equiplastweapon-поведение"></a>
### Поведение

- Bridge хранит _lastRightHand и _lastLeftHand. Ненулевой правый serial передаётся Equip(OneHanded), ненулевой левый — Equip(TwoHanded). Пустые записи пропускаются. Это два возможных запроса, а не атомарное подтверждённое восстановление сервером.

<a name="entry-api-uo-equiplastweapon-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-equiplastweapon-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.EquipLastWeapon");
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-1-восстановить-оружие--прямой-скрипт"></a>
#### 1. Восстановить оружие — прямой скрипт

**Параметры и ход выполнения:**

- Используются только сохранённые bridge serial рук.

```csharp
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-2-при-наличии-соединения--функция-сценария"></a>
#### 2. При наличии соединения — функция сценария

**Параметры и ход выполнения:**

- Проверка соединения выполняется перед отправкой запросов.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equiplastweapon-3-процедура-восстановления--класс-сценария"></a>
#### 3. Процедура восстановления — класс сценария

**Параметры и ход выполнения:**

- Полностью объявленный helper вызывает одно восстановление набора рук.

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equiplastweapon-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon--uoequiplastweapon"></a>
#### `UO.EquipLastWeapon()` — `UO.EquipLastWeapon()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-D#helper-defb9d7b84fbdaf5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](RU-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt) · [English](EN-UO-Commands-05#entry-api-uo-equipt) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt) · [Français](FR-UO-Commands-06#entry-api-uo-equipt) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt) · [Español](ES-UO-Commands-06#entry-api-uo-equipt) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt)

<a name="entry-api-uo-equipt-uoequipt"></a>
## UO.EquipT

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-equipt-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.EquipT(object? layer, object? @type);
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-параметры"></a>
### Параметры

- `layer` — Слой экипировки. Строка "Rhand" — правая рука (1), "Lhand" — левая рука (2); числовой номер также допустим. Все распознаваемые имена приведены в таблице слоёв. Строка "1" не заменяет число 1: неизвестное строковое имя вызывает ошибку. Выбирайте реальный слой самой вещи: команда не меняет её допустимый слот.
- `type` — Один graphic предмета, например 0x0F51 — кинжал. Это не serial конкретной вещи и не graphic тела mobile. Число или числовая hex-строка. Цвет не задаётся: ищется любой hue; поиск рекурсивно включает загруженные вложенные контейнеры рюкзака. -1/0xFFFF как wildcard поиска здесь практически бесполезны для выбора оружия: будет взята первая вещь, которая может не соответствовать слою.

<a name="entry-api-uo-equipt-возвращает"></a>
### Возвращает

void: эта C#-форма не возвращает значение. Не присваивайте её вызов переменной и не используйте его в if. Для проверки принятия запроса с двумя целыми аргументами используйте UO.Equipt. В обоих случаях фактическую экипировку после ответа сервера проверяйте через ObjAtLayer и GetType.

<a name="entry-api-uo-equipt-поведение"></a>
### Поведение

- Оба аргумента обязательны. Сначала FindType ищет вещь в рюкзаке, затем Equip проверяет её пригодность. Поиск обновляет общие результаты FindItem/FindCount/GetFoundItems. При нескольких совпадениях выбирается первая подходящая для поиска вещь; отдельного выбора по качеству, hue или имени нет.
- Клиент проверяет wearable-флаг, фактический слой вещи (1..29) и возможность поднять её. Предмет должен быть загружен. Сервер дополнительно решает, разрешено ли его надеть; принятый локальный запрос не доказывает успех.
- При отсутствии вещи форма void выводит сообщение No item found; числовая форма возвращает 0. При необходимости подобрать конкретную вещь по цвету/serial используйте отдельные FindType и Equip. [UO.Equip](RU-UO-Commands-07#entry-api-uo-equip) принимает ID найденной вещи.
- В ожидании ответа не запускайте одновременно другой перенос предметов. Проверяйте изменение слоя, а не повторяйте действие бесконечно.

<a name="entry-api-uo-equipt-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-equipt-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.EquipT");
UO.EquipT("Rhand", 0x0F51);
```

<a name="entry-api-uo-equipt-1-надеть-кинжал-по-строковому-имени-слоя--прямой-скрипт"></a>
#### 1. Надеть кинжал по строковому имени слоя — прямой скрипт

**Параметры и ход выполнения:**

- Строка Rhand выбирает слой правой руки. Кинжал должен быть доступен в загруженном рюкзаке. Цвет любой; количество аргументов всегда два.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-2-обработать-отказ-числовой-формы--функция-сценария"></a>
#### 2. Обработать отказ числовой формы — функция сценария

**Параметры и ход выполнения:**

- 1 — слой, 0x0F51 — type. Строковая C#-форма EquipT возвращает void; принятие запроса по её результату проверить нельзя. 300 мс — короткое ожидание примера; отсутствие вещи после него не доказывает окончательный отказ сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-3-полная-функция-надеть-и-дождаться-нужного-type--класс-сценария"></a>
#### 3. Полная функция: надеть и дождаться нужного type — класс сценария

**Параметры и ход выполнения:**

- timeoutMs=2000 задаёт максимум ожидания в миллисекундах. Проверка каждые 50 мс не отправляет повторную экипировку. true этой пользовательской функции означает, что клиент уже видит нужный type на слое; это более сильная проверка, чем возвращаемое Equipt принятие запроса.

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-equipt-uoequiptlayer-type--uoequiptanyany"></a>
#### `UO.EquipT(layer, type)` — `UO.EquipT(Any,Any)`

**Параметры:** `layer` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.EquipT`](RU-Runtime-Helpers-1#helper-13b8a975b4fcde7d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](RU-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](RU-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](RU-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt-integer"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt-integer) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt-integer) · [English](EN-UO-Commands-05#entry-api-uo-equipt-integer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt-integer) · [Français](FR-UO-Commands-06#entry-api-uo-equipt-integer) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt-integer) · [Español](ES-UO-Commands-06#entry-api-uo-equipt-integer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt-integer) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt-integer) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt-integer)

<a name="entry-api-uo-equipt-integer-uoequipt"></a>
## UO.Equipt

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-equipt-integer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-integer-параметры"></a>
### Параметры

- `layer` / layer — целый номер слоя экипировки. Правая рука — 1, левая — 2. Выбирайте реальный слот вещи.
- `type` / type — целый graphic предмета, например 0x0F51 для кинжала. Это не serial. Ищется любой hue в загруженном содержимом рюкзака и вложенных контейнеров.

<a name="entry-api-uo-equipt-integer-возвращает"></a>
### Возвращает

Эта C#-форма возвращает int: 1, если клиент принял запрос экипировки, иначе 0. Передавайте два целых числа (номер слоя и graphic); строковые значения выбирают другой контракт runtime и не подходят для этой формы. Вызов не ждёт подтверждения сервера. Для строкового имени слоя используйте [UO.EquipT](RU-UO-Commands-07#entry-api-uo-equipt), которая возвращает void.

<a name="entry-api-uo-equipt-integer-поведение"></a>
### Поведение

- Оба аргумента обязательны. Сначала FindType ищет вещь в рюкзаке, затем Equip проверяет её пригодность. Поиск обновляет общие результаты FindItem/FindCount/GetFoundItems. При нескольких совпадениях выбирается первая подходящая для поиска вещь; отдельного выбора по качеству, hue или имени нет.
- Клиент проверяет wearable-флаг, фактический слой вещи (1..29) и возможность поднять её. Предмет должен быть загружен. Сервер дополнительно решает, разрешено ли его надеть; принятый локальный запрос не доказывает успех.
- При отсутствии вещи форма null выводит сообщение No item found; числовая форма возвращает 0. При необходимости подобрать конкретную вещь по цвету/serial используйте отдельные FindType и Equip. [UO.Equip](RU-UO-Commands-07#entry-api-uo-equip) принимает ID найденной вещи.
- В ожидании ответа не запускайте одновременно другой перенос предметов. Проверяйте изменение слоя, а не повторяйте действие бесконечно.

<a name="entry-api-uo-equipt-integer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-equipt-integer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Equipt(1, 0x0F51);
UO.Print("Equipt: " + Convert.ToString(result));
```

<a name="entry-api-uo-equipt-integer-1-запросить-экипировку-кинжала-по-graphic--прямой-скрипт"></a>
#### 1. Запросить экипировку кинжала по graphic — прямой скрипт

**Параметры и ход выполнения:**

- Оба аргумента — целые числа: слой 1 и graphic кинжала. Значение 1 подтверждает принятие запроса клиентом, а не сервером.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

<a name="entry-api-uo-equipt-integer-2-проверить-слот-после-запроса--функция-сценария"></a>
#### 2. Проверить слот после запроса — функция сценария

**Параметры и ход выполнения:**

- Ожидание не заменяет проверку: читается фактическая вещь на слое. Скрипт не повторяет перенос бесконечно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

<a name="entry-api-uo-equipt-integer-3-надеть-только-при-отсутствии-нужного-предмета--класс-сценария"></a>
#### 3. Надеть только при отсутствии нужного предмета — класс сценария

**Параметры и ход выполнения:**

- Сначала проверяется текущая экипировка; после одного запроса проверка ограничена двадцатью попытками.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-integer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-equipt-integer-uoequiptlayer-type--uoequiptintegerinteger"></a>
#### `UO.Equipt(layer, type)` — `UO.Equipt(Integer,Integer)`

**Параметры:** `layer` (Integer), `type` (Integer)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Equipt`](RU-Runtime-Helpers-1#helper-1f0eda73e8f5ca13).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](RU-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](RU-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](RU-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exec"></a>

[Українська](UO-Commands-07#entry-api-uo-exec) · [Русский](RU-UO-Commands-07#entry-api-uo-exec) · [English](EN-UO-Commands-06#entry-api-uo-exec) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exec) · [Français](FR-UO-Commands-06#entry-api-uo-exec) · [Italiano](IT-UO-Commands-06#entry-api-uo-exec) · [Español](ES-UO-Commands-06#entry-api-uo-exec) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exec) · [日本語](JA-UO-Commands-06#entry-api-uo-exec) · [한국어](KO-UO-Commands-06#entry-api-uo-exec)

<a name="entry-api-uo-exec-uoexec"></a>
## UO.Exec

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-exec-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Exec(object? parameters);
```

Выполняет текстовую игровую команду либо запускает зарегистрированный C#-делегат или загруженный C#-файл.

<a name="entry-api-uo-exec-параметры"></a>
### Параметры

- `parameters` — строка команды: например "useskill Hiding", "exec Worker 42" или "exec Child.csx::Main 'north gate' 42". Выражение C# вроде 2+3 внутри строки автоматически не вычисляется.

<a name="entry-api-uo-exec-возвращает"></a>
### Возвращает

void: результата нет. Возврат управления не означает окончания запуска или подтверждения игрового действия сервером.

<a name="entry-api-uo-exec-поведение"></a>
### Поведение

Значение `UO.FunRunning(name) == 0` возможно также сразу после запроса отмены. Оно не означает, что блок `finally` предыдущего callback уже завершился. Повторный `CallSub` или `Exec` того же локального имени пропускается, пока прежний обработчик фактически не завершит работу.

- Сначала проверяется локальный реестр RegisterRoutine. Поддерживаются "Name args", "exec Name args" и "_exec Name args". Делегат получает string[]: аргумент 42 остаётся строкой "42", а '00123' сохраняет ведущие нули. Одинарные либо двойные кавычки объединяют аргумент с пробелами; '' задаёт пустую строку. Незакрытая кавычка вызывает ошибку. В этом маршруте обратный слеш сохраняется буквально; не используйте синтаксис экранирования C# внутри уже готового текста команды.
- Локальный делегат запускается асинхронно. Для ожидания его окончания используйте FunRunning и WaitAsync. Повторный запуск активного имени не создаёт копию и не снимает паузу. Ошибка помощника передаётся основному скрипту на контрольной точке.
- Явно загруженные файловые входы запускаются текущим менеджером с собственным Args и временем жизни. Само принятие запроса запуска ещё не означает, что файл закончил работу.
- Обычные игровые команды передаются native-диспетчеру. Там сохраняются контракты параметров соответствующей UO-команды; Print/Msg/Say/ConsolePrint/TextPrint объединяют остаток строки в текст. Для точных C#-типов и выражений используйте прямой вызов вроде UO.UseSkill("Hiding"). Неизвестная команда, неподходящие аргументы или кавычки могут вызвать исключение, перехватываемое try/catch.
- Консольные алиасы: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

<a name="entry-api-uo-exec-загруженные-c-файлы"></a>
### Загруженные C#-файлы

Помимо локальных делегатов, текущий менеджер поддерживает явно загруженные C#-входы с ключом вроде Child.csx::Main. SubExists и FunRunning принимают такой ключ; CallSub запускает файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передаёт Args. Ключ с пробелами заключается в кавычки внутри Exec. Уникальное короткое имя допустимо, неоднозначное имя не выбирает случайный файл. Локальная регистрация имеет приоритет. Файловый запуск получает собственный контекст и время жизни в текущем мире/менеджере; локальные делегаты принадлежат выполнению, которое их зарегистрировало.

<a name="entry-api-uo-exec-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-exec-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.Exec("exec Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-exec-1-использовать-выбранный-навык--прямой-скрипт"></a>
#### 1. Использовать выбранный навык — прямой скрипт

**Параметры и ход выполнения:**

- Hiding — единственный аргумент UseSkill. При входе в мир клиент отправляет запрос использования навыка; успех скрытия определяет сервер. Та же операция прямым вызовом: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

<a name="entry-api-uo-exec-2-передать-строковую-метку-локальной-процедуре--функция-сценария"></a>
#### 2. Передать строковую метку локальной процедуре — функция сценария

**Параметры и ход выполнения:**

- SelectSavedRoute определена ниже и записывает название выбранного маршрута. Кавычки вокруг 00123 сохраняют ведущие нули. Exec запускает зарегистрированный делегат асинхронно. Цикл с FunRunning и WaitAsync явно ожидает его окончания, затем сценарий возвращает строку 00123. Это учебное сохранение имени, а не команда движения.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

<a name="entry-api-uo-exec-3-запустить-отдельного-наблюдателя--класс-сценария"></a>
#### 3. Запустить отдельного наблюдателя — класс сценария

**Параметры и ход выполнения:**

- Запускайте этот C#-скрипт: RegisterRoutine связывает имя WeightWatch с объявленной функцией текущего выполнения. exec WeightWatch запускает три замера веса с интервалом 1000 мс и не ждёт их завершения. Основной скрипт остаётся активным, пока работает локальный помощник; у помощника нет отдельного индекса менеджера. Если задача уже на паузе, повторный Exec её не возобновляет.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<a name="entry-api-uo-exec-4-загрузить-скрипт-из-папки-с-пробелами--прямой-скрипт"></a>
#### 4. Загрузить скрипт из папки с пробелами — прямой скрипт

**Параметры и ход выполнения:**

- Замените путь существующим C#-файлом со своей процедурой Main. startscript загружает файл и запрашивает запуск Main. Кавычки принадлежат текстовой команде; обратные слеши пути сохраняются. Ошибки запуска смотрите в IDE, так как Exec не возвращает подтверждения.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exec-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-exec-uoexecparameters--uoexecstring"></a>
#### `UO.Exec(parameters)` — `UO.Exec(String)`

**Параметры:** `parameters` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](RU-Runtime-Helpers-2#helper-29a2deba6b49fe23).
- [`InjectionScript.Runtime.InjectionRuntime.Exec`](RU-Runtime-Helpers-6#helper-6751cde95d7a6bca).
- [`InjectionScript.Runtime.InjectionRuntime.Tokenize`](RU-Runtime-Helpers-5#helper-54572e913ee302db): `Tokenize(parameters)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](RU-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(parts[1].Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`](RU-Runtime-Helpers-4#helper-4f59834924636595): `TryHandleLegacyConsoleCommand(command, rawArguments)`.
- [`InjectionScript.Runtime.InjectionRuntime.NormalizeConsoleAlias`](RU-Runtime-Helpers-C#helper-c203c9d1727f4137): `NormalizeConsoleAlias(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.IsRemainderTextCommand`](RU-Runtime-Helpers-0#helper-00d4e9f87cda2172): `IsRemainderTextCommand(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](RU-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(token.Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.CallNativeSubrutine`](RU-Runtime-Helpers-6#helper-6deb2edd03db077c): `CallNativeSubrutine(command, args)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "Exec":
                var words = CommandWords(Convert.ToString(arguments[0]) ?? "");
                if (words.Length == 0) return false;
                int offset = words[0].Equals("exec", StringComparison.OrdinalIgnoreCase) || words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase) ? 1 : 0;
                if (words.Length > offset && Exists(words[offset]))
                { Start(words[offset], words.Skip(offset + 1).ToArray()); return true; }
                if (words.Length > offset && events is ICSharpScriptHost scriptHost
                    && (offset == 1 || scriptHost.HasCSharpScript(words[offset])))
                {
                    string command = Convert.ToString(arguments[0]) ?? "";
                    if (words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)) command = "exec" + command.TrimStart()[5..];
                    scriptHost.ExecuteCSharpScript(command); return true;
                }
                return false;
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Exec(string parameters)
        {
            ConsoleToken[] parts = Tokenize(parameters).ToArray();
            if (parts.Length == 0)
                return;

            string command = parts[0].Text;
            if (command.Equals("exec", StringComparison.OrdinalIgnoreCase))
            {
                if (parts.Length != 2 || string.IsNullOrWhiteSpace(parts[1].Text))
                    throw new NativeSubrutineException("Usage: exec script_function");
                bridge.Exec(parts[1].Text);
                return;
            }

            ConsoleToken[] arguments = parts.Skip(1).ToArray();
            string[] rawArguments = arguments.Select(token => token.Text).ToArray();
            if (TryHandleLegacyConsoleCommand(command, rawArguments))
                return;

            command = NormalizeConsoleAlias(command);
            if (IsRemainderTextCommand(command) && rawArguments.Length > 0)
                arguments = new[] { new ConsoleToken(string.Join(" ", rawArguments), true) };
            else if (command.Equals("ColorPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 1)
                arguments = new[] { arguments[0], new ConsoleToken(string.Join(" ", rawArguments.Skip(1)), true) };
            else if (command.Equals("CharPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 2)
                arguments = new[] { arguments[0], arguments[1], new ConsoleToken(string.Join(" ", rawArguments.Skip(2)), true) };

            InjectionValue[] args = arguments.Select(token => token.Quoted
                ? new InjectionValue(token.Text) : ToConsoleValue(token.Text)).ToArray();
            CallNativeSubrutine(command, args);
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exists"></a>

[Українська](UO-Commands-07#entry-api-uo-exists) · [Русский](RU-UO-Commands-07#entry-api-uo-exists) · [English](EN-UO-Commands-06#entry-api-uo-exists) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exists) · [Français](FR-UO-Commands-06#entry-api-uo-exists) · [Italiano](IT-UO-Commands-06#entry-api-uo-exists) · [Español](ES-UO-Commands-06#entry-api-uo-exists) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exists) · [日本語](JA-UO-Commands-06#entry-api-uo-exists) · [한국어](KO-UO-Commands-06#entry-api-uo-exists)

<a name="entry-api-uo-exists-uoexists"></a>
## UO.Exists

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-exists-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Exists(object? id);
```

Проверяет наличие не удалённого объекта в локальном мире клиента.

<a name="entry-api-uo-exists-параметры"></a>
### Параметры

- `id` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает.

<a name="entry-api-uo-exists-возвращает"></a>
### Возвращает

int 1 — serial сейчас разрешается в загруженный предмет или mobile. int 0 — объект неизвестен клиенту, удалён либо алиас не установлен. Это не ответ сервера о существовании объекта: предмет вне видимой области может существовать на сервере и давать 0 здесь.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-exists-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.

<a name="entry-api-uo-exists-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-exists-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="entry-api-uo-exists-1-проверить-доступен-ли-рюкзак--прямой-скрипт"></a>
#### 1. Проверить, доступен ли рюкзак — прямой скрипт

**Параметры и ход выполнения:**

- Аргумент backpack — алиас serial рюкзака собственного персонажа.
- 1 не означает, что содержимое рюкзака уже полностью получено или что он открыт.

```csharp
var present = UO.Exists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-exists-2-повторно-проверить-сохранённый-serial--функция-сценария"></a>
#### 2. Повторно проверить сохранённый serial — функция сценария

**Параметры и ход выполнения:**

- target сохраняет конкретный serial. Новое значение lasttarget не подменит его.
- После паузы 500 мс объект мог уйти из видимости, поэтому проверка выполняется заново.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-exists-3-отличить-форматирование-id-от-наличия-объекта--класс-сценария"></a>
#### 3. Отличить форматирование ID от наличия объекта — класс сценария

**Параметры и ход выполнения:**

- GetSerial форматирует число 1073746484 как 0x40001234, даже если объекта нет.
- Только следующая проверка сообщает о наличии этого serial в текущем локальном мире.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exists-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-exists-uoexistsid--uoexistsinteger"></a>
#### `UO.Exists(id)` — `UO.Exists(Integer)`

**Параметры:** `id` (Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](RU-Runtime-Helpers-6#helper-6fc26f41fe0801c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](RU-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```

<a name="entry-api-uo-exists-uoexistsid--uoexistsstring"></a>
#### `UO.Exists(id)` — `UO.Exists(String)`

**Параметры:** `id` (Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](RU-Runtime-Helpers-9#helper-9b01f9bd1963d6a2).
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](RU-Runtime-Helpers-6#helper-6fc26f41fe0801c4): `Exists(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extchangeprofile"></a>

[Українська](UO-Commands-07#entry-api-uo-extchangeprofile) · [Русский](RU-UO-Commands-07#entry-api-uo-extchangeprofile) · [English](EN-UO-Commands-06#entry-api-uo-extchangeprofile) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extchangeprofile) · [Français](FR-UO-Commands-06#entry-api-uo-extchangeprofile) · [Italiano](IT-UO-Commands-06#entry-api-uo-extchangeprofile) · [Español](ES-UO-Commands-06#entry-api-uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extchangeprofile) · [日本語](JA-UO-Commands-07#entry-api-uo-extchangeprofile) · [한국어](KO-UO-Commands-06#entry-api-uo-extchangeprofile)

<a name="entry-api-uo-extchangeprofile-uoextchangeprofile"></a>
## UO.ExtChangeProfile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-extchangeprofile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия отключена.

<a name="entry-api-uo-extchangeprofile-параметры"></a>
### Параметры

- `profileName` — Имя сохранённого профиля/персонажа, разрешаемое TryResolveProfileCharacter для выбранного shard. Пустое/неизвестное имя даёт -4.
- `shardName` — Необязательное имя shard. Пустое значение использует CurrentProfile.ServerName, World.ServerName или LastServerName.
- `charName` — Необязательное имя персонажа. Пустое значение использует сохранённое имя профиля.

<a name="entry-api-uo-extchangeprofile-возвращает"></a>
### Возвращает

int: 0 — выбор подготовлен; -2 — менеджерская сессия либо подключение/игровой мир активны; -3 — выполняется более одного скрипта; -4 — имя профиля/shard не разрешается.

<a name="entry-api-uo-extchangeprofile-поведение"></a>
### Поведение

- ChangeProfile передаёт пустые shard/character; ExtChangeProfile допускает явный shard и character. В менеджерской сессии нужно выбрать другую сессию в ClassicUO Manager — работающая сессия сохраняет свой профиль.
- При успехе сохраняет и выгружает текущий профиль, меняет LastServerName, сохраняет настройки и назначает следующий character. Само подключение не начинается; для него отдельно вызывается Connect.

<a name="entry-api-uo-extchangeprofile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-extchangeprofile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extchangeprofile-1-проверить-код-отказа--прямой-скрипт"></a>
#### 1. Проверить код отказа — прямой скрипт

**Параметры и ход выполнения:**

- Используйте фактическое сохранённое имя профиля; отрицательный код описывает отказ.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-extchangeprofile-2-пустое-имя--функция-сценария"></a>
#### 2. Пустое имя — функция сценария

**Параметры и ход выполнения:**

- Отключённый standalone клиент без другого нарушения возвращает -4 для пустого имени.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="entry-api-uo-extchangeprofile-3-подключение-после-успешного-выбора--класс-сценария"></a>
#### 3. Подключение после успешного выбора — класс сценария

**Параметры и ход выполнения:**

- Connect вызывается только после кода 0; ответ сервера ещё не подтверждён.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extchangeprofile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**Параметры:** `profileName` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](RU-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**Параметры:** `profileName` (Any), `shardName` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](RU-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**Параметры:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](RU-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extendedinfo"></a>

[Українська](UO-Commands-07#entry-api-uo-extendedinfo) · [Русский](RU-UO-Commands-07#entry-api-uo-extendedinfo) · [English](EN-UO-Commands-06#entry-api-uo-extendedinfo) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extendedinfo) · [Français](FR-UO-Commands-06#entry-api-uo-extendedinfo) · [Italiano](IT-UO-Commands-06#entry-api-uo-extendedinfo) · [Español](ES-UO-Commands-06#entry-api-uo-extendedinfo) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extendedinfo) · [日本語](JA-UO-Commands-07#entry-api-uo-extendedinfo) · [한국어](KO-UO-Commands-06#entry-api-uo-extendedinfo)

<a name="entry-api-uo-extendedinfo-uoextendedinfo"></a>
## UO.ExtendedInfo

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-extendedinfo-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ExtendedInfo();
```

Возвращает четыре поля текущей клиентской конфигурации соединения.

<a name="entry-api-uo-extendedinfo-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-extendedinfo-возвращает"></a>
### Возвращает

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="entry-api-uo-extendedinfo-поведение"></a>
### Поведение

- Порядок полей фиксирован. ClientPath и CurrentProfilePath — клиентские пути. GameServerAddress и GameServerPort читают глобальные Settings.GlobalSettings.IP/Port: это настроенный адрес, не проверка фактического peer менеджерской сессии. Список не содержит пароля и не запрашивает сведения у сервера. Пустые значения возможны до выбора профиля/соединения.

<a name="entry-api-uo-extendedinfo-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-extendedinfo-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extendedinfo-1-вывести-поля--прямой-скрипт"></a>
#### 1. Вывести поля — прямой скрипт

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

<a name="entry-api-uo-extendedinfo-2-вывести-адрес-и-порт--функция-сценария"></a>
#### 2. Вывести адрес и порт — функция сценария

**Параметры и ход выполнения:**

- Индексы 2 и 3 — адрес и порт.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="entry-api-uo-extendedinfo-3-прочитать-путь-профиля--класс-сценария"></a>
#### 3. Прочитать путь профиля — класс сценария

**Параметры и ход выполнения:**

- Индекс 1 — CurrentProfilePath, а не ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extendedinfo-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-extendedinfo-uoextendedinfo--uoextendedinfo"></a>
#### `UO.ExtendedInfo()` — `UO.ExtendedInfo()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-6#helper-6a2694280753a353).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](RU-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](RU-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](RU-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](RU-Runtime-Helpers-7#helper-7e99ac1c31c5224d): `bridge.GameServerPort`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fillinfowindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillinfowindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillinfowindow) · [English](EN-UO-Commands-06#entry-api-uo-fillinfowindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillinfowindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillinfowindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillinfowindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-fillinfowindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillinfowindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillinfowindow)

<a name="entry-api-uo-fillinfowindow-uofillinfowindow"></a>
## UO.FillInfoWindow

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-fillinfowindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FillInfoWindow(object? s);
```

Добавляет одну строку в текстовое окно и показывает его.

<a name="entry-api-uo-fillinfowindow-параметры"></a>
### Параметры

- `s` — Текст строки; значение преобразуется в string.

<a name="entry-api-uo-fillinfowindow-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-fillinfowindow-поведение"></a>
### Поведение

- Ранее накопленные строки сохраняются до ограничения MaxTextWindowLines.
- TextPrint добавляет строку и сам показывает BadNewbieTextWindowGump; TextOpen закрепляет открытое состояние. При переполнении буфера удаляются старейшие строки. Это отдельное текстовое окно, не серверный gump и не UO.GetInfo.

<a name="entry-api-uo-fillinfowindow-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-fillinfowindow-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-1-показать-строку--прямой-скрипт"></a>
#### 1. Показать строку — прямой скрипт

**Параметры и ход выполнения:**

- Текст передаётся в клиентское текстовое окно.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-2-текст-из-переменной--функция-сценария"></a>
#### 2. Текст из переменной — функция сценария

**Параметры и ход выполнения:**

- Строка формируется из локального текущего HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="entry-api-uo-fillinfowindow-3-две-последовательные-строки--класс-сценария"></a>
#### 3. Две последовательные строки — класс сценария

**Параметры и ход выполнения:**

- Вторая команда добавляет second после first.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fillinfowindow-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**Параметры:** `s` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#helper-80c5f9c3300a8c95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](RU-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](RU-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fillnewwindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillnewwindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillnewwindow) · [English](EN-UO-Commands-06#entry-api-uo-fillnewwindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillnewwindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillnewwindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillnewwindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-fillnewwindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillnewwindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillnewwindow)

<a name="entry-api-uo-fillnewwindow-uofillnewwindow"></a>
## UO.FillNewWindow

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-fillnewwindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FillNewWindow(object? s);
```

Заменяет содержимое клиентского текстового окна переданным текстом и показывает окно.

<a name="entry-api-uo-fillnewwindow-параметры"></a>
### Параметры

- `s` — Текст строки; значение преобразуется в string.

<a name="entry-api-uo-fillnewwindow-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-fillnewwindow-поведение"></a>
### Поведение

- Новый текст заменяет прежние строки за одно обновление окна.
- Чтобы добавить строку, используйте `UO.FillInfoWindow(s)`. Чтобы очистить открытое окно, используйте `UO.ClearInfoWindow()`.

<a name="entry-api-uo-fillnewwindow-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-fillnewwindow-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="entry-api-uo-fillnewwindow-1-показать-строку--прямой-скрипт"></a>
#### 1. Показать строку — прямой скрипт

**Параметры и ход выполнения:**

- Текст передаётся в клиентское текстовое окно.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="entry-api-uo-fillnewwindow-2-текст-из-переменной--функция-сценария"></a>
#### 2. Текст из переменной — функция сценария

**Параметры и ход выполнения:**

- Строка формируется из локального текущего HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="entry-api-uo-fillnewwindow-3-две-последовательные-строки--класс-сценария"></a>
#### 3. Две последовательные строки — класс сценария

**Параметры и ход выполнения:**

- Вторая команда заменяет содержимое: остаётся second.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fillnewwindow-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**Параметры:** `s` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a1d9f645af88ef54).
- `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextReplace` — `bridge.TextReplace(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextReplace(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-filterspeech"></a>

[Українська](UO-Commands-07#entry-api-uo-filterspeech) · [Русский](RU-UO-Commands-07#entry-api-uo-filterspeech) · [English](EN-UO-Commands-06#entry-api-uo-filterspeech) · [Deutsch](DE-UO-Commands-06#entry-api-uo-filterspeech) · [Français](FR-UO-Commands-06#entry-api-uo-filterspeech) · [Italiano](IT-UO-Commands-06#entry-api-uo-filterspeech) · [Español](ES-UO-Commands-06#entry-api-uo-filterspeech) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-filterspeech) · [日本語](JA-UO-Commands-07#entry-api-uo-filterspeech) · [한국어](KO-UO-Commands-06#entry-api-uo-filterspeech)

<a name="entry-api-uo-filterspeech-uofilterspeech"></a>
## UO.FilterSpeech

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-filterspeech-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? enabled);
```

Включает или выключает клиентский фильтр речи.

<a name="entry-api-uo-filterspeech-параметры"></a>
### Параметры

- `enabled` — Необязательное значение: без аргумента фильтр включается; 0 выключает, ненулевое int включает.

<a name="entry-api-uo-filterspeech-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-filterspeech-поведение"></a>
### Поведение

- Записывает нормализованный флаг в runtime state и передаёт его менеджеру. Фильтр влияет на обработку клиентом; серверные события и остальные настройки журнала остаются отдельными.

<a name="entry-api-uo-filterspeech-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-filterspeech-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.FilterSpeech");
UO.FilterSpeech();
```

<a name="entry-api-uo-filterspeech-1-включить-без-аргумента--прямой-скрипт"></a>
#### 1. Включить без аргумента — прямой скрипт

**Параметры и ход выполнения:**

- Нулевое число аргументов означает включение, а не чтение.

```csharp
UO.FilterSpeech();
```

<a name="entry-api-uo-filterspeech-2-выключить--функция-сценария"></a>
#### 2. Выключить — функция сценария

**Параметры и ход выполнения:**

- Явный 0 выключает клиентский фильтр.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterSpeech(0);
    return null;
}
```

<a name="entry-api-uo-filterspeech-3-включить-и-затем-выключить--класс-сценария"></a>
#### 3. Включить и затем выключить — класс сценария

**Параметры и ход выполнения:**

- Фильтр включается и явно возвращается в выключенное состояние.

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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-filterspeech-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-filterspeech-uofilterspeech--uofilterspeech"></a>
#### `UO.FilterSpeech()` — `UO.FilterSpeech()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](RU-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a name="entry-api-uo-filterspeech-uofilterspeechenabled--uofilterspeechany"></a>
#### `UO.FilterSpeech(enabled)` — `UO.FilterSpeech(Any)`

**Параметры:** `enabled` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](RU-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-filterweather"></a>

[Українська](UO-Commands-07#entry-api-uo-filterweather) · [Русский](RU-UO-Commands-07#entry-api-uo-filterweather) · [English](EN-UO-Commands-06#entry-api-uo-filterweather) · [Deutsch](DE-UO-Commands-06#entry-api-uo-filterweather) · [Français](FR-UO-Commands-06#entry-api-uo-filterweather) · [Italiano](IT-UO-Commands-06#entry-api-uo-filterweather) · [Español](ES-UO-Commands-06#entry-api-uo-filterweather) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-filterweather) · [日本語](JA-UO-Commands-07#entry-api-uo-filterweather) · [한국어](KO-UO-Commands-06#entry-api-uo-filterweather)

<a name="entry-api-uo-filterweather-uofilterweather"></a>
## UO.FilterWeather

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-filterweather-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? enabled);
```

Включает или выключает клиентский фильтр погоды.

<a name="entry-api-uo-filterweather-параметры"></a>
### Параметры

- `enabled` — Необязательное значение: без аргумента фильтр включается; 0 выключает, ненулевое int включает.

<a name="entry-api-uo-filterweather-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-filterweather-поведение"></a>
### Поведение

- Записывает нормализованный флаг в runtime state и передаёт его менеджеру. Фильтр влияет на обработку клиентом; серверные события и остальные настройки журнала остаются отдельными.

<a name="entry-api-uo-filterweather-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-filterweather-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="entry-api-uo-filterweather-1-включить-без-аргумента--прямой-скрипт"></a>
#### 1. Включить без аргумента — прямой скрипт

**Параметры и ход выполнения:**

- Нулевое число аргументов означает включение, а не чтение.

```csharp
UO.FilterWeather();
```

<a name="entry-api-uo-filterweather-2-выключить--функция-сценария"></a>
#### 2. Выключить — функция сценария

**Параметры и ход выполнения:**

- Явный 0 выключает клиентский фильтр.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="entry-api-uo-filterweather-3-включить-и-затем-выключить--класс-сценария"></a>
#### 3. Включить и затем выключить — класс сценария

**Параметры и ход выполнения:**

- Фильтр включается и явно возвращается в выключенное состояние.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-filterweather-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-filterweather-uofilterweather--uofilterweather"></a>
#### `UO.FilterWeather()` — `UO.FilterWeather()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](RU-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a name="entry-api-uo-filterweather-uofilterweatherenabled--uofilterweatherany"></a>
#### `UO.FilterWeather(enabled)` — `UO.FilterWeather(Any)`

**Параметры:** `enabled` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](RU-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


